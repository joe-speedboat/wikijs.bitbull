---
title: 'Velero-Restore mit Jellyfin: sechs Fälle, drei Verfahren'
description: 'Wann genügt der Standard-Restore? Wann braucht es einen Hilfspod? Wann darf Velero ein bestehendes Volume überschreiben? Mit einem gemeinsamen Testlabor.'
published: true
date: 2026-12-25T14:35:26.000Z
tags: kubernetes, velero, backup, restore, jellyfin
editor: markdown
dateCreated: 2026-12-25T11:51:02.000Z
---

# Velero-Restore mit Jellyfin: sechs Fälle, drei Verfahren

**Soll ein bestehendes Volume überschrieben werden?** Nur dann kommt hier **C (In-place)** zum Einsatz. Bei einem neuen Volume entscheidet die zweite Frage: **Darf Jellyfin die Datenbank nach der Wiederherstellung sofort öffnen?** Wenn ja, genügt **A (Standard)**. Wenn nein, wähle **B (kontrolliert)**.

| Fall | Verfahren | Warum? |
|---|---|---|
| 1. Namespace verloren | A | Applikation und Daten fehlen. Die gesicherte Replikazahl bleibt erhalten. |
| 2. Neuer Cluster | A | Die Infrastruktur ändert sich, der Anwendungsstart nicht. |
| 3. Isolierter Restore-Test | A | Die Kopie darf starten, aber keine produktiven Systeme erreichen. |
| 4. Datenbank vor dem Start prüfen | B | Erst den gesicherten Zustand prüfen, dann Jellyfin schreiben lassen. |
| 5. Vorhandenes Volume überschreiben | C | Die Identität des vorhandenen Volumes muss erhalten bleiben. |
| 6. Einzelne Datei retten | B | Eine separate Kopie genügt. Die laufende Anwendung bleibt unberührt. |

**Was bei der Jellyfin-Probe passiert ist:** Getestet wurde Fall 4, nicht der Standard-Restore. Wir setzten das Deployment bewusst auf null Replikas. Sein ReplicaSet löschte den passenden Hilfspod. Nach Trennung der Labels gelang der Restore. Das war kein gescheiterter Standard-Restore. Die vereinfachten Laborbefehle wurden lokal mit simulierten Clusteraufrufen geprüft, nicht in sechs Live-Tests.

## Der Unterschied zwischen Pod und Anwendung

Bei Velero File System Backup (FSB) benötigt der Node-Agent einen Pod mit dem eingebundenen Claim. Bei `WaitForFirstConsumer` stösst der Pod zudem die verzögerte Bereitstellung des PV an. `Bound` heisst nur, dass der Speicher zugeordnet ist.[2][3][5]

```text
A  Pod → restore-wait → Jellyfin startet automatisch → Funktion prüfen
B  Pod → restore-wait → sleep → Daten prüfen → Hilfspod entfernen → Jellyfin starten
C  Vorhandenen Claim freistellen → Daten darauf zurückschreiben → Dienst prüfen
```

`restore-wait` ist ein von Velero eingefügter Init-Container. Er wartet auf die Datenübertragung, nicht auf eine manuelle Freigabe. Bei B wollen wir den ersten Zugriff **durch Jellyfin** verhindern, nicht den Mount durch einen Pod. Ein selbst erstellter `sleep`-Pod löst allein keinen Restore aus.

## Gemeinsames Labor: einmal vorbereiten

Nur in einem entbehrlichen Testcluster ausführen. Voraussetzung: Bash, `kubectl`, Velero CLI und Server 1.19 mit Kopia, laufender Node-Agent, erreichbares Standard-Backupziel, dynamische Standard-StorageClass, NetworkPolicy-Unterstützung, `curl` und lokal `sqlite3`. Die Beispiele verwenden einen eigenen Namespace ohne Ingress, ohne weitere Writer und ohne GitOps-Abgleich. Die Variablen und Funktionen gelten für eine Bash-Sitzung. Nach der Vorbereitung nur die gewünschten Fälle ausführen. Für B und C auch `isolieren` aus Fall 3 definieren. Fall 5 zuletzt testen, da er das Laborvolume überschreibt.

