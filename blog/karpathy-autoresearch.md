---
title: "Der Karpathy-Loop: Wie KI-Agenten selbstständig experimentieren"
description: "Karpathys autoresearch erklärt: Experimentierschleife, val_bpb, feste Zeitbudgets und die Grenzen autonomer Code- und Prompt-Optimierung."
published: true
date: 2026-12-01T06:30:56.684Z
tags: blog, ai
editor: markdown
dateCreated: 2026-12-01T06:30:56.684Z
---

# Der Karpathy-Loop: Wie KI-Agenten selbstständig experimentieren – und was dabei wirklich optimiert wird

**Zum Anschauen: Autonome KI-Forschung**

<video controls preload="none" style="width: 100%; max-width: 1280px;" aria-label="Autonome KI-Forschung">
  <source src="/_files/video/autonome-ki-forschung.mp4" type="video/mp4">
</video>

[Video direkt öffnen (MP4)](/video/autonome-ki-forschung.mp4)

**Zum Anhören: Der Karpathy-Loop optimiert Code über Nacht**

<audio controls preload="none" aria-label="Der Karpathy-Loop optimiert Code über Nacht">
  <source src="/_files/audio/karpathy-loop-optimiert-code-ueber-nacht.m4a" type="audio/mp4">
</audio>

[Audio direkt öffnen (M4A)](/audio/karpathy-loop-optimiert-code-ueber-nacht.m4a)

Ein KI-Agent verändert Trainingscode, startet einen Versuch, prüft das Ergebnis und entscheidet, ob die Änderung bleiben darf. Danach beginnt er von vorn. Genau diesen Ablauf beschreibt Andrej Karpathys Open-Source-Projekt **autoresearch**: ein kleines Experimentiersystem, das einen Coding-Agenten an einem Sprachmodell-Training arbeiten lässt – auch über Nacht.[1]

Das klingt nach einer Maschine, die sich selbst verbessert. Präziser ist jedoch: Ein Agent sucht innerhalb eines vorgegebenen Experimentierrahmens nach besseren Varianten. Was als „besser“ gilt, bestimmen die Messgröße, die Daten und die verfügbaren Ressourcen. Im Originalprojekt ist das Ziel ein möglichst niedriger Validierungswert nach einem festgelegten Trainingszeitbudget.[1][2]

Der interessante Gedanke dahinter ist nicht grenzenlose Autonomie, sondern ein klar organisierter Kreislauf: **verändern, ausführen, messen, behalten oder verwerfen.**[1]

## 1. Was Karpathys autoresearch tatsächlich macht

Die Referenzimplementierung verwendet ein vereinfachtes Single-GPU-Trainingssystem auf Basis von Karpathys Projekt **nanochat**. Als Voraussetzung nennt das README eine NVIDIA-GPU, Python ab Version 3.10 und den Paketmanager `uv`; getestet wurde das Setup auf einer H100.[1]

Der Coding-Agent ist dabei nicht das Modell, das gerade trainiert wird. Die Dokumentation sieht vor, einen externen Agenten wie Claude Code oder Codex auf das Repository anzusetzen. Dieser bearbeitet den Trainingscode und führt die Experimente aus.[1][2]

Auch „Selbstverbesserung“ braucht deshalb eine Einordnung: Optimiert wird zunächst das Trainingsverfahren beziehungsweise die Modellkonfiguration im Repository – nicht automatisch das zugrunde liegende Sprachmodell des Coding-Agenten.[1][2]

### Drei zentrale Dateien – nicht nur drei Dateien im Repository

Karpathy konzentriert den Ablauf auf drei zentrale Dateien. Daneben enthält das Repository weitere Dateien, etwa für Abhängigkeiten und Dokumentation.[1]

| Datei | Aufgabe | Rolle im Experiment |
| --- | --- | --- |
| `train.py` | GPT-Modell, Optimierer und Trainingsschleife | Der Agent darf diese Datei verändern. |
| `prepare.py` | Datenvorbereitung, Tokenizer, Datenladen und Evaluation | Bleibt während der Suche unverändert. |
| `program.md` | Arbeitsanweisungen für den Coding-Agenten | Wird vom Menschen als Versuchsprotokoll gestaltet. |

