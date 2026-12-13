---
title: "Ich habe meine Freunde zum Putzen eingeladen"
description: "Mein Roborock S7 lässt sich vom Smartphone der Gäste steuern: eine Webseite auf einem Raspberry Pi 4, ohne App und Konto, die die Grenzen des Roboters umgeht."
date: 2026-12-13
slug: freunde-putzen-roborock-s7
tags: [Vernetzte Geräte, Softwarearchitektur, Agentic Coding]
keywords: [Roborock S7, Roborock Fernsteuerung, Saugroboter steuern, Raspberry Pi 4, python-roborock, Agentic Coding, Hausautomation]
tldr: "Ich habe meinen Roborock S7 so eingerichtet, dass meine Gäste ihn vom Smartphone aus steuern: eine Webseite, die ein Raspberry Pi 4 im Heim-WLAN ausliefert, ohne App und ohne Konto. Sie umgeht die Grenzen des Roboters, der bei Fernsteuerung nicht saugt, und versteht schon einen Gamecontroller."
problem: "Einen Roborock S7 wie ein ferngesteuertes Auto von jedem Smartphone im Haus aus fahren, obwohl der Roboter im Fernsteuerungsmodus nicht saugt."
context: "Privates Projekt zu Hause: ein Roborock S7, ein Raspberry Pi 4 und das Heim-WLAN."
constraints:
  - "Für Gäste nichts zu installieren: keine App, kein Konto"
  - "Der S7 saugt im Fernsteuerungsmodus nicht und fährt höchstens 0,29 m/s"
  - "Der Roboter hält von selbst an, wenn das Smartphone die Verbindung verliert"
  - "Seite ohne Passwort, daher nur im lokalen Netz"
stack: [Roborock S7, Raspberry Pi 4, Python, aiohttp, python-roborock, evdev, JavaScript, systemd, pytest, Playwright, Claude Code]
outcome: "Ein Roborock S7, der sich von jedem Smartphone, jeder Tastatur und jedem USB-Controller im Haus steuern lässt, abgedeckt durch 351 Tests und 100 % Testabdeckung."
faq:
  - q: "Kann der Roborock S7 saugen, während man ihn fährt?"
    a: "Nein. Im Fernsteuerungsmodus fährt der S7, ohne zu saugen, auch in der offiziellen App. Die Seite umgeht das mit „Aspirer ici“ („Hier saugen“), das eine Reinigung von 1 bis 3 Metern um den Roboter startet, und mit Zonen, die man mit dem Finger auf den Plan zeichnet."
  - q: "Muss man den Roboter rooten oder eine App installieren?"
    a: "Nein. Der Roboter bleibt im Originalzustand und ist in der Roborock-App gekoppelt. Ein Raspberry Pi 4 liefert im Heim-WLAN eine Webseite aus, die Gäste in ihrem Browser öffnen."
  - q: "Läuft die Steuerung über die Roborock-Cloud?"
    a: "Nur teilweise. Konto und Karte laufen über die Server von Roborock. Fahr- und Reinigungsbefehle gehen lokal über das Heim-WLAN."
  - q: "Was passiert, wenn das Smartphone beim Fahren das WLAN verliert?"
    a: "Der Roboter hält in weniger als einer Sekunde an. Jeder Fahrbefehl gilt höchstens 0,6 Sekunden und wird nur erneuert, solange jemand den Joystick drückt."
  - q: "Welche Gamecontroller funktionieren?"
    a: "Controller, die Linux erkennt, per USB am Raspberry Pi angeschlossen: Xbox, PlayStation oder 8BitDo. Die Tasten werden nach ihrer Position gelesen, unabhängig von der Marke. Ein kabelloser Controller ist der nächste Schritt."
draft: false
---
Putzen ist eine Tätigkeit, die die Menschheit seit der Steinzeit ausübt, ohne je Gefallen daran gefunden zu haben.
Meine Lösung: meine Freunde einladen, damit sie bei mir putzen. Mein Roborock S7 lässt sich jetzt wie ein
ferngesteuertes Auto fahren, per Smartphone, Gamecontroller oder Tastatur, über eine Webseite, die ein Raspberry Pi 4
ausliefert und die ich mit Agentic Coding gebaut habe.

Keine Sorge, ich drücke ihnen keinen Besen in die Hand. Das wäre unhöflich. Ich drücke ihnen einen Controller in die
Hand.

Agentic Coding heißt, Software zu bauen, indem man einen Coding-Agenten steuert: Ich lege die Spezifikation und die
Leitplanken fest, der Agent schreibt den Code, und die Tests haben das letzte Wort. Hier der Aufbau.

## Das Konzept: Tom Sawyer, Smart-Home-Edition

In Mark Twains Roman muss Tom Sawyer einen Zaun streichen. Er überzeugt seine Freunde, dass das ein Privileg ist, und
sie bezahlen ihn dafür. Ich habe einfach den Zaun durch ein Wohnzimmer ersetzt und die Farbe durch Krümel.

Der Aufbau besteht aus drei Teilen:

- **Ein Roborock S7**: der Angestellte.
- **Ein Raspberry Pi 4**, ein Computer in der Größe einer Bankkarte: der Vorarbeiter. Er stellt eine Webseite im
  Heim-WLAN bereit.
- **Die Gäste**: die Belegschaft, ausgestattet mit dem eigenen Smartphone.

Keine App zu installieren, kein Konto anzulegen. Das WLAN-Passwort ist die Einladungskarte: verbinden, Seite öffnen,
ans Steuer.

Wenn ein Gast fährt, sehen die anderen „Quelqu'un pilote depuis un autre écran“, also „Jemand fährt von einem anderen
Bildschirm aus“. Mit einem Knopf übernimmt man das Steuer. Ohne es zu wollen, habe ich damit einen ganz neuen Grund
für Streit unter Freunden erfunden.

## Die Ausrüstung für die Gäste

Ein guter Chef stellt das Werkzeug. Hier die Ausstattung, verfügbar, sobald man im WLAN ist:

- **Ein Plan der Wohnung.** Jeder Raum hat seine Farbe. Man tippt auf Küche und Flur, und der große Knopf wird zu
  „Küche und Flur reinigen“. Selbst Gäste, die nie die Toilette finden, finden sich zurecht.
- **Ein Joystick auf dem Smartphone.** Schieben zum Fahren, loslassen zum Anhalten. Puristen steuern mit WASD oder
  den Pfeiltasten.
- **Ein Controller am Pi**, für alle, die mit einer Konsole aufgewachsen sind.
- **Der Knopf „Aspirer ici“** („Hier saugen“). Man fährt den Roboter zum Tatort, und er reinigt ein Quadrat von 1 bis
  3 Metern um sich herum.
- **Mit dem Finger gezeichnete Zonen.** Ein Rechteck unter dem Sofa, und der Roboter fährt allein dorthin.
- **„Alles ohne Wasser saugen“.** Für die Abende, an denen niemand den Wischmopp verantworten will.
- **Stimme und Lautstärke**, auszuwählen aus den offiziellen Roborock-Stimmen.

## Unter der Haube spricht ein einziger Dienst mit dem Roboter

Das Ganze hat drei Ebenen: das Zuhause mit seinen Bildschirmen, den Raspberry Pi und Roborock. In der Mitte spricht
ein einziger Dienst mit dem Roboter. Zehn verbundene Gäste belasten ihn nicht mehr als einer.

```text
ZUHAUSE, IM WLAN
┌─────────────────────────┐  ┌────────────────┐  ┌┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┐
│ Smartphone, Computer    │  │ USB-Controller │  ┆ Kabelloser    ┆
│ Plan, Joystick,         │  │ Xbox, PS,      │  ┆ Controller,   ┆
│ Einstellungen           │  │ 8BitDo         │  ┆ bald          ┆
└────────────┬────────────┘  └────────┬───────┘  └┄┄┄┄┄┄┄┬┄┄┄┄┄┄┄┘
             │ HTTP                   │ evdev            ┆
RASPBERRY PI 4, SYSTEMD-DIENST        │                  ┆
┌────────────▼────────────┐  ┌────────▼──────────────────▼───────┐
│ Webserver (aiohttp)     │  │ Controller-Leser                  │
│ Seite und API: /robot/  │  │ liest Tasten und Sticks           │
│ lehnt fremde Domains ab │  │ jeder Fahrbefehl höchstens 0,6 s  │
│                         │  │                                   │
└────────────┬────────────┘  └─────────────────┬─────────────────┘
             ▼                                 │
┌─────────────────────────┐◄───────────────────┘
│ ROBOTER-DIENST          │──► Karte als PNG, Farbe pro Raum
│ einziger Roboterzugang  │──► Stimmenkatalog, 6 h gespeichert
│ Status alle 3 s         │◄─► SD-Karte: Sitzung, Cache, Optionen
│ prüft jeden Start       │
└─────────┬─────────────┬─┘
ROBOROCK  │ lokal       │ Cloud
┌─────────▼────────┐ ┌──▼─────────────────────┐
│ Roborock S7      │ │ Roborock-Cloud         │
│ Befehle, Status  │ │ Konto und Karte (MQTT) │
│ im Heim-WLAN     │ │ Stimmenliste (HTTPS)   │
└──────────────────┘ └────────────────────────┘
```

Jede Ebene lässt sich austauschen, ohne die anderen anzufassen. Ein neuer Controller betrifft nur den
Controller-Leser. Ein anderes Roborock-Modell betrifft vor allem den Roboter-Dienst. Das Schema lässt sich also auf
andere Roboter und andere Fernsteuerungen übertragen.

