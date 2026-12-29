---
title: "llama.cpp vs. vLLM: Die Wahl der richtigen KI-Inferenz-Engine"
description: "Vergleich von llama.cpp und vLLM 2026: Architekturen, PagedAttention, Continuous Batching, Benchmarks und der praktische Entscheidungspfad je nach Hardware und Lastprofil."
published: true
date: 2026-12-02T10:30:00.000Z
tags: blog, ai
editor: markdown
dateCreated: 2026-12-02T10:30:00.000Z
---

# llama.cpp vs. vLLM: Die Wahl der richtigen KI-Inferenz-Engine

**Zum Anschauen: LLM Inference Engines 2026**

<video controls preload="none" style="width: 100%; max-width: 1280px;" aria-label="LLM Inference Engines 2026">
  <source src="/_files/video/llm-inference-engines-2026.mp4" type="video/mp4">
</video>

[Video direkt öffnen (MP4)](/video/llm-inference-engines-2026.mp4)

**Zum Anhören: Warum Inference-Engines über KI-Performance entscheiden**

<audio controls preload="none" aria-label="Warum Inference-Engines über KI-Performance entscheiden">
  <source src="/_files/audio/warum-inference-engines-ueber-ki-performance-entscheiden.m4a" type="audio/mp4">
</audio>

[Audio direkt öffnen (M4A)](/audio/warum-inference-engines-ueber-ki-performance-entscheiden.m4a)

Die Auswahl der passenden Inferenz-Engine bestimmt im Jahr 2026 maßgeblich die Leistung, die Betriebskosten und die Skalierbarkeit lokaler Large Language Models (LLMs). Während die Wahl des Modellgewichts oft im Mittelpunkt steht, zeigt die Praxis in der KI-Entwicklung, dass die zugrundeliegende Softwarearchitektur der Inferenz-Engine den tatsächlichen Engpass für Durchsatz und Latenz bildet. Unter den Open-Source-Inferenz-Frameworks haben sich zwei Technologiestacks als führende Standards etabliert: llama.cpp und vLLM.

Obwohl beide Frameworks das gleiche Ziel verfolgen – die effiziente Ausführung von Open-Weight-Modellen wie Llama 3.1 oder Mistral ohne Abhängigkeit von proprietären Cloud-APIs –, basieren sie auf fundamental unterschiedlichen Designphilosophien. Dieser Artikel bietet einen umfassenden technischen Vergleich beider Systeme, gestützt auf aktuelle Leistungsbenchmarks, Architekturanalysen und praxisnahe Einsatzszenarien.

## 1. Einleitung: Warum Inference-Engines über KI-Performance entscheiden

Seit dem Release von Open-Weight-Modellfamilien wie Meta Llama 2 und Llama 3.1 hat sich das Paradigma der Sprachmodell-Bereitstellung nachhaltig verändert. Entwickler und Unternehmen sind nicht mehr zwingend auf kommerzielle Schnittstellen angewiesen, sondern können leistungsfähige Modelle in der eigenen Infrastruktur betreiben. Dies garantiert die vollständige Datenhoheit, vermeidet verbrauchsabhängige API-Kosten und hebt Rate-Limits auf.

Allerdings stellte sich mit der Verfügbarkeit von Open-Weight-Modellen unmittelbar eine technische Herausforderung ein: Ein unquantisiertes Modell mit 70 Milliarden Parametern (70B) in 16-Bit-Präzision benötigt rund 140 Gigabyte Grafikspeicher (VRAM) allein für die Modellgewichte – zusätzlich zum Arbeitsspeicher für die Aufrechterhaltung des Aufmerksamkeitskontexts (Key-Value-Cache). Selbst kleinere 7B-Modelle stoßen in FP16 auf handelsüblicher Hardware an Grenzen.

Aus diesem Spannungsfeld zwischen theoretischer Modellverfügbarkeit und praktischer Hardwarebegrenzung entstanden spezialisierte Inferenz-Engines. Sie lösen zwei komplementäre Probleme:

