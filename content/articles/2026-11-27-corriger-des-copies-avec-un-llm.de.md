---
title: "72 Englisch-Aufsätze und ein LLM: alles erlaubt, außer dem Rotstift"
description: "Ein Korrekturwerkzeug, bei dem die KI Fehler findet und erklärt, während der Code die Note berechnet, jedes Zitat prüft und die Daten minderjähriger Schüler schützt."
date: 2026-11-27
lastmod: 2026-12-20
slug: aufsaetze-mit-einem-llm-korrigieren
tags: [KI-Architektur, Agentic Coding, Lokale LLMs]
keywords: [automatische Korrektur, LLM, Ollama, DSGVO, Bildung, strukturierte JSON-Ausgabe, KI-Architektur]
tldr: "Die KI analysiert jeden Aufsatz und liefert JSON; der Code prüft, ob jeder zitierte Fehler wirklich existiert, berechnet die Note und setzt die Korrekturen. Nächster Schritt: die API durch ein lokales Modell ersetzen, ausgewählt per messbarem Benchmark."
problem: "Eine Englischlehrerin an einem französischen Collège muss drei Klassen zu jeder Arbeit detaillierte individuelle Korrekturen zurückgeben – das kostet ganze Abende."
context: "Collège, drei Klassen der „troisième“ (9. Klasse), schriftliche Arbeit (GER-Niveau A1 bis B1), getippte oder handschriftliche Aufsätze Minderjähriger."
constraints:
  - "Eine gerechte, erklärbare Note auf den halben Punkt genau, nach bestehendem Bewertungsraster"
  - "Keine erfundenen Fehler: Jeder zitierte Fehler muss im Aufsatz stehen"
  - "Texte auf Französisch, mit „vous“, für 14- bis 15-Jährige"
  - "Daten Minderjähriger: nichts darf versioniert oder offengelegt werden"
stack: [Python, Jinja2, WeasyPrint, python-docx, Ollama, YAML, Claude Code]
outcome: "Alle 72 Aufsätze der ersten Arbeit korrigiert: eine PDF- und Word-Korrektur pro Schüler, ein anonymes Blatt „Rückmeldung an die Klasse“, eine Auswertung pro Klasse und eine Notendatei. Ein Einspruch ist in etwa einer Minute erledigt. Eine Woche Korrektur auf 15 Minuten verkürzt, und eine Lehrerin, die das Werkzeug sofort übernommen hat."
faq:
  - q: "Kann man ein LLM Aufsätze benoten lassen?"
    a: "Nicht allein. In diesem Projekt vergibt das Modell Punkte Kriterium für Kriterium und erklärt die Fehler, aber die Summe berechnet das Programm, das Längenkriterium wird mechanisch gezählt und jeder zitierte Fehler im Schülertext geprüft. Die Lehrerin liest gegen und kann eine Note mit einer Zeile in einer Datei ändern."
  - q: "Wie verhindert man, dass ein LLM Fehler erfindet?"
    a: "Indem man zu jedem Fehler den exakten Auszug aus dem Aufsatz verlangt und per Programm prüft, ob es diesen Auszug gibt. Ein nicht auffindbarer Auszug löst eine neue Anfrage an das Modell aus. Eine einfache Regel, die die meisten für Schüler sichtbaren Halluzinationen beseitigt."
  - q: "Warum ein lokales Modell statt einer API?"
    a: "Damit die Aufsätze Minderjähriger die Schule oder das Zuhause nie verlassen. Die Architektur ist darauf vorbereitet: Nur der Analyseschritt wechselt die Engine, über eine OpenAI-kompatible API, die Ollama oder vLLM bereitstellt, und ein Benchmark vergleicht jedes lokale Modell vor der Auswahl mit der Referenz."
  - q: "Welche Hardware braucht ein lokales LLM für Korrekturen?"
    a: "Ein Mac M1 mit 16 GB kann ein Modell mit 8 bis 9 Milliarden Parametern betreiben und eine Arbeit mit 75 Aufsätzen über Nacht verarbeiten, laut den Schätzungen des Architekturdokuments. In stärkere Hardware investiert man nur, wenn der Benchmark zeigt, dass die Qualität nicht reicht."
---
Für eine Englischlehrerin an einem Collège habe ich ein Korrekturwerkzeug gebaut, bei dem ein LLM den Text jedes
Schülers analysiert, der Code aber alles in der Hand behält, was exakt sein muss: die Note, die Zitate, das Layout und
den Datenschutz. Ergebnis: 72 Aufsätze mit individueller Korrektur und eine Architektur, die bereit ist für ein lokales
Modell.

Das Modell schlägt Punkte Kriterium für Kriterium vor, mit der Selbstsicherheit eines Navis, das Sie auf
den Acker schickt. Der Code rechnet zusammen, denn eine KI lässt man keine Summe unbeaufsichtigt bilden. Und die
Lehrerin hat das letzte Wort, wie immer.

## Ganze Abende für jede Arbeit

Zu jeder schriftlichen Arbeit möchte die Lehrerin weit mehr als eine Note zurückgeben: unterstrichene Fehler mit
Korrektur und Erklärung, Übungen aus den eigenen Sätzen des Schülers und eine Klassenauswertung. Bei drei Klassen kostet
dieser Detailgrad Abende.