Diese Arbeitsteilung ist ausdrücklich im README und in den Agentenanweisungen beschrieben.[1][2]

In `train.py` darf der Agent beispielsweise Architektur, Lernraten, Optimierer oder Batch-Größen verändern. Die Ausgangsversion kombiniert Muon und AdamW als Optimierer. `prepare.py` stellt unter anderem die Datenvorbereitung und das Training eines BPE-Tokenizers bereit.[1]

**Wichtig: „Nicht verändern“ ist hier zunächst eine Anweisung.** Die Datei `program.md` verbietet Änderungen an `prepare.py` und am Evaluierungsverfahren. Daraus allein folgt keine technisch erzwungene Schreibsperre. Für Claude Code weist auch die Herstellerdokumentation darauf hin, dass Markdown-Anweisungen Kontext sind und keine erzwungene Konfiguration.[2][8]

## 2. So funktioniert die Experimentierschleife

Der Ablauf beginnt mit einem eigenen Experimentierbranch und einer unveränderten Baseline. Erst danach soll der Agent neue Varianten ausprobieren.[2]

Die eigentliche Schleife sieht so aus:[2]

1. Den aktuellen Git-Stand und die bisherigen Ergebnisse prüfen.
2. Eine experimentelle Änderung an `train.py` vornehmen.
3. Die Änderung committen.
4. Den Trainingslauf ausführen und die Messwerte auslesen.
5. Den Versuch in `results.tsv` protokollieren.
6. Eine Verbesserung behalten oder den Branch auf den vorherigen Stand zurücksetzen.
7. Die nächste Idee testen.

Das Commit entsteht in diesem Ablauf also **vor** der Messung. Schlechtere Varianten werden anschließend per Git-Reset verworfen; sie bleiben nicht zwangsläufig Teil der fortlaufenden Branch-Historie. Für die Versuchsübersicht ist deshalb auch `results.tsv` wichtig: Die Datei erfasst Commit-Kennung, Messwert, Speicherbedarf, Status und Beschreibung des Experiments.[2]

Die Anleitung unterscheidet zwischen `keep`, `discard` und `crash`. Zudem nennt sie ein Einfachheitskriterium: Ein kleiner Messgewinn muss zusätzliche Codekomplexität nicht rechtfertigen; eine Vereinfachung kann dagegen auch ohne deutlichen Kennzahlgewinn wertvoll sein.[2]

Der Originalablauf soll nach der anfänglichen Bestätigung weiterlaufen, bis ein Mensch ihn unterbricht. Ein einzelner Versuch, der länger als zehn Minuten dauert, soll abgebrochen und als Fehlschlag behandelt werden.[2]

## 3. Fünf Minuten Training sind nicht fünf Minuten Gesamtlaufzeit

Das feste Budget gehört zu den wichtigsten Designentscheidungen. Die Referenz setzt `TIME_BUDGET` auf 300 Sekunden; das README beschreibt dies als Trainingszeit ohne Start- und Kompilierungsaufwand.[1][3]

Der Quellcode zeigt die praktische Umsetzung: Die ersten Schritte werden bei der akkumulierten Trainingszeit nicht mitgezählt. Nach dem Training folgt die Validierung. Außerdem gibt das Skript Trainingszeit und Gesamtlaufzeit getrennt aus.[4]

Die häufig genannte Größenordnung von etwa zwölf Experimenten pro Stunde beziehungsweise ungefähr hundert über Nacht ist daher als **Orientierung aus der Projektdokumentation** zu verstehen – nicht als garantierter Durchsatz. Zusätzliche Zeit entsteht unter anderem durch Codeänderungen, Initialisierung, Evaluation und mögliche Fehlerbehebung.[1][2][4]

