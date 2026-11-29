---
title: "Erst spezifizieren, dann coden: Personen-Tracking auf der CPU mit YOLO11 und DeepSORT"
description: "Ein System zur Erkennung und Verfolgung von Personen ohne GPU, entworfen anhand einer präzisen technischen Spezifikation (Module, Konfiguration, Rahmenbedingungen) und anschließend per Agentic Coding umgesetzt."
date: 2026-11-27
lastmod: 2026-11-28
slug: personen-tracking-yolo-deepsort-cpu
tags: [Computer Vision, Agentic Coding]
keywords: [YOLO11, DeepSORT, Multi-Object-Tracking, MOT20, CPU, Spezifikation, Agentic Coding]
tldr: "Mit einem Coding-Agenten hängt die Qualität des Ergebnisses vor allem von der Spezifikation ab. Eine Seite, die Verzeichnisstruktur, Verantwortlichkeiten jedes Moduls, Konfiguration und Rahmenbedingungen (nur CPU, Typisierung, Fehlerbehandlung) festlegt, genügte für einen modularen, testbaren Tracker mit YOLO11 + DeepSORT."
problem: "Personen in einem Video erkennen und verfolgen und dabei jeder eine stabile Kennung geben – auf einem Rechner ohne GPU."
context: "Projekt des Moduls RCP217 (Objekterkennung und -verfolgung), 2026 in Python 3.13 per Agentic Coding umgesetzt."
constraints:
  - "Ausführung nur auf der CPU, ausdrücklich erzwungen"
  - "Keine fest codierten Werte: die gesamte Konfiguration in einer YAML-Datei"
  - "Vorgegebene Architektur, ein Modul pro Verantwortlichkeit"
  - "Feinabstimmung auf dem Datensatz MOT20 möglich"
stack: [Python, YOLO11, DeepSORT, OpenCV, PyYAML, pytest, Claude Code]
outcome: "Ein Kommandozeilenwerkzeug, das Personen in einem Video oder per Webcam verfolgt, mit eingezeichneten Kennungen und Bewegungsbahnen, einem Skript zur Feinabstimmung auf MOT20 und Tests. [ZU BESTÄTIGEN: gemessene FPS auf dem verwendeten Rechner, Ergebnis im Modul]"
faq:
  - q: "Kann man Personen ohne GPU in Echtzeit verfolgen?"
    a: "Ja, wenn man einen leichten Detektor wie YOLO11 Nano wählt und den Tracker entsprechend einstellt. Die Projektdokumentation nennt als erwartete Größenordnung 8 bis 12 Bilder pro Sekunde auf einem Prozessor der Klasse Intel i7 oder Apple M1; der tatsächliche Wert hängt von der Videoauflösung ab."
  - q: "Was ist der Unterschied zwischen YOLO und DeepSORT?"
    a: "YOLO erkennt Objekte Bild für Bild, ohne Gedächtnis. DeepSORT verknüpft diese Erkennungen über die Zeit: Es gibt jeder Person eine Kennung und behält sie von Bild zu Bild bei – mithilfe eines Bewegungsmodells und visueller Merkmale zur Re-Identifikation."
  - q: "Wie setzt man einen Coding-Agenten richtig ein?"
    a: "Indem man ihm eine Spezifikation statt einer Idee gibt: erwartete Verzeichnisstruktur, Verantwortlichkeit jedes Moduls, Konfigurationsformat, nicht verhandelbare Rahmenbedingungen und Code-Regeln. Der Agent muss die Architektur nicht mehr erraten, und das Ergebnis lässt sich Punkt für Punkt am Dokument prüfen."
---
Mit einem Coding-Agenten hängt die Qualität des Ergebnisses zuerst von der Qualität des Auftrags ab. Für ein Projekt
zur Erkennung und Verfolgung von Personen auf der CPU habe ich eine einseitige technische Spezifikation geschrieben,
bevor die Umsetzung per Agentic Coding begann. Das Ergebnis: ein modulares, konfigurierbares und testbares System mit
YOLO11 + DeepSORT, das ohne GPU läuft.

## Jede Person verfolgen, ohne GPU