Die erste Arbeit, die durch die Maschine lief, umfasste 72 Aufsätze, getippt oder handschriftlich, auf GER-Niveau
A1 bis B1.

## „Korrigiere und benote“ – der schlechteste Auftrag überhaupt

**Eine Note wird angefochten.** Sie muss einem genauen Raster folgen, auf den halben Punkt, und sich Kriterium für
Kriterium erklären lassen.

**Ein LLM erfindet.** Bitten Sie es, „diesen Aufsatz zu korrigieren“, und es findet manchmal Fehler, die es nicht gibt.
Für einen 14-Jährigen ist ein falscher Fehler schlimmer als ein übersehener.

**Es sind Daten Minderjähriger.** Die Aufsätze tragen Namen und manchmal persönliche Angaben. Nichts darf versioniert
werden, und langfristig sollte nichts die Schule verlassen.

## Was nicht funktionieren konnte

| Option | Warum ich sie verworfen habe |
|---|---|
| Ein Prompt „korrigiere und benote“ | Nicht reproduzierbare Noten, erfundene Fehler, keine Kontrolle |
| Nur eine Grammatikprüfung (à la LanguageTool) | Findet Rechtschreibung, benotet und erklärt aber nicht; als mögliche Vorstufe behalten |
| Eine Online-Korrekturplattform | Schüleraufsätze gehen an einen Dritten |

## Die Rollenverteilung: Die KI erklärt, der Code entscheidet

```text
.docx/.pdf/Fotos ─► extrahieren ─► ANALYSE (LLM) ─► prüfen ─► Übungen ─► Ausgabe
                                    JSON pro Aufsatz  Code      Code       PDF, Word,
                                                                           Auswertungen, noten.csv
```

**Das LLM schreibt nur eine JSON-Datei pro Aufsatz**: Fehler (exakter Auszug, Korrektur, Kategorie, Erklärung), Punkte
pro Kriterium, Stärken und Tipps. Derzeit erzeugt ein marktübliches Modell dieses JSON, das ich aus dem Repository
heraus orchestriere: Raster, Korrekturregeln und erwartetes Format sind dort beschrieben, und das Modell muss sich
daran halten.

**Der Code erledigt alles, was exakt sein muss.** Das Längenkriterium zählt das Programm (Wörter ohne das Zitat, feste
Schwellen); die Summe wird nie vom Modell übernommen, sondern neu berechnet. Ein Schritt `verifier` prüft, ob jeder
zitierte Auszug im Aufsatz steht, ob die Noten auf halbe Punkte fallen, ob die Kategorien existieren und ob kein Text
den Schüler duzt.

**Eine Fehlertaxonomie** ordnet jeder Kategorie eine Regel, ein Beispiel und eine Übung zu. Dieselben Kategorien
speisen die individuellen Korrekturen, das anonyme, projizierbare Blatt „Rückmeldung an die Klasse“ und die
Fördergruppen in der Auswertung für die Lehrerin.

**Ein Einspruch kostet eine Zeile.** Die Lehrerin trägt die Änderung in eine Datei `corrections.yaml` ein und startet
die Ausgabe neu: Alles wird in etwa einer Minute neu erzeugt, ohne die Analyse zu wiederholen.

**Handschriftliche Aufsätze** werden fotografiert; das Modell erstellt eine getreue Abschrift, Fehler inklusive, die
die Lehrerin vor der Korrektur gegenliest.

## Morgen: ein Modell, das das Haus nicht verlässt

Das Architekturdokument ändert nur einen Baustein: Die Analyse läuft über ein OpenAI-kompatibles Gateway (Ollama auf
dem Mac, vLLM auf dem PC), mit einer durch ein JSON-Schema eingeschränkten Ausgabe. Für ein Modell mit 8 bis
30 Milliarden Parametern wird die Aufgabe in verdauliche Stücke zerlegt: Fehler Absatz für Absatz, Checkliste,
Benotung, Text.

Vor der Auswahl vergleicht ein **Benchmark** jedes Kandidatenmodell mit den 72 Referenzanalysen, an einer
geschichteten Stichprobe von 16 Aufsätzen: Recall und Präzision bei den Fehlern, Notenabweichung (im Mittel höchstens
1,5 Punkte, nie mehr als 3), GER-Niveau, Siezen, Geschwindigkeit. Ein Modell unter der Schwelle bei Präzision oder
Notenabweichung scheidet aus, unabhängig von seiner Gesamtpunktzahl. Damit diese Referenz nicht nur „die Meinung eines
anderen Modells“ ist, sieht das Dokument vor, dass die Lehrerin zehn Aufsätze selbst benotet – als Maßstab für alle
Kandidaten.

## Was es gebracht hat

Alle 72 Aufsätze der ersten Arbeit wurden korrigiert: eine PDF- und Word-Korrektur pro Schüler, alle Korrekturen
einer Klasse druckfertig, ein anonymes Rückmeldeblatt, eine Auswertung pro Klasse und eine Notendatei Kriterium für
Kriterium. Das Gateway zu lokalen Modellen und der Benchmark stehen.

Die Korrektur einer Arbeit dauerte eine Woche; jetzt dauert sie 15 Minuten. Die Lehrerin hat das Werkzeug sofort
übernommen. Der Benchmark mit lokalen Modellen ist noch nicht gelaufen.
