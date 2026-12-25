---
title: 'Velero: Warum ein ReplicaSet mit null Replikas den Restore-Pod löscht'
description: 'Am Beispiel Jellyfin: Einen verschwundenen Hilfspod diagnostizieren, den Volume-Restore vom Anwendungsstart trennen und die SQLite-Datenbank prüfen.'
published: true
date: 2026-12-25T11:51:02.000Z
tags: kubernetes, velero, backup, restore, jellyfin
editor: markdown
dateCreated: 2026-12-25T11:51:02.000Z
---

# Velero: Warum ein ReplicaSet mit null Replikas den Restore-Pod löscht

Der PVC ist `Bound`. Velero meldet `InProgress`. Der Pod, der eben noch auf sein Volume gewartet hat, ist verschwunden. Im Eventlog steht `SuccessfulDelete` – ausgerechnet bei einem Restore, der nicht weiterläuft.

Bei einem isolierten Jellyfin-Restore war das der entscheidende Hinweis. Wir wollten die Datenbank prüfen, **bevor Jellyfin sie zum ersten Mal öffnet**. Deshalb stand das Deployment auf `replicas: 0`. Damit hatten wir den gewünschten Zustand geändert, aber den Controller nicht angehalten.[1]

## Wer macht was?

| Komponente | Aufgabe beim File System Backup (FSB) |
|---|---|
| PVC und PV | Der Claim fordert Speicher an, das Volume stellt ihn bereit. `Bound` bestätigt die Zuordnung, nicht den Inhalt. |
| Restore-Pod | Verwendet den Claim. Bei `WaitForFirstConsumer` ermöglicht der eingeplante Pod die verzögerte Bereitstellung des Volumes.[2] |
| `restore-wait` | Von Velero eingefügter Init-Container. Er hält den Anwendungsstart auf, während die Daten zurückgeschrieben werden.[3] |
| Velero Node-Agent | Stellt die Volume-Daten aus dem Backup-Repository wieder her. Den Fortschritt zeigt der `PodVolumeRestore` (PVR).[3] |
| Hilfspod | In diesem Verfahren der wiederhergestellte Pod mit geändertem Startbefehl. Statt Jellyfin läuft nach den Init-Containern nur `sleep`. So bleibt Zeit für die Prüfung. |

**Ein selbst erstellter `sleep`-Pod löst keinen Velero-Restore aus.** Er kann die Bereitstellung des Volumes auslösen. Für den Inhalt braucht es zusätzlich den Restore des gesicherten Pods mit der Zuordnung zu seinem `PodVolumeBackup` (PVB). Bei einem normalen Restore mit sofortigem Anwendungsstart genügt in der Regel der von Velero eingefügte Init-Container `restore-wait`.[3][5]

## Warum der Pod verschwindet

Ein ReplicaSet kann einen passenden Pod ohne steuernden Besitzer übernehmen. Entscheidend sind der Namespace, der vollständige Selector und die `ownerReferences` des Pods. Ein ähnlicher Pod-Name allein genügt nicht.[1]

```text
Deployment: replicas = 0
  └─ ReplicaSet: Soll = 0
       │
       ├─ Velero erstellt einen Pod mit passenden Labels.
       ├─ Das ReplicaSet übernimmt den freien Pod. Ist = 1.
       └─ Das ReplicaSet löscht den überzähligen Pod. Ist = 0.

Ergebnis: Der Controller hat sein Ziel erreicht.
          Velero fehlt der Pod für den Volume-Restore.
```

Das erklärt den scheinbaren Widerspruch: `SuccessfulDelete` ist ein Erfolg für das ReplicaSet, nicht für die Wiederherstellung. **Ein schnelleres `kubectl label` nach dem Anlegen ist keine verlässliche Lösung.** Die Labels müssen bereits beim Erstellen des Pods stimmen.

## Diagnose: erst Events, dann Storage

Beispiel für Velero 1.19 mit Kopia. Die folgenden Befehle lesen nur. Namen anpassen und die Events zeitnah sichern, bevor Kubernetes sie verwirft.