```bash
set -euo pipefail
umask 077
LAB=mein-testkontext                 # anpassen
CTX=$LAB
SRC=jf-lab
V=velero
RUN=$(date -u +%Y%m%d%H%M%S)
B=jf-$RUN
WORK=$(mktemp -d)
k() { kubectl --context "$CTX" "$@"; }
v() { velero --kubecontext "$CTX" -n "$V" "$@"; }
k get nodes
k get storageclass
k -n "$V" get backupstoragelocations,daemonsets
v version
```

### Testanwendung und Sicherung

Der Test verwendet nur das persistente Volume `config`. Die Markerdatei zeigt später, ob tatsächlich Daten zurückgekommen sind. `create` statt `apply` verhindert, dass das Labor eine bestehende Installation verändert.

```bash
k create namespace "$SRC"
SOURCE_UID=$(k get ns "$SRC" -o jsonpath='{.metadata.uid}')
test -n "$SOURCE_UID"
k -n "$SRC" create -f - <<'YAML'
apiVersion: v1
kind: PersistentVolumeClaim
metadata: {name: jellyfin-config}
spec:
  accessModes: [ReadWriteOnce]
  resources: {requests: {storage: 2Gi}}
---
apiVersion: apps/v1
kind: Deployment
metadata: {name: jellyfin}
spec:
  replicas: 1
  strategy: {type: Recreate}
  selector: {matchLabels: {app: jellyfin}}
  template:
    metadata:
      labels: {app: jellyfin}
      annotations: {backup.velero.io/backup-volumes: config}
    spec:
      automountServiceAccountToken: false
      containers:
        - name: jellyfin
          image: jellyfin/jellyfin:12.3
          ports: [{containerPort: 8096}]
          volumeMounts: [{name: config, mountPath: /config}]
      volumes:
        - name: config
          persistentVolumeClaim: {claimName: jellyfin-config}
YAML
k -n "$SRC" expose deployment jellyfin --port=8096 --type=ClusterIP
k -n "$SRC" rollout status deployment/jellyfin --timeout=180s
k -n "$SRC" exec deploy/jellyfin -- sh -c 'command -v curl && command -v sleep'
k -n "$SRC" port-forward service/jellyfin 18096:8096
```

Unter `http://127.0.0.1:18096` den Assistenten abschliessen, einen Testbenutzer anlegen und den Port-Forward mit `Ctrl+C` beenden. Falls die Shell dabei endet, die Variablen und Funktionen im ursprünglichen Labor-Kontext wiederherstellen, nicht die Quelle neu anlegen. Das Labor braucht keine Mediendateien. Vor der Sicherung Schreibzugriffe vermeiden: FSB liest das laufende Dateisystem und garantiert keinen atomaren SQLite-Zeitpunkt.[3]

```bash
k -n "$SRC" exec deploy/jellyfin -- test -s /config/data/jellyfin.db
k -n "$SRC" exec deploy/jellyfin -- sh -c 'echo gesichert > /config/probe.txt'
backup() {
  v backup create "$1" --include-namespaces "$SRC" --snapshot-volumes=false --ttl 24h --wait
  v backup describe "$1" --details
  [[ $(k -n "$V" get backups.velero.io "$1" -o jsonpath='{.status.phase}') == Completed ]]
  k -n "$V" get podvolumebackups -l "velero.io/backup-name=$1" \
    -o custom-columns='POD:.spec.pod.name,VOL:.spec.volume,PHASE:.status.phase,SNAPSHOT:.status.snapshotID,BYTES:.status.progress.bytesDone'
}
backup "$B"
```

**Stopp**, wenn Backup oder `PodVolumeBackup` (PVB) für `config` nicht `Completed` sind. Snapshot-ID und Bytezahl notieren. Ein gesichertes PVC-Objekt allein enthält keine Datenbank.

### Gemeinsame Restore- und Prüfbefehle

`restore` setzt `R` für die Diagnose. Es werden nur die vier Ressourcentypen dieses Labors ausgewählt, keine Ingress-Routen oder statischen PVs. Das Labor erwartet genau einen abgeschlossenen PVR. Der Filter gilt für alle Objekte dieser Typen im Quellnamespace, nicht nur für Jellyfin.