Auch die Vergleichbarkeit hat Grenzen. Karpathy weist ausdrücklich darauf hin, dass Ergebnisse auf unterschiedlichen Rechenplattformen nicht direkt vergleichbar sind. Das feste Zeitbudget richtet die Suche auf die jeweilige Hardware aus, statt einen hardwareunabhängigen Wettbewerb zu schaffen.[1]

## 4. Was `val_bpb` misst – und was nicht

Die zentrale Kennzahl heißt **Validation Bits per Byte**, im Programm `val_bpb`. Niedriger ist besser. Die Implementierung summiert den Vorhersageverlust auf Validierungsdaten, rechnet ihn in Bits um und normiert ihn auf die zugehörige Bytezahl.[1][3]

Das README hebt hervor, dass diese Kennzahl unabhängig von der Vokabulargröße ist. Im vorgesehenen Experimentierablauf bleibt der Tokenizer dennoch Teil der festen Infrastruktur: Der Agent darf `prepare.py` nicht verändern.[1][2]

Ein niedrigerer `val_bpb`-Wert ist damit ein besseres Ergebnis **für diese Messaufgabe**. Er ist nicht gleichbedeutend mit einer umfassenden Bewertung von Gesprächsqualität, Sicherheit oder Alltagstauglichkeit; das Evaluierungsverfahren berechnet eine Vorhersagekennzahl auf Validierungsdaten.[3]

### Ein unveränderter Benchmark löst nicht jedes Bewertungsproblem

Die Trennung zwischen veränderbarem Code und festem Evaluierungsverfahren ist ein wesentlicher Teil des Projekts.[2] Sie ersetzt aber keine saubere Prüfung der Generalisierung: Die scikit-learn-Dokumentation erläutert, dass wiederholte Parameterwahl anhand derselben Bewertungsdaten zu Überanpassung führen kann. Für eine abschließende Bewertung soll deshalb ein separat zurückgehaltener Testsatz verwendet werden.[7]

**Methodische Empfehlung für eigene Anwendungen:** Die Schleife darf ihre Varianten auf einem Entwicklungs- oder Validierungssatz auswählen. Die abschließende Erfolgskontrolle sollte auf Daten erfolgen, die nicht zur laufenden Auswahl verwendet wurden. Das ist eine aus der Evaluierungsmethodik abgeleitete Empfehlung, keine hier behauptete Zusatzfunktion des Originalprojekts.[7]

## 5. Markdown als Versuchsprotokoll

Bei autoresearch beschreibt `program.md`, welche Dateien verändert werden dürfen, wie die Baseline entsteht, welche Kennzahl zählt und wie Fehler behandelt werden. Karpathy formuliert die menschliche Aufgabe im README ausdrücklich als Arbeit an diesen Markdown-Anweisungen statt an den Python-Dateien.[1][2]

Das ist eine konkrete Arbeitsteilung: Der Mensch gestaltet den Rahmen, der Agent führt die darin beschriebenen Experimente aus.[1]

Eine ähnliche Nutzung von Markdown gibt es bei Claude Code: `CLAUDE.md` dient dort dazu, dauerhafte Projektanweisungen bereitzustellen. Die Herstellerdokumentation betont allerdings auch hier den Unterschied zwischen Anweisungen und technischen Kontrollmechanismen.[8]

Die redaktionelle Schlussfolgerung daraus: Ein gutes Versuchsprotokoll sollte nicht nur sagen, **was** optimiert werden soll. Es sollte ebenso festhalten, was unverändert bleibt, wie Ergebnisse geprüft werden und wann ein Mensch wieder übernehmen muss.

## 6. Vom Modelltraining zur Agentenoptimierung

Eine konkrete Übertragung bietet das Repository **`hwchase17/autoresearch-agents`**. Es bezeichnet Karpathys Projekt ausdrücklich als Inspiration und verwendet LangSmith für Beobachtbarkeit und Evaluation.[5]

Hier verändert der Coding-Agent nicht `train.py`, sondern `agent.py`. Als mögliche Änderungen nennt die Dokumentation Prompts, Werkzeuge und Agentenarchitektur. Die Dateien `run_eval.py` und `dataset.json` werden vor dem Start an den Anwendungsfall angepasst und bleiben während der Schleife fest.[5]