```bash
SRC=streaming
DST=streaming-drill
VELERO_NS=velero
BACKUP=jellyfin-backup
RESTORE=jellyfin-drill

kubectl config current-context
kubectl -n "$DST" get deploy,rs,pods,pvc -o wide
kubectl -n "$DST" get rs -o custom-columns='NAME:.metadata.name,SOLL:.spec.replicas,LABELS:.spec.selector.matchLabels,EXPR:.spec.selector.matchExpressions'
kubectl -n "$DST" get pods -o custom-columns='POD:.metadata.name,UID:.metadata.uid,OWNER:.metadata.ownerReferences[*].name,LABELS:.metadata.labels'
kubectl -n "$DST" get events --sort-by=.metadata.creationTimestamp \
  -o custom-columns='ZEIT:.metadata.creationTimestamp,OBJEKT:.involvedObject.name,GRUND:.reason,MELDUNG:.message'
```

Suche beim ReplicaSet nach `SuccessfulDelete` mit `Deleted pod: <Podname>`. Vergleiche den Namen mit dem PVR. Ist der Pod noch vorhanden, prüfe die UID und den Eintrag mit `controller: true` in `metadata.ownerReferences`. Pods können unter demselben Namen neu entstehen. Ist der Pod bereits weg, belegen die Events die Löschung, aber nicht zwingend jeden Schritt der vorherigen Übernahme.

```bash
velero -n "$VELERO_NS" restore describe "$RESTORE" --details
kubectl -n "$VELERO_NS" get podvolumebackups \
  -l "velero.io/backup-name=$BACKUP" \
  -o custom-columns='NS:.spec.pod.namespace,POD:.spec.pod.name,VOL:.spec.volume,PHASE:.status.phase,SNAPSHOT:.status.snapshotID,BYTES:.status.progress.bytesDone'
kubectl -n "$VELERO_NS" get podvolumerestores \
  -l "velero.io/restore-name=$RESTORE" \
  -o custom-columns='NS:.spec.pod.namespace,POD:.spec.pod.name,UID:.spec.pod.uid,VOL:.spec.volume,PHASE:.status.phase,SNAPSHOT:.spec.snapshotID,BYTES:.status.progress.bytesDone'
```

| Beobachtung | Nächste Prüfung |
|---|---|
| PVC `Pending`, kein Pod | `volumeBindingMode`, Scheduler-Events, verfügbare Nodes und Provisioner prüfen. |
| PVC `Bound`, Pod fehlt, `SuccessfulDelete` | Löschendes ReplicaSet, Selector und Pod-Zuordnung prüfen. Nicht zuerst das Repository reparieren. |
| Pod vorhanden, `restore-wait` wartet | PVR, Node-Agent auf dem Zielnode, Repository-Zugriff und Fortschritt prüfen. Solange Bytes übertragen werden, ist Warten normal. |
| Kein passendes PVB für `config` | Sicherungspunkt und Backup-Auswahl prüfen. Die PVC-Definition allein enthält keine Datenbank. |

## Kontrollierter Restore in einen neuen Namespace

**Geltungsbereich:** eine isolierte Wiederherstellungsprobe auf einem neuen Volume. Kein Restore über ein bestehendes Produktivvolume. Für einen In-place-Restore beschreibt Velero ein anderes Vorgehen: Controller unter Erhalt der Claims und Volumes entfernen und mit dem Restore wiederherstellen. Nur auf null zu skalieren reicht dort ausdrücklich nicht.[3]

Im Beispiel gibt es nur das Deployment `jellyfin`, einen `ClusterIP`-Service, den Claim `jellyfin-config` und einen Pod mit genau einem Anwendungscontainer `jellyfin`. Das Volume `config` liegt unter `/config`. Deployment und Service selektieren `app.kubernetes.io/name: jellyfin`. Das ReplicaSet verwendet zusätzlich `pod-template-hash`. Der Container hat `/bin/sh`, `sleep`, eine Startup- und eine Readiness-Probe, keine Liveness-Probe und keine eigenen `args`. Keine weiteren Writer, Hooks oder automatischen Reconciler sind beteiligt.

### 1. Ziel absichern