Technisch besteht die Seite aus HTML, CSS und JavaScript, ohne Framework. Der Server läuft in Python, mit aiohttp und
der freien Bibliothek [python-roborock](https://github.com/Python-roborock/python-roborock). Der Controller-Leser
nutzt evdev, die Linux-Schnittstelle für Gamecontroller und Tastaturen.

Das Ganze ist durch **351 Tests** abgedeckt, 298 in Python und 53 in einem echten Browser, mit 100 % Testabdeckung.
Die Regeln des Projekts habe ich in einer Anweisungsdatei festgelegt, die der Coding-Agent bei jeder Änderung
anwendet. Die Seite lehnt außerdem fremde Domainnamen ab.

## Die Sicherheitshinweise am Eingang

Wer Freunden nach dem Aperitif einen Roboter anvertraut, braucht ein paar Leitplanken. Die goldene Regel: Spricht
niemand mehr mit ihm, hält er an.

- Jeder Fahrbefehl gilt **höchstens 0,6 Sekunden**. Solange man den Joystick drückt, geht alle 200 Millisekunden ein
  neuer Befehl raus.
- Joystick losgelassen: Sofort geht ein Stoppbefehl raus.
- Das Smartphone verliert das WLAN oder geht aus: keine Befehle mehr, also Stillstand in weniger als einer Sekunde.
- Nach 2 Minuten ohne Bewegung beendet die Seite die Fernsteuerung.

Das schlimmste Szenario ist also ein reglos mitten im Wohnzimmer stehender Staubsauger. Gegen Ende des Abends fügt
er sich wunderbar in die Einrichtung ein.

## Die Grenzen des S7 und wie die Seite sie umgeht

Der S7 ist ein ausgezeichneter Staubsauger. Als Rennfahrer ist er deutlich weniger überzeugend. Hier steht, was er
verweigert und wie die Seite damit umgeht.

| Grenze des Roboters | Was das bedeutet | Was die Seite tut |
|---|---|---|
| Er saugt nicht beim Fahren | Die Fernsteuerung bewegt den Roboter nur, auch in der offiziellen App | „Aspirer ici“ und gezeichnete Zonen übernehmen |
| Gedrosselte Geschwindigkeit | Höchstens 0,29 m/s, kaum 1 km/h: eine sehr motivierte Schnecke | Der Modus „Schnell“ nutzt das volle Limit |
| Er langweilt sich schnell | Ohne Befehle verlässt er die Fernsteuerung nach etwa vierzig Sekunden von selbst | Die Seite schließt das Fahrpanel |
| Er braucht einen Moment, um die Fernsteuerung zu verlassen | In dieser Zeit ignoriert er Reinigungsbefehle | Die Seite wartet, bis er draußen ist, und prüft dann, ob er startet |
| Spot-Reinigung mit fester Größe | Der Knopf am Roboter reinigt etwa 1,5 m, nicht mehr | „Aspirer ici“ schickt eine Zone von 1 bis 3 Metern |
| Gesperrte Stimmen | Seit dem S6 signiert Roborock seine Sprachpakete: eigene Sätze nur, wenn man ihn zerlegt und rootet, also die volle Kontrolle übernimmt | Auswahl aus den offiziellen Stimmen und Lautstärkeregelung |
| Die Cloud bleibt nötig | Konto und Karte laufen über die Server von Roborock | Die Befehle dagegen gehen lokal über das WLAN |

## Nächster Schritt: ein echter kabelloser Controller

Im Moment fährt man per Smartphone, per Tastatur oder mit einem Controller, der per Kabel am Pi hängt. Bald werde ich
mit einem anderen Controller fahren, einem kabellosen. An dem Tag, an dem er von Hand zu Hand geht, wird Putzen
offiziell zum Gesellschaftsspiel.

Die Seite ist schon bereit. Sie erkennt von selbst die Controller, die Linux kennt, per USB wie per Bluetooth:
PlayStation, neuere Xbox-Modelle, 8BitDo. Genau dafür gibt es die Ebene „Controller-Leser“ im Schema: Man wechselt
den Controller, ohne den Rest anzufassen.

Die Belegung folgt der Position der Tasten, unabhängig von der Marke:

- **Die untere Taste** startet und beendet das Fahren.
- **Der linke Stick oder das Steuerkreuz** fahren den Roboter.
- **Ein gehaltener Trigger** schaltet in den schnellen Modus.
- **Start** löst während der Fahrt „Aspirer ici“ aus.
- **Die obere Taste** schickt den Roboter zur Station, **die linke** lässt ihn klingeln.

Bleibt nur noch, Gäste zu finden. Das wird mit Abstand der schwierigste Teil des Projekts.

## So veranstalten Sie denselben Abend bei sich

Sie müssen nichts rooten und den Roboter nicht öffnen. Die Einkaufsliste:

- **Ein Roborock, gekoppelt in der Roborock-App** (nicht Xiaomi Home). Hier mit einem S7 getestet.
- **Ein Raspberry Pi 4** mit Python 3.11 oder neuer.
- **Die freie Bibliothek [python-roborock](https://github.com/Python-roborock/python-roborock)**, inoffiziell, die
  auch Home Assistant nutzt.
- **Freunde mit Smartphone.** Ein USB-Controller als Bonus.

Ein ernstes Detail: Die Seite hat kein Passwort. Sie ist für das Heim-WLAN gedacht und darf nie im Internet erreichbar
sein. Sonst putzen nicht mehr Ihre Freunde.