```bash
report() {
  v restore describe "$R" --details
  k -n "$V" get podvolumerestores -l "velero.io/restore-name=$R" \
    -o custom-columns='NS:.spec.pod.namespace,VOL:.spec.volume,PHASE:.status.phase,SNAPSHOT:.spec.snapshotID,BYTES:.status.progress.bytesDone'
  k -n "$DST" get deploy,pods,pvc,svc
}
restore() {
  R="jf-$1-$RUN"; shift
  local map=()
  if [[ $SRC != "$DST" ]]; then map=(--namespace-mappings "$SRC:$DST"); fi
  v restore create "$R" --from-backup "$B" --include-namespaces "$SRC" \
    --include-cluster-resources=false --include-resources deployments.apps,services,persistentvolumeclaims,pods \
    "${map[@]}" "$@" --wait
  report
  [[ $(k -n "$V" get restores.velero.io "$R" -o jsonpath='{.status.phase}') == Completed ]]
  [[ $(k -n "$V" get podvolumerestores -l "velero.io/restore-name=$R" \
    -o jsonpath='{range .items[*]}{.spec.volume}:{.status.phase}{";"}{end}') == 'config:Completed;' ]]
}
check_app() {
  k -n "$DST" rollout status deploy/jellyfin --timeout=180s
  k -n "$DST" exec deploy/jellyfin -- cat /config/probe.txt
  k -n "$DST" port-forward service/jellyfin 18096:8096
}
```

**Nach jedem Restore:** `Completed` für Restore und `PodVolumeRestore` (PVR), Zielnamespace, Volume, Snapshot-ID und Bytezahl mit dem PVB vergleichen. Bei Fehlern `report` aufrufen und nicht blind erneut starten. `check_app` erwartet `gesichert`. Während des Port-Forwards in einem zweiten Terminal prüfen:

```bash
curl -fsS http://127.0.0.1:18096/health
curl -fsS http://127.0.0.1:18096/System/Info/Public
```

Erwartet: `Healthy`, `StartupWizardCompleted: true` und Anmeldung mit dem Testkonto. Danach `Ctrl+C`. Ein leerer Server kann ebenfalls `Healthy` sein.

## A · Standard: ursprüngliche Replikazahl beibehalten

### 1. Namespace vollständig verloren

Im Ernstfall den fehlenden Namespace unter seinem bisherigen Namen wiederherstellen. Im Labor simulieren wir den Verlust durch einen neuen Namen, ohne die Quelle zu löschen. Das Ziel ist leer, der PVC wird neu provisioniert.[5]

```bash
CTX=$LAB
DST=jf-loss-$RUN
k create namespace "$DST"
restore loss
check_app
```

Für den echten Verlust `DST=$SRC` setzen und vorab mit `k get namespace "$DST"` ausdrücklich `NotFound` bestätigen. Ein Berechtigungsfehler ist kein Nachweis. Ohne Mapping stellt Velero am ursprünglichen Ort wieder her. Dieses Beispiel setzt voraus, dass keine alten Volumes neu gebunden werden.

### 2. Wiederherstellung in einem neuen Cluster

Zuerst kompatible APIs, Image-Zugriff, passende StorageClass und Node-Agent bereitstellen. Auf dem Ziel dieselbe Backup Storage Location mit demselben Bucket und Präfix **nur lesend** konfigurieren und das passende Kopia-Repository-Passwort sicher bereitstellen. Einen fehlenden Sicherungspunkt nicht durch ein leeres Backup ersetzen.[3][9]

```bash
CTX=mein-zweiter-testkontext          # anpassen
[[ $CTX != "$LAB" ]] || exit 1
k get nodes
A_UID=$(kubectl --context "$LAB" get ns kube-system -o jsonpath='{.metadata.uid}')
B_UID=$(k get ns kube-system -o jsonpath='{.metadata.uid}')
[[ -n $A_UID && -n $B_UID && $A_UID != "$B_UID" ]] || exit 1
k get storageclass
k -n "$V" get backupstoragelocations,daemonsets
v backup describe "$B" --details
DST=jf-new-$RUN
k create namespace "$DST"
restore new
check_app
CTX=$LAB
```

Das Ziel muss den im Backup vermerkten StorageClass-Namen bereitstellen oder per Restore-Modifier übersetzen. Zwei Kontextnamen können auf denselben Cluster zeigen: vor dem Anlegen die tatsächliche Clusteridentität prüfen. Erst nach Abnahme externe Routen umschalten.

### 3. Restore-Test im isolierten Namespace

Die Anwendung darf automatisch starten. Was wir verhindern wollen, sind Verbindungen zu anderen Systemen. Eine wirksame NetworkPolicy und der Verzicht auf öffentliche Routen sind hier wichtiger als die Replikazahl.[6]