| Aspekt | Karpathys autoresearch | Autoresearch for Agents |
| --- | --- | --- |
| Veränderbares Objekt | `train.py` | `agent.py` |
| Bewertungsrahmen | Modelltraining und Validierung | Evaluierungspipeline mit LangSmith |
| Zielgröße | Möglichst niedriger `val_bpb` | Möglichst hoher Evaluierungsscore |
| Fester Teil | Daten- und Evaluierungsinfrastruktur | Evaluierungsskript und Datensatz |

Diese Gegenüberstellung folgt der Dokumentation des Agentenprojekts.[5]

Das Beispiel zeigt eine tatsächliche Adaption des Musters. Es belegt nicht, dass beliebige Agenten durch unbegrenzte Wiederholung zuverlässig besser werden. Welche Fähigkeiten bewertet werden, hängt hier von den konkret eingerichteten Evaluatoren und Testfällen ab.[5]

## 7. Der „Universal Skill“: Prompt-Optimierung statt freier Codeänderungen

Ein weiteres Community-Projekt ist **„Andrej Karpathy’s Autoresearch — As a Universal AI Skill“** von `balukosuri`. Seine `SKILL.md` beschreibt eine Schleife zur Optimierung von Prompts und Prozessen.[6]

Die Anleitung trennt zunächst Planung und Ausführung: Im Plan-Modus werden Repository, Ziel und Bewertungskriterien untersucht. Nach der Zustimmung folgt der Ausführungsmodus mit Baseline und Experimentierschleife.[6]

Vorgesehen sind vier bis sechs binäre Kriterien. Die Bewertung erfolgt entweder über ein Kommando mit bestanden/nicht bestanden oder über ein Sprachmodell als Bewerter. Programmatische Prüfungen sollen bevorzugt werden, wenn ein verlässlicher Check verfügbar ist.[6]

Der Arbeitsstand liegt unter `.autoresearch/`:[6]

- `prompt.txt`: die aktuell untersuchte Prompt-Variante;
- `best_prompt.txt`: die bisher beste Variante nach den Auswahlregeln;
- `state.json`: Zustand, Messwerte und Stichprobenverwaltung;
- `results.jsonl`: das fortlaufende Versuchsprotokoll.

Nach fünf aufeinanderfolgenden Versuchen ohne Verbesserung sieht die Anleitung einen neuen Prompt-Entwurf vor. Als Abbruchbedingungen nennt sie unter anderem einen ausdrücklichen Nutzerstopp, drei aufeinanderfolgende perfekte Bewertungen oder 50 Zyklen ohne Verbesserung in den letzten 20.[6]

**Die entscheidende Einschränkung:** Die Betriebsregeln untersagen ausdrücklich Änderungen am Quellcode des Nutzers. Das Repository dient als schreibgeschützte Eingabe; optimiert wird der Prompt. Eine Beschreibung als allgemeines Werkzeug für autonome Quellcodeverbesserung wäre deshalb zu weitgehend.[6]

Ebenso sind Ja/Nein-Kriterien nicht automatisch objektive Messungen: Die Anleitung selbst unterscheidet zwischen ausführbaren Prüfungen und `llm-judge`-Urteilen und sieht zusätzliche skeptische Neubewertungen vor.[6]

## 8. Was auf kleinerer Hardware möglich ist

Das Originalprojekt nennt NVIDIA als Voraussetzung und die H100 als getestete Plattform. Für andere Umgebungen verweist das README auf Community-Forks, darunter `miolini/autoresearch-macos`, `trevin-creator/autoresearch-mlx`, `jsegov/autoresearch-win-rtx` und `andyluo7/autoresearch` für AMD.[1]

Für kleinere Systeme empfiehlt Karpathy unter anderem:[1]

- einen enger gefassten Datensatz wie TinyStories;
- eine geringere Modelltiefe;
- kürzere Sequenzen;
- weniger Validierungstokens;
- kleinere Batch-Größen;
- gegebenenfalls ein einfacheres Attention-Muster.

