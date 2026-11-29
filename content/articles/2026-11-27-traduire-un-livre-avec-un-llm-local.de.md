---
title: "Ein ganzes Buch mit einem lokalen LLM oder jeder beliebigen API übersetzen"
description: "Stridon übersetzt EPUBs, bebilderte PDFs, Untertitel und Webartikel mit Ollama, Claude, GPT oder DeepL – unter Beibehaltung der Dokumentstruktur und mit Fortsetzung an der Stelle, an der es aufgehört hat."
date: 2026-11-27
lastmod: 2026-11-28
slug: ein-buch-mit-einem-lokalen-llm-uebersetzen
tags: [Lokale LLMs, KI-Architektur, Agentic Coding]
keywords: [maschinelle Übersetzung, Ollama, LLM, EPUB, PDF, Open Source, KI-Architektur]
tldr: "Ein Buch mit einem LLM zu übersetzen ist kein Prompt-Problem, sondern ein Dokumentproblem: aufteilen, ohne die Struktur zu zerstören, den Kontext halten, Abbrüche überstehen und das Modell wechseln können. Stridon trennt Engine, Cache, Übersetzer und Formate, um jeden dieser Punkte zu lösen."
problem: "Ein Buch oder ein langes bebildertes PDF mit KI übersetzen, ohne das Layout zu verlieren und ohne beim kleinsten Abbruch von vorn zu beginnen."
context: "Privates, als Open Source veröffentlichtes Werkzeug für die Kommandozeile, mit kostenlosen lokalen Modellen oder kostenpflichtigen APIs."
constraints:
  - "Die Struktur erhalten: Kapitel, Überschriften, Bilder, Fußnoten, zeitcodierte Untertitel"
  - "Mit einem kostenlosen lokalen Modell ebenso funktionieren wie mit rund fünfzehn Diensten"
  - "Eine unterbrochene Übersetzung fortsetzen, ohne Übersetztes erneut zu bezahlen"
  - "Namen und Ton von Kapitel zu Kapitel konsistent halten"
stack: [Python, Ollama, Claude, OpenAI, PyMuPDF, BeautifulSoup, Docker, Claude Code]
outcome: "Ein Werkzeug, veröffentlicht in Version 1.0 auf GitHub, mit Dokumentation auf Französisch, Englisch und Chinesisch, automatisierten Tests und Docker-Image. [ZU BESTÄTIGEN: übersetztes Volumen, bevorzugtes lokales Modell, Zeit für ein Buch]"
faq:
  - q: "Kann man ein Buch mit einem kostenlosen lokalen LLM übersetzen?"
    a: "Ja. Stridon nutzt standardmäßig Ollama auf dem Rechner des Nutzers, ohne Schlüssel und ohne Kosten. Derselbe Befehl funktioniert mit Claude, GPT, Gemini, Mistral, DeepL oder Google Übersetzer, wenn man eine Option ändert – so lässt sich die Qualität am selben Text vergleichen."
  - q: "Wie verliert man eine lange Übersetzung bei einem Abbruch nicht?"
    a: "Jeder übersetzte Abschnitt wird gespeichert, sobald er eintrifft. Bricht die Übersetzung ab, startet man denselben Befehl erneut: Bereits übersetzte Abschnitte werden wiederverwendet und nicht erneut an den Dienst geschickt. Eine andere Darstellung, zweisprachig oder nicht, kostet keine neue Anfrage."
  - q: "Wie bleiben Figurennamen in einer KI-Übersetzung einheitlich?"
    a: "Indem man dem Modell die zuletzt übersetzten Absätze als Kontext mitschickt. Die Kapitel werden dann der Reihe nach übersetzt, und das Modell sieht, wie ein Name oder Begriff kurz zuvor wiedergegeben wurde."
  - q: "Was macht Stridon mit PDFs, die Bilder enthalten?"
    a: "Es baut ein neues PDF, in dem die Übersetzung von Seite zu Seite fließt, die Bilder an ihrem Platz stehen und die Überschriften größer sind. Im zweisprachigen Modus wird jede Originalseite zu einer Seite mit dem Original in Schwarz und der Übersetzung in Blau."
---
Ein Buch mit einem LLM zu übersetzen ist vor allem ein Dokumentproblem: aufteilen, ohne die Struktur zu zerstören, von
Kapitel zu Kapitel konsistent bleiben, Abbrüche überstehen und das Modell wechseln können. Ich habe Stridon entworfen,
ein Open-Source-Werkzeug für die Kommandozeile, das EPUBs, bebilderte PDFs, Markdown, Untertitel und Webartikel mit
einem lokalen Modell über Ollama oder rund fünfzehn Diensten übersetzt und dort weitermacht, wo es aufgehört hat.