```bash
CTX=$LAB
isolieren() {
  k create namespace "$DST"
  k -n "$DST" create -f - <<'YAML'
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: deny-all}
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
YAML
}
```

Netzwerksperre vor dem Restore testen (IPv4-Beispiel):

```bash
DST=jf-isolated-$RUN
isolieren
IP=$(k -n "$SRC" get svc jellyfin -o jsonpath='{.spec.clusterIP}')
k -n "$SRC" exec deploy/jellyfin -- curl -fsS --max-time 5 "http://$IP:8096/health"
k -n "$DST" run netcheck --image=jellyfin/jellyfin:12.3 --restart=Never --command -- sleep 180
k -n "$DST" wait --for=condition=Ready pod/netcheck --timeout=90s
k -n "$DST" exec netcheck -- sh -c '
  curl -fsS --max-time 5 "$1"; rc=$?
  test "$rc" = 7 || test "$rc" = 28
' sh "http://$IP:8096/health"
k -n "$DST" delete pod netcheck --wait
restore isolated
check_app
```

Der Kontrollaufruf aus der Quelle muss funktionieren, der Testpod darf denselben Dienst nicht erreichen. Ein Verbindungsfehler allein beweist nicht die Ursache: bei Zweifel die Policy-Zähler des Netzwerk-Plugins prüfen. Bei unerwartetem Zugriff nicht fortfahren.

## B · Kontrolliert: Daten prüfen, bevor Jellyfin startet

### 4. SQLite-Datenbank vor dem ersten Start prüfen

Das Deployment bleibt zunächst bei null Replikas. **Null ist ein Sollzustand, keine Pause.** Ein ReplicaSet kann einen ungebundenen Pod mit passenden Labels übernehmen und als überzählig löschen. Das Event `SuccessfulDelete` bezieht sich auf den Löschvorgang, nicht auf den Restore.[1]

Deshalb ändern wir die Labels des gesicherten Pods **vor seiner Erstellung**, nicht die des Deployment-Templates. Der Hilfspod fällt damit auch aus dem Service-Selector. Der Quellnamespace der Modifier-Regel bleibt `jf-lab`. Das Labor hat genau einen Container ohne `args` oder Probes. Bei anderen Deployments zuerst Selector, Containerindex, Sidecars, Hooks und Probes prüfen.[4]

```bash
CTX=$LAB
helper() {
  DST="jf-$1-$RUN"
  isolieren
  local rules="jf-rules-$1-$RUN"
  cat > "$WORK/$rules.yaml" <<'YAML'
version: v1
resourceModifierRules:
  - conditions:
      groupResource: deployments.apps
      namespaces: [jf-lab]
      resourceNameRegex: '^jellyfin$'
    patches:
      - {operation: replace, path: /spec/replicas, value: '0'}
  - conditions:
      groupResource: pods
      namespaces: [jf-lab]
      resourceNameRegex: '^jellyfin-[a-z0-9]+-[a-z0-9]+$'
    patches:
      - {operation: add, path: /metadata/labels/app, value: restore-helper}
      - {operation: add, path: /metadata/labels/pod-template-hash, value: isolated}
      - operation: add
        path: /spec/containers/0/command
        value: '["/bin/sh","-c","exec sleep 3600"]'
YAML
  k -n "$V" create configmap "$rules" --from-file="rules.yaml=$WORK/$rules.yaml"
  restore "$1" --resource-modifier-configmap "$rules"
  H=$(k -n "$DST" get pods -l app=restore-helper -o name)
  [[ $H == pod/jellyfin-* && $H != *$'\n'* ]] || return 1
  k -n "$DST" wait --for=condition=Ready "$H" --timeout=120s
}
```

Für die Datenbankprüfung jetzt den Hilfspod anfordern. Für die Dateirettung stattdessen direkt zu Fall 6 springen.

```bash
helper inspect
```

Nach erfolgreichem PVR die ruhenden SQLite-Dateien auf einen geschützten Rechner kopieren. SQLite-Datenbank und vorhandene WAL-/SHM-Dateien zusammen lassen. Die Kopie enthält vertrauliche Anwendungsdaten. Die Abfragen beziehen sich auf das Schema des Beispiels.[7]

