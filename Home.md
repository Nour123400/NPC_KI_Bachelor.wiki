# 🟣 Exposé — Bachelorarbeit

## Titel:
**Integration eines KI-gestützten NPCs mit Text-to-Speech, Speech-to-Text und Large Language Model in Unity — Implementierung und Vergleich von Trainingsformen**

## 🔹 Fragestellung
Diese Arbeit beschäftigt sich mit der Implementierung eines KI-gestützten NPCs in Unity, der:

- Eingaben per Speech-to-Text entgegennimmt,
- passend zum Zusammenhang antwortet (mit Hilfe eines Large Language Model),
- und antwortet per Text-to-Speech.

Darüber hinaus werden verschiedene Verfahren zum Training dieser Large Language Models (vollständiges Training, Fine-Tuning, LoRA, QLoRA, Distillation) miteinander verglichen, um herauszufinden, welches für den Anwendungsfall das sinnvollste ist.

## 🔹 Einleitung (Überarbeitet)

Die Interaktivität in Computerspielen hat in den letzten Jahren deutlich zugenommen. Ein entscheidendes Element dieser Interaktivität besteht in der Interaktion mit sogenannten NPCs (Non-Player Characters), die als Figuren in der Spielwelt agieren.

Bisher waren NPCs jedoch oft auf vordefinierte Dialogbäume und Verhaltensformen limitiert.  
Mit der Verfügbarkeit neuer KI-Technologien, insbesondere Large Language Models (LLMs), Text-to-Speech (TTS) und Speech-to-Text (STT), eröffnet sich nun die Möglichkeit, NPCs als unternehmensbasierte Informationsagenten umzusetzen.

Diese NPCs sollen **nicht spontan neues Verhalten entwickeln**, sondern als **kompetente, auf unternehmensspezifische Daten geschulte Informationsressource** agieren. So können sie zum Beispiel Informationen über Standorte, Arbeitsabläufe, Produktdetails oder interne Regelungen aus einer vorhandenen Datenbasis heraus bereitstellen.

## 🔹 Ziel

Ziel dieser Arbeit ist es,

- technische Grundlagen für die Einbindung eines lokalen LLMs in Unity unter Einbindung von STT und TTS aufzubereiten,
- verschiedene Trainingsformen für das LLM für den Anwendungsfall „Spiele-NPC“ umzusetzen,
- und anhand von Leistungs-, Ressourcen-, und Antwortqualitäts-Metriken herauszufinden, welchen Ansatz für den Spielegebrauch am besten geeignet ist.

## 🔹 Vorgehen

### 1️⃣ Implementierung eines funktionalen Prototypen (Monat 1)

- **Blender:** NPC wird erstellt, geriggt und in Unity implementiert.
- **Unity:** UI für Spielergespräch, Audio-Aufzeichnung (STT) und Wiedergabe (TTS) werden eingerichtet.
- **API-Server:** Ein lokalen API (z.B. mit FastAPI) wird erstellt, um das LLM, TTS und STT aus Unity heraus aufzurufen.
- **Training:** Ein kleiner Datensatz für den NPC wird erstellt und das LLM passend für das Spiel (Domäne) fine-tuned.

### 2️⃣ Vergleich der Trainingsformen (Monat 2)

- **Versuchsaufbau:** Volltraining vs. Fine-Tuning vs. LoRA vs. QLoRA vs. Distillation.
- **Training:** Alle Verfahren werden mit identischen Daten und Parametern ausgeführt.
- **Auswertung:** Leistungs-, Ressourcen-, und Antwortqualität werden gemessen und verglichen (Latenz, Perplexität, Loss, Token-Länge, inhaltliches Verständnis).

### 3️⃣ Dokumentation (Monat 3)

- Ergebnisse werden in der Thesis zusammengefasst.
- Grafiken, Leistungsdiagramme und Tabellen werden erstellt.
- Methodik, Ergebnisse und Diskussion werden ausgearbeitet.

## 🔹 Ergebnisse (erwartet)

- Ein funktionierendes Spiel-Szenario mit einem NPC, der per STT Eingaben entgegennimmt, mit seinem eigenen LLM antwortet und per TTS ausgibt.
- Ein Leistungsvergleich, der beschreibt, welches Trainingsverfahren für den Anwendungsfall „Spiel-NPC“ das sinnvollste ist (gemessen an Ressourcenverbrauch, Antwortqualität, Latenz und Implementierungskomplexität).

## 🔹 Beitrag

Diese Arbeit leistet einen Beitrag zum besseren Verständnis,

- **wie KI-gestützte NPCs in Spiele integriert werden können**,  
- **welche Trainingsformen für das Feintuning eines vorhandenen Large Language Models für den Spielegebrauch am sinnvollsten sind**,  
- und **wie Speech-to-Text, Text-to-Speech und LLMs für eine lebendigere, natürlichere Interaktion im Spiel verwendet werden können**.

## 🔹 Gliederung (vorläufig)

1️⃣ Einleitung  
2️⃣ Stand der Technik  
- NPCs in Computerspielen  
- Large Language Models, TTS, STT  
- Trainingsformen (Fine-Tuning, LoRA, QLoRA, Distillation)  
3️⃣ Methodik  
- Implementierung  
- Trainingsverfahren  
- Leistungsvergleich  
4️⃣ Ergebnisse  
- Präsentation der Ergebnisse (Diagramme, Tabellen)  
- Diskussion  
5️⃣ Zusammenfassung und Ausblick