Das sind dokumentierte Anpassungsvorschläge, keine hier überprüften Leistungszusagen für einzelne Geräte.[1]

Wichtig ist die Trennung von **Einrichtung** und **Experiment**: Manche dieser Anpassungen betreffen `prepare.py`. Sie gehören damit zur bewussten Vorbereitung eines veränderten Setups und nicht zu den erlaubten Eingriffen des Agenten in einer bereits laufenden Suche.[1][2]

## 9. Was sich für eigene Projekte daraus ableiten lässt

Die folgenden Punkte sind Empfehlungen aus den beschriebenen Projektregeln und der Evaluierungsmethodik – keine zusätzlich gemessenen Projektergebnisse:

1. **Den Suchraum klein halten.** Ein klar abgegrenztes veränderbares Objekt erleichtert die Prüfung der Änderungen.[1]
2. **Mit einer Baseline beginnen.** Ohne Ausgangsmessung fehlt der Bezugspunkt für spätere Varianten.[2]
3. **Die Bewertung während einer Versuchsreihe stabil halten.** Im Originalprojekt bleiben Evaluierung und Dateninfrastruktur unverändert.[2]
4. **Versuche protokollieren, nicht nur Gewinner sammeln.** Auch Abstürze und verworfene Ideen gehören in die Auswertung.[2]
5. **Auswahl und Abschlussprüfung trennen.** Ein besserer Validierungswert sollte durch eine unabhängige Abschlussbewertung ergänzt werden.[7]
6. **Anweisungen nicht mit Zugriffsschutz verwechseln.** Wer Grenzen technisch erzwingen muss, sollte sich nicht allein auf Markdown-Regeln verlassen.[8]

## Fazit: Autonomie braucht ein überprüfbares Ziel

Karpathys autoresearch demonstriert einen klar abgegrenzten Ablauf: Ein Coding-Agent verändert Trainingscode, führt zeitlich begrenzte Experimente aus und wählt anhand einer festgelegten Kennzahl zwischen Behalten und Verwerfen.[1][2]

Die Community-Projekte zeigen zwei konkrete Übertragungen: die Optimierung einer Agentenimplementierung und die Optimierung von Prompts. Beide übernehmen das Grundmuster, unterscheiden sich aber darin, was verändert und wie bewertet wird.[5][6]

Die wichtigste Schlussfolgerung ist deshalb keine Garantie auf besseren Code über Nacht. Es ist eine Gestaltungsregel: **Autonome Experimente werden erst dann aussagekräftig, wenn Suchraum, Bewertung und Nachweis des Erfolgs sauber voneinander getrennt sind.**

---

*Quellenhinweis: Technische Aussagen wurden anhand der verlinkten Projektdokumentation, Agentenanweisungen und Quelltexte geprüft. Community-Funktionen sind als dokumentierte Abläufe beschrieben, nicht als unabhängig nachgemessene Wirksamkeit. Für diesen Artikel wurden keine eigenen Trainings- oder Optimierungsexperimente durchgeführt.*

## Sources

[1] https://github.com/karpathy/autoresearch — karpathy/autoresearch – README

[2] https://github.com/karpathy/autoresearch/blob/master/program.md — karpathy/autoresearch – agent instructions

[3] https://github.com/karpathy/autoresearch/blob/master/prepare.py — karpathy/autoresearch – preparation and evaluation

[4] https://github.com/karpathy/autoresearch/blob/master/train.py — karpathy/autoresearch – training implementation

[5] https://github.com/hwchase17/autoresearch-agents — hwchase17/autoresearch-agents – README

[6] https://github.com/balukosuri/Andrej-Karpathy-s-Autoresearch-As-a-Universal-Skill/blob/main/SKILL.md — Universal Autoresearch Skill – instructions

[7] https://scikit-learn.org/stable/modules/cross_validation.html — scikit-learn – Cross-validation

[8] https://docs.anthropic.com/en/docs/claude-code/memory — Claude Code – Project instructions