```bash
mkdir -m 700 "$WORK/db"
for name in jellyfin.db jellyfin.db-wal jellyfin.db-shm; do
  k -n "$DST" exec "$H" -c jellyfin -- sh -ec '
    if test -f "/config/data/$1"; then cat "/config/data/$1"; fi
  ' sh "$name" > "$WORK/db/$name"
  if [[ ! -s $WORK/db/$name ]]; then rm -- "$WORK/db/$name"; fi
done
DB=$WORK/db/jellyfin.db
test -s "$DB"
sqlite3 -readonly -bail "$DB" <<'SQL'
PRAGMA integrity_check;
PRAGMA foreign_key_check;
SELECT count(*) AS users FROM Users;
SELECT count(*) AS records, sum(IsFavorite) AS favorites,
       sum(PlaybackPositionTicks > 0) AS resume_points FROM UserData;
SQL
```

Erwartet: `ok`, **keine Zeilen** bei `foreign_key_check`, plausible Zähler zum Sicherungszeitpunkt. Ein Exit-Code allein genügt nicht. Bei Abweichungen die Kopie erhalten und nicht starten. Andernfalls nur den Hilfspod entfernen, den Claim behalten und Jellyfin freigeben:

```bash
[[ $DST == "jf-inspect-$RUN" ]] || exit 1
k -n "$DST" delete "$H" --wait
k -n "$DST" scale deploy/jellyfin --current-replicas=0 --replicas=1
check_app
```

**Falls der Pod verschwindet:** Vergleiche `Deleted pod: …` mit dem Namen und der UID im PVR. Prüfe sämtliche ReplicaSet-Selektoren und bei noch vorhandenem Pod den steuernden Besitzer. Ein späteres `kubectl label` kann zu spät kommen. Vor einem neuen Versuch den alten Restore, ausstehende Kopierjobs und das Zielvolume prüfen. Keine parallelen Writer starten.

```bash
report
k -n "$DST" get rs -o custom-columns='NAME:.metadata.name,SOLL:.spec.replicas,SELECTOR:.spec.selector'
k -n "$DST" get pods -o custom-columns='POD:.metadata.name,UID:.metadata.uid,OWNER:.metadata.ownerReferences[*].name,LABELS:.metadata.labels'
k -n "$DST" get events --sort-by=.metadata.creationTimestamp
k -n "$V" get podvolumerestores -l "velero.io/restore-name=$R" \
  -o custom-columns='POD:.spec.pod.name,UID:.spec.pod.uid,PHASE:.status.phase'
```

### 6. Eine einzelne Datei retten

Die Anwendung läuft, nur eine Datei fehlt. Benutze die Funktion `helper` aus Fall 4 mit einem **eigenen Ziel**. Das gesamte Volume wird temporär restauriert, aber nur die gewünschte Datei wird exportiert. Es ist kein dateiweiser Download aus Kopia.

```bash
CTX=$LAB
helper file
[[ $DST == "jf-file-$RUN" ]] || exit 1
k -n "$DST" exec "$H" -c jellyfin -- cat /config/probe.txt > "$WORK/probe.txt"
grep -Fx gesichert "$WORK/probe.txt"
```

Die Datei lokal prüfen und nur nach separater Freigabe zurückspielen. Jellyfin im Testnamespace nicht starten. Eine aktive SQLite-Datenbank nie durch eine einzelne herauskopierte Datei ersetzen.

## C · In-place: ein bestehendes Volume überschreiben

### 5. Der Claim muss erhalten bleiben

Beispiel: Eine fehlerhafte Änderung soll auf demselben Datenträger rückgängig gemacht werden. Ein regulärer Restore lässt vorhandene Volume-Daten standardmässig in Ruhe. `--existing-resource-policy=update` betrifft Kubernetes-Objekte, nicht die Dateien. Für FSB unterstützt Velero 1.19 `--existing-volume-data-policy=full` oder `incremental`.[8]

**Destruktiver Labortest.** Dieser Fall verändert ausschliesslich die eigens angelegte Laborquelle `jf-lab`. Zuletzt ausführen. Wir ändern die Markerdatei und sichern den neuen Zustand separat. Ein frischer Restore dieser Sicherheitssicherung muss `geaendert` liefern, bevor wir den alten Stand darüber schreiben.