1. Ressourcenkomprimierung: Wie lassen sich große Modelle auf konsumentennaher Hardware oder einzelnen Grafikkarten betreiben?
2. Durchsatzoptimierung: Wie können Grafikprozessoren (GPUs) bei gleichzeitigen Zugriffen vieler Nutzer optimal ausgelastet werden?

Während llama.cpp das Ziel verfolgte, KI-Inferenz auf Alltags-CPUs und Konsumenten-Hardware zugänglich zu machen, wurde vLLM speziell für die hochparallele Server-Inferenz auf Enterprise-GPUs entwickelt.

## 2. Übersicht: Die Kontrahenten im Porträt

Um die architektonischen Unterschiede zwischen llama.cpp und vLLM zu verstehen, hilft ein Blick auf die Herkunft, die Kerntechnologien und die primären Zielgruppen beider Projekte.

### llama.cpp: Effiziente Inferenz auf Konsumenten-Hardware und Edge-Geräten

Das von Georgi Gerganov initiierte Projekt llama.cpp entstand mit der Zielsetzung, Llama-Modelle in reines, treiberfreies C/C++ zu portieren. Es verzichtet bewusst auf schwere Python-Laufzeitumgebungen oder komplexe Abhängigkeiten.

* Kernphilosophie: Maximale Hardware-Kompatibilität und minimale Hürden bei der lokalen Ausführung.
* Zielhardware: Moderne Hauptprozessoren (CPUs mit AVX2, AVX-512 oder ARM NEON-SIMD), Apple Silicon (über Metal-Beschleunigung) sowie Konsumenten-GPUs (NVIDIA via CUDA, AMD via ROCm, Intel/Vulkan).
* Technisches Herzstück: Die Pionierarbeit bei der Ganzzahl-Quantisierung (4-Bit und 8-Bit) sowie die Entwicklung des Standard-Containerformats GGUF (GPT-Generated Unified Format). GGUF bündelt Modellgewichte, Tokenizer-Konfigurationen und Metadaten in einer einzigen, schnellen Datei.
* Verbreitung: llama.cpp dient als Kern-Engine für populäre Desktop-Anwendungen und Entwickler-Tools wie Ollama, LM Studio, Jan und GPT4All.

### vLLM: Hochdurchsatz-Serving für Server und Cloud-Infrastrukturen

Das ursprünglich an der UC Berkeley entwickelte Framework vLLM richtet sich an Enterprise-Anwendungen und Produktionsumgebungen, in denen Hunderte oder Tausende Anfragen parallel verarbeitet werden müssen.

* Kernphilosophie: Maximale GPU-Auslastung und hoher Durchsatz bei gleichzeitiger Begrenzung des Latenzanstiegs unter Last.
* Zielhardware: High-End-Grafikkarten und Server-Beschleuniger (NVIDIA A100, H100, H200, AMD ROCm, Google TPU, Intel Gaudi).
* Technisches Herzstück: Die Erfindung von PagedAttention zur dynamischen KV-Cache-Speicherverwaltung sowie Continuous Batching zur verzögerungsfreien Verarbeitung dynamisch eingehender Anfragen.
* Verbreitung: vLLM gilt als Industriestandard für das Serving von Sprachmodellen in Kubernetes-Clustern, Cloud-Umgebungen und hochkonkurrierenden API-Endpunkten.

## 3. Architekturen, Benchmarks und Features

Die direkte Gegenüberstellung beider Engines offenbart signifikante Unterschiede in der Speicherarchitektur, den Quantisierungsmethoden und der Verarbeitungsleistung unter verschiedenen Lastprofilen.

### Speicherverwaltung: PagedAttention vs. Sequenzielle Zuweisung

Der größte Flaschenhals bei der Generierung von Tokens ist der Key-Value-Cache (KV-Cache). Dieser speichert Zwischenberechnungen vergangener Tokens, um rechenintensive Aufmerksamkeitsberechnungen bei jedem Generierungsschritt zu vermeiden.

Wie die technische Fachliteratur Inference Engineering ausführt, wächst der KV-Cache linear mit der Kontextlänge und der Anzahl paralleler Nutzer. Bei herkömmlicher Speicherzuweisung wird für jede Anfrage im Voraus ein fester, zusammenhängender Speicherblock reserviert. Dies führt zu zweierlei Problemen:

* Interne Fragmentierung: Kurze Anfragen belegen genauso viel Speicher wie lange Anfragen.
* Externe Fragmentierung: Speicherlücken zwischen reservierten Blöcken können nicht für neue Anfragen genutzt werden.

#### Der Lösungsansatz von vLLM: PagedAttention

vLLM löst dieses Problem durch PagedAttention, indem es die Prinzipien des virtuellen Arbeitsspeichers aus Betriebssystemen auf GPU-VRAM überträgt. Der KV-Cache wird in feste, kleine Seiten (Pages) unterteilt. Speicher wird erst dann dynamisch zugewiesen, wenn während der Generierung neue Tokens entstehen. Dadurch sinkt die Speicherverschwendung von oft über 60 % auf nahezu 0 %. Auf einer einzelnen NVIDIA A100 (80GB) ermöglicht PagedAttention die Erhöhung der Batch-Größe von 2–5 auf 10–50 Anfragen.

#### Der Lösungsansatz von llama.cpp

llama.cpp verarbeitet Anfragen in der Standardkonfiguration sequenziell oder in festen, kleineren Batches. Für die Nutzung als Einzelnutzer-Engine auf Laptops oder Edge-Geräten ist dies äußerst effizient, da der gesamte verfügbare Speicher einer einzelnen Sequenz zugewiesen werden kann. Unter hoher Nebenläufigkeit (Multi-User-Betrieb) führt das Fehlen dynamischen Paging-Managements jedoch zu langen Warteschlangen.

### Verarbeitungsmodell: Continuous Batching vs. Static Queuing

Bei klassischen Deep-Learning-Frameworks werden Eingaben in statischen Batches zusammengefasst. Da unterschiedliche Anfragen unterschiedlich lange Antworten erzeugen, blockieren lange Antworten die GPU, während bereits fertiggestellte Anfragen auf das Ende des Gesamt-Batches warten müssen (Static Batching).

* vLLM (Continuous Batching): Anfragen werden auf Token-Ebene nach jedem Dekodierungsschritt dynamisch in den laufenden Batch eingefügt oder entfernt. Sobald eine Anfrage ihr Stopp-Token erreicht, wird der Slot sofort für eine neue eingehende Anfrage freigegeben. Dies führt zu einer kontinuierlichen 100%igen GPU-Auslastung.
* llama.cpp (Sequential Queuing): Anfragen werden in der Regel nacheinander abgearbeitet. Neue Anfragen müssen warten, bis die vorherige Anfrage vollständig generiert wurde.

### Benchmarks: Leistung im direkten Vergleich

Mehrere unabhängige Benchmark-Analysen – darunter Veröffentlichungen von Red Hat Developer, Deploybase und Local LLM – zeichnen ein klares Bild der Leistungsunterschiede in Abhängigkeit vom Hardware- und Lastprofil.

#### 1. High-Concurrency Server-Benchmark (Llama 3.1 8B auf NVIDIA H200 GPU)

Laut den von Red Hat Developer veröffentlichten GuideLLM-Tests skalieren die beiden Engines bei steigender Anzahl gleichzeitiger Nutzer (Concurrency 1 bis 64) völlig unterschiedlich:

* Gesamtdurchsatz (Tokens pro Sekunde): Bei einer einzelnen Anfrage (Concurrency 1) liefern beide Engines vergleichbare Token-Raten. Bei 64 gleichzeitigen Nutzern erzielt vLLM jedoch einen etwa 44-fach höheren Gesamtdurchsatz als llama.cpp.
* Time-to-First-Token (TTFT / Antwortzeit): Während die Latenz bis zum ersten Token bei vLLM selbst bei 64 parallelen Anfragen stabil im Bereich von 150–200 Millisekunden verbleibt, wächst die TTFT bei llama.cpp aufgrund des sequenziellen Warteschlangenmodells exponentiell an und übersteigt bei 64 Nutzern die Marke von 3 Minuten.

#### 2. Durchsatzvergleich auf Enterprise-Hardware (Llama 70B auf NVIDIA A100 / H100)

Wie die Messungen von Deploybase zeigen, verhalten sich die Durchsatzwerte für ein Llama-70B-Modell wie folgt:

| Inferenz-Engine | Hardware / Präzision | Gesamtdurchsatz (tok/s) | Latenz bis 1. Token (TTFT) |
| --- | --- | --- | --- |
| TensorRT-LLM | NVIDIA H100 (FP8) | ~4.500 - 6.000 tok/s | 150 – 200 ms |
| vLLM | NVIDIA A100 80GB / H100 (FP8) | ~3.500 - 5.200 tok/s | 150 – 200 ms |
| SGLang | NVIDIA A100 80GB | ~2.800 tok/s | 80 – 120 ms (Radix Attention) |
| TGI (HuggingFace) | NVIDIA A100 80GB | ~2.500 tok/s | 200 – 300 ms |
| llama.cpp | CPU (Multi-Core i9 / Xeon) | ~15 – 30 tok/s | 800 – 1.200 ms |

#### 3. Einzelnutzer-Geschwindigkeit auf Konsumenten-Hardware

Untersuchungen des Local LLM Teams zeigen, dass llama.cpp auf Arbeitsplatzrechnern und Laptops seine Stärken ausspielt:

* NVIDIA RTX 4090 (Llama 3.1 8B, 4-Bit Quantisierung):
  1. ExLlamaV2 (EXL2): ~150 tok/s
  2. TensorRT-LLM (TRT Engine): ~140 tok/s
  3. vLLM (AWQ): ~120 tok/s
  4. llama.cpp / Ollama (GGUF Q4_K_M): ~110 tok/s
* Apple M4 Max MacBook Pro (Llama 3.1 8B, 4-Bit):
  1. MLX (MLX 4-Bit): ~82 tok/s
  2. llama.cpp / Ollama (GGUF Q4_K_M): ~65 tok/s

### Quantisierungsformate und Hardware-Ökosystem

Ein wesentliches Unterscheidungsmerkmal ist das unterstützte Modellformat sowie die Abdeckung von Hardware-Architekturen.

Wie in den Übersichtstabellen von lapp0/lm-inference-engines und Local LLM dokumentiert, unterteilen sich die Formate und Features wie folgt:

| Merkmal / Feature | llama.cpp | vLLM |
| --- | --- | --- |
| Primäres Modellformat | GGUF (Single-File Binary) | HF Safetensors, AWQ, GPTQ, FP8 |
| Quantisierungs-Fokus | Int4, Int8 (K-Quants, IQ-Quants) | AWQ, GPTQ, FP8, INT8, INT4 |
| Hauptprozessor (CPU-Only) | Ja (Vollständig optimiert via AVX2/NEON) | Nein |
| Apple Silicon (Metal) | Ja (Native GPU-Beschleunigung) | Nein |
| NVIDIA CUDA | Ja | Ja (Hauptfokus) |
| AMD ROCm / Vulkan | Ja (Vulkan universal einsetzbar) | Ja (ROCm unterstützt) |
| Tensor Parallelismus (TP) | Eingeschränkt | Ja (Nativ über GPUs hinweg) |
| Pipeline Parallelismus (PP) | Nein | Ja |
| Speculative Decoding | Ja (Experimentell) | Ja (Produktionsreif) |
| OpenAI-Kompatible API | Ja (llama-server) | Ja (Nativer Python API Server) |

## 4. Referenzen

Die in diesem Artikel angeführten Daten, Benchmarks und architektonischen Grundlagen basieren auf folgenden wissenschaftlichen und technischen Quellen aus dem vorliegenden Dokumentenbestand:

1. Red Hat Developer (Juni 2026): llama.cpp vs. vLLM: Choosing the right local LLM inference engine, verfasst von Cedric Clyburn. Beinhaltet die GuideLLM-Benchmark-Ergebnisse auf NVIDIA H200 Systemen sowie Einblicke in das llm-d-Projekt für disaggregierte Prefill/Decode-Architekturen.
2. Deploybase Research (Februar 2026): Best LLM Inference Engines 2026: vLLM vs SGLang vs TGI vs llama.cpp | Deploybase. Bietet detaillierte Durchsatz- und Latenz-Benchmarks auf NVIDIA A100 und H100 GPUs sowie Produktionsarchitekturmuster.
3. Local LLM Team (April 2026): Local LLM Inference Engines Compared: The Definitive 2026 Guide. Vergleichende Performance-Analyse auf RTX 4090, Apple M4 Max und Unternehmens-Servern.
4. Inference Engineering (2026): Ch 4: vLLM, SGLang & TensorRT-LLM, basierend auf dem Fachbuch von Philip Kiely (Baseten Books). Behandelt den GPU-Softwarestack von CUDA-Kernels über Kernel Fusion bis hin zu Orchestrierungs-Layern wie NVIDIA Dynamo.
5. Andrew Lapp et al. (GitHub Repository): lm-inference-engines: Comparison of Language Model Inference Engines. Detaillierte Feature-Matrix zu Optimierungstechniken, Parallelisierungsmethoden und Modellformaten.

## 5. Fazit & Entscheidungspfad: Wann nutzt man welche Engine?

Die Analyse verdeutlicht: Es gibt keine universell "bessere" Inferenz-Engine, sondern lediglich die am besten geeignete Engine für ein konkretes Anforderungsprofil und eine gegebene Hardware-Ausstattung.

### Entscheidungshilfe für die Praxis

```text
                            [Lokales LLM-Projekt]
                                      |
         +----------------------------+----------------------------+
         |                                                         |
[Einzelnutzer / Lokal / Edge]                             [Multi-User / Server / Production]
         |                                                         |
  Welche Hardware?                                          Welche Priorität?
         |                                                         |
 +-------+-------+                                   +-------------+-------------+
 |               |                                   |                           |
[CPU / Mac]   [NVIDIA GPU]                        [Max. Durchsatz]            [Ultra-Niedrige Latenz]
 |               |                                   |                           |
 v               v                                   v                           v
llama.cpp     ExLlamaV2                           vLLM / TensorRT-LLM          SGLang
(oder Ollama) (oder llama.cpp)                    (auf CUDA GPUs)              (Radix Attention)
```

Wählen Sie llama.cpp (oder darauf basierende Wrapper wie Ollama), wenn:

* Sie Modelle lokal auf einem Laptop, Mac (Apple Silicon) oder einem Standard-PC ohne leistungsstarke dedizierte Grafikkarte ausführen möchten.
* Sie im Entwicklungsprozess flexibel bleiben und Modelle durch einfaches Herunterladen von GGUF-Dateien schnell testen wollen.
* Sie Einzelnutzer-Anwendungen, lokale RAG-Prototypen, Agenten-Skripte oder Offline-Edge-Systeme (z. B. in der Industrie oder Medizintechnik) betreiben.
* Die einfache Installation ohne komplexe Python-Abhängigkeiten im Vordergrund steht.

Wählen Sie vLLM, wenn:

* Sie einen zentralen Inferenz-Server oder eine Cloud-Infrastruktur betreiben, die mehr als 5 Anfragen gleichzeitig bedienen muss.
* Sie Zugriff auf NVIDIA-Server-GPUs (A100, H100, H200) haben und das Maximum aus Ihrer Hardware-Investition rausholen müssen.
* Garantierte Antwortzeiten (niedrige Time-to-First-Token) unter hoher Last gefordert sind.
* Sie erweiterte Enterprise-Features wie Tensor-Parallelismus, spekulatives Dekodieren oder eine verteilt ausgerichtete Architektur mit Kubernetes und llm-d benötigen.

### Fazit

Der typische Entwicklungs-Pfad in modernen KI-Projekten beginnt häufig mit dem schnellen Prototyping auf dem eigenen Entwickler-Notebook mittels llama.cpp oder Ollama. Sobald die Lösung jedoch in die Produktionsphase übergeht und mehrere Anwender gleichzeitig bedient werden müssen, führt der Weg am Wechsel zu vLLM auf dezidierter GPU-Infrastruktur kaum vorbei. Da beide Frameworks standardisierte OpenAI-kompatible HTTP-Endpunkte bereitstellen, lässt sich dieser Übergang im Quellcode einer Anwendung meist durch die einfache Anpassung der Basis-URL realisieren.