Das Projekt des Moduls RCP217 drehte sich um ein Erkennungs- und Tracking-System: jede Person in einem Video erkennen
und ihr vom Anfang bis zum Ende der Sequenz dieselbe Kennung lassen. Von Anfang an gesetzte Bedingung: Alles muss auf
der CPU laufen, ohne jede Abhängigkeit von einer GPU.

## Drei Fallen in einer einzigen Aufgabe

**Erkennen reicht nicht.** Ein Detektor wie YOLO arbeitet Bild für Bild, ohne Gedächtnis. Eine Person zu verfolgen
heißt, die Erkennungen über die Zeit zu verknüpfen – trotz Überkreuzungen, Verdeckungen und verpasster Erkennungen.

**Die CPU erzwingt Kompromisse.** Ohne GPU zählt jede Entscheidung: Modellgröße, Konfidenzschwelle, Anzahl der
Bestätigungen, bevor eine Bahn gilt. Diese Einstellungen müssen sich ändern lassen, ohne den Code anzufassen.

**Ein Coding-Agent improvisiert, wenn man ihn lässt.** Ein vager Auftrag ergibt eine beliebige Architektur, fest
codierte Werte und versteckte GPU-Abhängigkeiten. Der Code läuft vielleicht, aber niemand will ihn warten.

## Die Optionen, die nicht trugen

| Option | Warum ich sie verworfen habe |
|---|---|
| Den Agenten direkt um „einen Personen-Tracker“ bitten | Unvorhersehbare Architektur, nicht gegen eine schriftliche Erwartung prüfbar |
| Ein größeres Erkennungsmodell (YOLO11 medium oder large) | Zu langsam auf der CPU; als Konfigurationsoption beibehalten |
| Eine GPU-Lösung in der Cloud | Außerhalb der Projektvorgaben |

## Eine Seite Spezifikation, dann der Code

```text
config.yaml ─► main.py
                 │  Video oder Webcam (OpenCV, Bild für Bild)
                 ▼
        YoloDetector (YOLO11n, CPU erzwungen, nur Klasse „Person“)
                 │  Boxen + Konfidenzen
                 ▼
        DeepSortTracker (stabile Kennungen, Re-Identifikation)
                 │  Bahnen
                 ▼
        draw_utils (Boxen, Kennungen, Bewegungsbahnen) ─► annotiertes Video
```

**Die Spezifikation legt die Verzeichnisstruktur fest**, ein Modul pro Verantwortlichkeit: Erkennung, Verfolgung,
Hilfsfunktionen für Geometrie und Video, Visualisierung. Jede Klasse hat dort ihre Rolle, ihre Ein- und Ausgaben.

**Die gesamte Konfiguration steckt in einer YAML-Datei**: Modell, Konfidenz- und IoU-Schwellen, verfolgte Klassen,
DeepSORT-Parameter (`max_age`, `n_init`, `max_iou_distance`), Videoquelle. Der Wechsel von einem Video zur Webcam oder
von einem Nano- zu einem Medium-Modell geschieht ohne Codeänderung.

**Die CPU wird ausdrücklich erzwungen**, damit keine Bibliothek standardmäßig nach einer GPU sucht.

**Ein Abschnitt der Spezifikation richtet sich an den Coding-Agenten**: Typisierung aller Funktionen, Fehlerbehandlung
beim Laden von Dateien und Modellen, vektorisierte NumPy-Operationen statt verschachtelter Schleifen, automatisches
Anlegen des Ausgabeordners.

**Ein separates Trainingsskript** stimmt den Detektor auf den Datensatz MOT20 ab, mit Hyperparametern auf der
Kommandozeile.

## Was es gebracht hat

Ein Kommandozeilenwerkzeug, das Personen in einem Video oder per Webcam verfolgt, ihre Boxen, Kennungen und
Bewegungsbahnen einzeichnet und sich auf MOT20 abstimmen lässt. Die Dokumentation nennt als erwartete Größenordnung
8 bis 12 Bilder pro Sekunde mit YOLO11 Nano auf einem Prozessor der Klasse Intel i7 oder Apple M1.

[ZU BESTÄTIGEN: gemessene Bilder pro Sekunde auf dem verwendeten Rechner, Ergebnis im Modul.]