```bash
CTX=$LAB
[[ $SRC == jf-lab && $B == "jf-$RUN" ]] || exit 1
[[ $(k get ns "$SRC" -o jsonpath='{.metadata.uid}') == "${SOURCE_UID:?}" ]] || exit 1
CLAIM=$(k -n "$SRC" get pvc jellyfin-config -o jsonpath='{.metadata.uid}')
PV=$(k -n "$SRC" get pvc jellyfin-config -o jsonpath='{.spec.volumeName}')
k -n "$SRC" exec deploy/jellyfin -- sh -c 'echo geaendert > /config/probe.txt'
SAFE=jf-before-$RUN
backup "$SAFE"
DST=jf-safety-$RUN
isolieren
(B=$SAFE; restore safety)
k -n "$DST" rollout status deploy/jellyfin --timeout=180s
k -n "$DST" exec deploy/jellyfin -- cat /config/probe.txt | grep -Fx geaendert
SAFETY_OK=$RUN
```

**Vor dem Überschreiben:** Sicherung und PVR des Sicherheits-Restores prüfen. Reconciliation durch GitOps oder Operatoren ausschliessen. Bei FSB den konsumierenden Controller entfernen, nicht nur auf null skalieren. Den separaten Claim und PV behalten. Das Labor hat keine weiteren Pods oder externen Nutzer. Bei anderen Workloads hier stoppen.[8]

```bash
DST=$SRC
[[ $CTX == "$LAB" && $DST == jf-lab && $B == "jf-$RUN" && ${SAFETY_OK:?} == "$RUN" ]] || exit 1
same_volume() {
  [[ -n $CLAIM && -n $PV && $(k get ns "$DST" -o jsonpath='{.metadata.uid}') == "${SOURCE_UID:?}" ]] &&
  [[ $(k -n "$DST" get pvc jellyfin-config -o jsonpath='{.metadata.uid}:{.spec.volumeName}:{.status.phase}') == "$CLAIM:$PV:Bound" ]]
}
same_volume
k -n "$DST" delete deployment jellyfin --cascade=foreground --wait --timeout=120s
pods=$(k -n "$DST" get pods -o name)
test -z "$pods"
same_volume
restore inplace --existing-volume-data-policy=full
same_volume
check_app
```

Erwartet: unveränderter Claim und PV, wieder `gesichert`. Das Deployment kommt aus dem Backup. `full` überschreibt gesicherte Dateien; zusätzliche Dateien bleiben bei FSB ohne `--delete-extra-files` erhalten. `incremental` überträgt nur fehlende oder geänderte Inhalte. Eine abweichende Volume-Identität nicht übergehen. Bei Fehlern keine weitere Überschreibung: den geprüften Sicherheits-Restore separat nutzen und die Ursache klären.[8]

## Labor aufräumen

Port-Forwards beenden. Im jeweiligen Kontext mit `k get ns` und `k get pv` Zielnamen, Claims und Reclaim Policy prüfen. Das Beispiel löscht nur den Datei-Test. Für andere Tests den exakten Namen separat bestätigen. Bei `Retain` bleibt der PV bestehen. Keine pauschale Löschung im Namespace `velero`.

```bash
CTX=$LAB
k -n "jf-file-$RUN" get pods,pvc
k delete namespace "jf-file-$RUN" --wait
k -n "$V" delete configmap "jf-rules-file-$RUN"
k get pv
```

Auch die übrigen Test-Namespaces, die zweite Modifier-ConfigMap, die Labordaten in `$WORK` und den zweiten Cluster berücksichtigen. Backup-Aufbewahrung und Restore-Protokolle getrennt verwalten. Die Labor-Backups haben eine TTL von 24 Stunden.

## Sources

[1] [Kubernetes: ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset)

[2] [Kubernetes: Storage Classes](https://kubernetes.io/docs/concepts/storage/storage-classes)

[3] [Velero 1.19: File System Backup](https://velero.io/docs/v1.19/file-system-backup)

[4] [Velero 1.19: Restore Resource Modifiers](https://velero.io/docs/v1.19/restore-resource-modifiers)

[5] [Velero 1.19: Restore Reference](https://velero.io/docs/v1.19/restore-reference)

[6] [Kubernetes: Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies)

[7] [SQLite: PRAGMA Statements](https://www.sqlite.org/pragma.html)
[8] [Velero 1.19: Volume Data In-place Restore](https://velero.io/docs/v1.19/volume-data-inplace-restore/)

[9] [Velero 1.19: Cluster Migration](https://velero.io/docs/v1.19/migration-case/)