## Ein Kapitel in einen Chat zu kopieren ergibt kein übersetztes Buch

Ein DRM-freies Buch, einen PDF-Bericht voller Abbildungen oder einen Webartikel in einer anderen als der
Veröffentlichungssprache zu lesen, bleibt mühsam. Online-Dokumentübersetzer verarbeiten eine Datei nach der anderen,
verlieren oft das Layout und schreiben ihre eigene Engine vor. [ZU BESTÄTIGEN: der private oder Kundenbedarf, der das
Projekt ausgelöst hat]

LLMs übersetzen heute viel besser als noch vor wenigen Jahren, auch lokal. Doch zwischen einem Chat und einem Buch mit
400 Seiten fehlt alles andere.

## Vier Arten, eine 400-Seiten-Übersetzung zu ruinieren

**Die Struktur zerstören.** Ein EPUB mischt Absätze, Überschriften, Fußnotenverweise, Code und Bildunterschriften. Ein
PDF hat nicht einmal Absätze, nur auf Seiten platzierte Textblöcke. Eine SRT-Datei verlangt, Nummern und Zeitstempel
unverändert zu lassen.

**Beim ersten Abbruch alles verlieren.** Auf Hunderten Seiten kommt es unweigerlich zu einem Netzabbruch, einem
überschrittenen Kontingent oder einer gelegentlichen Ablehnung durch das Modell. Von vorn zu beginnen kostet Zeit und
Geld.

**Den Faden verlieren.** Jede Anfrage kennt die vorherigen nicht: Ein Eigenname oder Fachbegriff kann von Kapitel zu
Kapitel anders übersetzt werden.

**Sich an ein Modell binden.** Ein lokales Modell ist kostenlos und privat, eine API oft besser oder schneller, ein
Spezialdienst wie DeepL bei manchen Sprachpaaren hervorragend. Man muss wählen können.

## Was nicht skalierte

| Option | Warum ich sie verworfen habe |
|---|---|
| In einen KI-Assistenten kopieren | Skaliert nicht auf ein Buch, verliert die Struktur |
| Ein Online-Dienst für Dokumentübersetzung | Nur eine Engine, Layout oft beschädigt, Dokumente gehen an Dritte |
| Ein an eine einzige API gebundenes Skript | Kein Vergleich und kein Wechsel zu einem lokalen Modell möglich |

## Vier Bausteine, die sich nicht in die Quere kommen

```text
Datei ─► Format (EPUB, PDF, TXT, MD, SRT, Web) ─► Abschnitte
                                                    │
                  Übersetzungs-Cache ◄─────────────►│ Engine: Bündelung, Kontext, Parallelität
                                                    │
                     austauschbarer Übersetzer ◄────┘ Ollama, Claude, OpenAI, Gemini, Mistral, DeepL…
                                                    │
                                      Format ─► neu aufgebautes Dokument (übersetzt oder zweisprachig)
```

**Die Formate** wissen, wie man übersetzbare Abschnitte extrahiert und das Dokument wieder aufbaut: ausgewählte Tags
beim EPUB, Bilder an ihrem Platz im PDF, erhaltene Zeitstempel in SRT, unberührter Code in Markdown.

**Die Engine** bündelt Absätze nach Block oder Tokenzahl, schickt mehrere Anfragen parallel und kann dem Modell die
zuletzt übersetzten Absätze mitgeben, damit Ton und Namen konsistent bleiben.

**Der Cache** speichert jeden Abschnitt, sobald er übersetzt ist. Derselbe Befehl setzt dort fort, wo er abgebrochen
wurde; eine Option übersetzt einen einzelnen Abschnitt neu und baut danach die ganze Datei aus dem Cache auf.

**Die Übersetzer** teilen sich eine gemeinsame Schnittstelle. Ollama ist der Standarddienst, lokal und ohne Schlüssel.
Jeder OpenAI-kompatible Server (LM Studio, vLLM, ein Unternehmens-Gateway) wird in einer einfachen JSON-Datei
eingetragen. Für große Mengen halbiert die Batch-API von OpenAI die Kosten.

## Was es gebracht hat

Stridon ist in Version 1.0 auf GitHub veröffentlicht, mit Dokumentation auf Französisch, Englisch und Chinesisch, einem
Architekturleitfaden, der erklärt, wie man einen Dienst oder ein Format ergänzt, automatisierten Tests und einem
Docker-Image. Ich habe es per Agentic Coding entwickelt.

[ZU BESTÄTIGEN: bereits übersetztes Volumen, bevorzugtes lokales Modell, typische Zeit für ein Buch.]