- Einen **neuen, leeren** Namespace anlegen. Ein- und ausgehenden Verkehr per `NetworkPolicy` sperren und die Sperre mit einem Testpod nachweisen. Die Policy wirkt nur, wenn das Netzwerk-Plugin sie durchsetzt.[6]
- Weder Ingress noch externe Services, produktive PVs oder ReplicaSets übernehmen. Nur den dynamisch bereitgestellten Test-Claim verwenden. Bei FSB provisioniert Kubernetes den neuen PV.[5]
- Den `PodVolumeBackup` mit Status `Completed` für `config` dem richtigen Quellpod und Claim zuordnen. Snapshot-ID und Bytezahl notieren. Bei mehreren Replikas oder Volumes niemals nur die erste Zeile übernehmen.

### 2. Den Hilfspod vor der Erstellung vom Selector trennen

Velero Resource Modifiers verändern die gesicherten Objekte **vor** ihrer Erstellung. Die Regel bezieht sich auf den **Quellnamespace** `streaming`, obwohl das Ziel `streaming-drill` heisst.[4]

Beispiel für `restore-helper.yaml`. Vor dem Einsatz die Pfade mit dem gesicherten Pod vergleichen. Der Index `0` steht hier für Jellyfin. Ein `remove` auf eine fehlende Probe ist kein gültiger JSON Patch. Eigene Init-Container, Sidecars und Hooks müssen separat auf Schreibzugriffe geprüft werden. Veleros `restore-wait` darf dabei nicht entfernt werden.

```yaml
version: v1
resourceModifierRules:
  - conditions:
      groupResource: deployments.apps
      namespaces: [streaming]
      resourceNameRegex: '^jellyfin$'
    patches:
      - operation: replace
        path: /spec/replicas
        value: '0'
  - conditions:
      groupResource: pods
      namespaces: [streaming]
      resourceNameRegex: '^jellyfin-[a-z0-9]+-[a-z0-9]+$'
    patches:
      - operation: add
        path: /metadata/labels/app.kubernetes.io~1name
        value: restore-helper
      - operation: add
        path: /metadata/labels/pod-template-hash
        value: isolated
      - operation: add
        path: /spec/containers/0/command
        value: '["/bin/sh","-c","exec sleep 3600"]'
      - operation: remove
        path: /spec/containers/0/startupProbe
      - operation: remove
        path: /spec/containers/0/readinessProbe
```

`~1` steht im JSON Pointer für den Schrägstrich im Label-Schlüssel. Die Labels des **Deployment-Templates** bleiben unverändert. Nur der einzelne Restore-Pod soll aus der Auswahl des ReplicaSets und des Service fallen. Vergleiche auch `matchExpressions` und die Selektoren anderer Controller. Die Stunde mit `sleep` ist das Zeitfenster **nach** dem Init-Container, kein Restore-Timeout.

### 3. Restore gezielt starten

Die folgenden Befehle schreiben in den Cluster. Den Netzwerk-Testpod vorher entfernen, die NetworkPolicy beibehalten. Sie setzen die geprüfte, isolierte Testumgebung und ein Backup voraus, das dem beschriebenen Beispiel entspricht. Der Filter wählt Ressourcentypen, nicht einzelne Objektnamen. Bei weiteren Workloads im Quellnamespace nicht unverändert ausführen.

```bash
set -eu
: "${SRC:?}" "${DST:?}" "${VELERO_NS:?}" "${BACKUP:?}" "${RESTORE:?}"
test "$SRC" = streaming && test "$DST" = streaming-drill || exit 1
kubectl get namespace "$DST" >/dev/null
existing=$(kubectl -n "$DST" get deploy,rs,sts,ds,job,cronjob,pod,pvc,svc,ingress -o name)
test -z "$existing" || { echo 'Ziel nicht leer' >&2; exit 1; }

kubectl -n "$VELERO_NS" create configmap "$RESTORE-rules" \
  --from-file=rules.yaml=restore-helper.yaml
velero -n "$VELERO_NS" restore create "$RESTORE" \
  --from-backup "$BACKUP" --include-namespaces "$SRC" \
  --namespace-mappings "$SRC:$DST" --include-cluster-resources=false \
  --include-resources deployments.apps,services,persistentvolumeclaims,pods \
  --resource-modifier-configmap "$RESTORE-rules" --wait
```

Bei einem abgebrochenen CLI-Aufruf zuerst den vorhandenen Restore, den PVR und die tatsächliche Belegung des Zielvolumes prüfen. Kein zweiter Restore auf Verdacht. In der Praxis musste nach dem Verlust des Hilfspods der verwaiste PVR kontrolliert abgebrochen werden. Erst nach bestätigtem Abbruch und Prüfung des leeren Testvolumes wurde nur der Pod mit abweichenden Labels erneut restauriert.

### 4. Daten prüfen, dann Jellyfin starten

Die Diagnosebefehle erneut ausführen. Der PVR muss `Completed` melden und zu Quell-Snapshot, Volume und Zielpod passen. Vergleiche die übertragenen Bytes. Prüfe, dass der Ziel-PV eine andere UID und einen anderen Speicherpfad hat und dass der Hilfspod der einzige Nutzer des Test-Claims ist.

Für die SQLite-Prüfung einen freigegebenen Prüfcontainer mit `sqlite3` am **Testvolume** verwenden. Bei `ReadWriteOncePod` zuerst den Abschluss der Volume-Wiederherstellung bestätigen und den Hilfspod entfernen, bevor ein anderer Pod den Claim einbindet. Hauptdatei und vorhandene WAL-/SHM-Dateien zusammen lassen. Die Abfragen beziehen sich auf das Jellyfin-Schema des Beispiels. `integrity_check` deckt Fremdschlüsselverletzungen nicht ab.[7]

```bash
DB=/config/data/jellyfin.db
test -s "$DB" || exit 1
sqlite3 -readonly -bail "$DB" <<'SQL'
PRAGMA integrity_check;
PRAGMA foreign_key_check;
SELECT count(*) AS users FROM Users;
SELECT count(*) AS records, sum(IsFavorite) AS favorites,
       sum(PlaybackPositionTicks > 0) AS resume_points FROM UserData;
SQL
```

Erwartet: `ok`, keine Zeilen für `foreign_key_check` und plausible Zähler **zum Sicherungszeitpunkt**. Ein erfolgreicher Exit-Code von `sqlite3` allein genügt nicht. Bei Abweichungen die Testkopie für die Analyse behalten. Eine Dateisicherung im laufenden Betrieb garantiert keinen konsistenten Zeitpunkt für alle Dateien.[3]

Erst nach positiver Prüfung den Prüfcontainer und gegebenenfalls den eindeutig identifizierten Hilfspod entfernen, **nicht den Claim**. Die Bibliotheken für den Test nur lesbar einbinden und vor dem Start auf Zugriff prüfen. Bei fehlenden Pfaden nicht starten. Das wiederhergestellte Deployment darf erst jetzt auf eine Replika gehen.

```bash
test "${DST:?}" = streaming-drill || exit 1
kubectl -n "$DST" scale deployment/jellyfin --current-replicas=0 --replicas=1
kubectl -n "$DST" rollout status deployment/jellyfin --timeout=180s
kubectl -n "$DST" get pods,pvc,endpointslices
kubectl -n "$DST" port-forward service/jellyfin 18096:8096
```

In einem zweiten Terminal:

```bash
curl -fsS http://127.0.0.1:18096/health
curl -fsS http://127.0.0.1:18096/System/Info/Public
```

**Abnahme:** `Healthy`, erwartete Version, abgeschlossener Einrichtungsassistent und funktionierende Anmeldung. Im Browser einen bekannten Titel fortsetzen. Ein leerer Server kann ebenfalls `Healthy` sein. Danach Port-Forward beenden, Testinstanz stoppen und nur die freigegebenen Testressourcen nach Abgleich der UIDs und der Reclaim Policy entfernen. Den produktiven Dienst und dessen PVC nochmals prüfen.

## Sources

[1] [Kubernetes: ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset)

[2] [Kubernetes: Storage Classes](https://kubernetes.io/docs/concepts/storage/storage-classes)

[3] [Velero 1.19: File System Backup](https://velero.io/docs/v1.19/file-system-backup)

[4] [Velero 1.19: Restore Resource Modifiers](https://velero.io/docs/v1.19/restore-resource-modifiers)

[5] [Velero 1.19: Restore Reference](https://velero.io/docs/v1.19/restore-reference)

[6] [Kubernetes: Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies)

[7] [SQLite: PRAGMA Statements](https://www.sqlite.org/pragma.html)
