---
title: "Agentic Coding in Monkey C: ein Hokusai-Zifferblatt und ein Morse-Sender für Garmin"
description: "Zwei Connect-IQ-Apps, per Agentic Coding in einer Nischensprache entwickelt – unter strengen Vorgaben für Energie, Display und Hardware-APIs."
date: 2026-11-27
lastmod: 2026-11-29
slug: garmin-apps-monkey-c-agentic-coding
tags: [Agentic Coding, Vernetzte Geräte]
keywords: [Garmin, Connect IQ, Monkey C, Zifferblatt, Morsecode, Agentic Coding, Energiebudget]
tldr: "Ein Coding-Agent ist selbst in einer Nischensprache wie Monkey C nützlich, wenn Messungen und Tests ihn führen: ein im Simulator gemessenes Energiebudget, Unit-Tests, ein Hardware-Prototyp vor jedem Entwurf. Ergebnis: ein Zifferblatt mit Gezeiten und Tagesaufgaben und ein Morse-Sender über die Taschenlampe der Uhr."
problem: "Apps für eine Garmin-Uhr bauen – in einer kaum dokumentierten Sprache, auf Hardware, bei der jede Millisekunde Rechenzeit und jedes Pixel zählt."
context: "Zwei private Connect-IQ-Projekte für die fēnix 7, im November 2026 per Agentic Coding entwickelt."
constraints:
  - "Strenges Energiebudget des Zifferblatts im Energiesparmodus"
  - "Displays von 240 bis 280 Pixeln, Schriften ohne Kantenglättung"
  - "Taschenlampen-API fehlt bei manchen Modellen, die eine Lampe haben"
  - "Keine sensiblen Daten oder Schlüssel im Repository"
stack: [Monkey C, Connect IQ SDK, Python, Open-Meteo Marine, SwiftUI, Claude Code]
outcome: "Ein Zifferblatt mit drei Stilen, das im Energiesparmodus etwa 7,7 ms Rechenzeit pro Sekunde braucht – bei einer Grenze von rund 30 ms –, mit 10 automatischen Tests; und ein Morse-Sender mit einem Katalog von 75 CRR-Meldungen, Editor auf der Uhr und iPhone-Begleit-App. LED auf der Uhr getestet; iPhone-Begleit-App noch zu bauen, Veröffentlichung im Connect IQ Store folgt."
faq:
  - q: "Kann man eine Garmin-Uhr mit einem Coding-Agenten programmieren?"
    a: "Ja, wenn man ihn eng führt. Bei diesen beiden Apps in Monkey C, der Sprache von Connect IQ, arbeitete der Agent mit Mitteln, jeden Schritt zu prüfen: Builds für mehrere Uhrenmodelle, Unit-Tests, Messungen im Simulator und Entwurfsdokumente, die vor dem Code entstanden."
  - q: "Wie zeigt man Gezeiten auf einem Garmin-Zifferblatt an?"
    a: "Ein Zifferblatt kann nicht jede Minute das Internet abfragen. Eine Hintergrundaufgabe ruft alle drei Stunden die kostenlose API Open-Meteo Marine ab und speichert Hoch- und Niedrigwasser; das Zifferblatt berechnet daraus den aktuellen Stand zwischen zwei Extremen. Diese Gezeiten sind Richtwerte und nicht für die Navigation gedacht."
  - q: "Kann eine Garmin-Uhr mit ihrer Taschenlampe morsen?"
    a: "Bei Modellen, deren Lampe für Apps zugänglich ist, ja – über die Taschenlampen-API von Connect IQ. Nicht jede Uhr mit LED bietet sie an. Die App prüft deshalb, ob die Lampe wirklich leuchtet, und weicht sonst auf einen weißen Bildschirm mit Hintergrundbeleuchtung aus. Sie ergänzt die vorgeschriebenen Notfallmittel, ersetzt sie aber nicht."
---
Ein Coding-Agent hält auch in einer Sprache durch, die fast niemand schreibt – wenn man ihm Leitplanken setzt. Ich habe
zwei Connect-IQ-Apps in Monkey C für eine Garmin fēnix 7 entworfen und den Agenten dabei mit Messungen und Tests
geführt: ein Zifferblatt mit Gezeiten, Wetter und Tagesaufgaben innerhalb eines gemessenen Energiebudgets und einen
Morse-Sender, der die Taschenlampe der Uhr blinken lässt.

## Eine Uhr, zwei fixe Ideen

Die erste Idee: ein Zifferblatt, das alles auf einen Blick zeigt. Wetter, Luftdruck, Sonne, Mond, Gezeiten und die
heutige To-do-Liste – auf einem Bildschirm so groß wie eine Münze.

Die zweite: mit der Taschenlampe der Uhr morsen. Ein SOS oder eine der Verfahrensmeldungen des französischen
Seefunkzeugnisses, auf einer fēnix 7X Pro, die zufällig eine LED hat.

Das Spielfeld heißt Monkey C, Garmins hauseigene Sprache. Verstreute Dokumentation, wenige Beispiele, unnachgiebige
Hardware. Genau die Art Umgebung, in der ein sich selbst überlassener Coding-Agent zu improvisieren beginnt.

## Die Uhr schaut Ihnen auf die Finger

**Jede Millisekunde zählt.** Im Energiesparmodus misst die Uhr, wie lange das Zifferblatt rechnet. Über etwa 30 ms pro
Sekunde im Mittel schaltet sie die Sekundenanzeige ab, ohne Diskussion. Jeder gezeichnete Strich hat seinen Preis.

**Das Display glättet nichts.** Die fēnix 7 zeigt eigene Schriften ohne Kantenglättung: Aus schönen Kurven werden
Treppen. Und alles muss auf drei Bildschirmgrößen passen, von 240 bis 280 Pixeln.

**Internet gibt es nur ab und zu.** Ein Zifferblatt kann nicht jede Minute das Netz abfragen. Gezeiten und Aufgaben
kommen über eine Hintergrundaufgabe, in festen Abständen.

**Die Lampe gehorcht nicht immer.** Die API, die die LED einschaltet, gibt es nicht auf jeder Uhr, die eine hat. Bei
manchen Modellen antwortet sie höflich mit „nicht unterstützt“. Den ganzen Morse-Sender vor einer Prüfung zu entwerfen,
wäre ein Bau auf Sand gewesen.

## Die Abkürzungen, die ich nicht genommen habe

| Verlockende Abkürzung | Warum ich darauf verzichtet habe |
|---|---|
| Den Agenten ohne Messungen coden lassen | Man sprengt das Energiebudget, ohne es zu merken, oder bricht ein Displaymodell |
| Bei den Schriften der Uhr bleiben | Adieu Bauhaus- und Hokusai-Stil |
| Eine normale Tastatur zum Morsen | Mühsam auf einer Uhr mit Tasten: ersetzt durch ein Wortkarussell |

## Das Zifferblatt „36 Ansichten der Stunde“: Das Meer steigt mit der echten Flut

```text
ServiceFond (Hintergrund, alle 30 min) ─► Tagesaufgaben (Gist); Gezeiten Open-Meteo (alle 3 h)
                     │
Donnees ─► Sensoren, Garmin-Wetter, Sonne, berechneter Mond, Gezeiten, Aufgaben
                     │
FaceView ─► gewählter Stil: Taktisch │ Bauhaus │ Hokusai (Meer auf Höhe der realen Gezeit)
```

Drei Stile teilen sich dieselben Daten. Am schönsten ist Hokusai: Das gezeichnete Meer steigt und fällt mit der echten
Gezeit, berechnet zwischen dem letzten und dem nächsten Hoch- oder Niedrigwasser. Die Sonne zieht ihre Bahn, und ein
Hai schwimmt im Lauf der Minuten auf ein Boot zu. Die Tagesaufgaben kommen aus einem Gist, den ein iPhone-Kurzbefehl
füllt.

Gegen die Pixeltreppen erzeugen zwei Python-Skripte die Schriften und vorgeglättete Ziffern für jede Farbpalette.
Gemessen im Simulator: etwa 7,7 ms Rechenzeit pro Sekunde im Energiesparmodus, rund viermal weniger als die Grenze.
Zehn automatische Tests sichern das Einlesen der Aufgaben und die Gezeitenberechnung ab.

## Der Morse-Sender: zuerst prüfen, ob die Lampe angeht

```text
MorseCodec (Text → Ein/Aus-Segmente, getestet) ─► Emitter (Zustandsautomat, absolute Zeitpunkte)
                                                      │
                          SwitchingOutput ─► LED-Lampe │ Ersatz: weißer Bildschirm + Hintergrundbeleuchtung
```

Das allererste Ergebnis war nicht die App, sondern ein Prototyp aus wenigen Zeilen, nur um Latenz und Gleichmäßigkeit
der Lampe zu messen. Als diese Frage geklärt war, konnte der Rest folgen.

Der Codec folgt der PARIS-Timing-Norm: standardmäßig 6 Wörter pro Minute, also 200 ms pro Einheit. Damit der Rhythmus
nicht driftet, zielt jedes Signal auf einen absoluten Zeitpunkt statt auf eine relative Verzögerung. Und leuchtet die
Lampe nicht wirklich, schaltet die Ausgabe von selbst auf weißen Bildschirm mit Hintergrundbeleuchtung um.

Darin stecken: ein Katalog von 75 Meldungen des CRR, des französischen beschränkt gültigen Seefunkzeugnisses (Notfall,
Einbuchstabensignale, Verfahren), ein Editor mit „Bausteinen“ auf der Uhr, mit dem Telefon synchronisierte
Einstellungen und eine iPhone-Begleit-App in SwiftUI. Sie kommt zu UKW-Funk, Notfunkbake und vorgeschriebenen Lichtern
hinzu, nie an ihre Stelle.

## Am Handgelenk

Ein Zifferblatt mit drei Stilen, das auf fēnix 7, 7S und 7X mit gemessener Energiereserve läuft, und ein vollständiger
Morse-Sender auf der Uhr. Beide Repositories dokumentieren Entwurf und Wartung.

Die LED wurde auf der echten Uhr getestet und funktioniert sehr gut. Nächster Schritt: die iPhone-Begleit-App bauen;
die Veröffentlichung im Connect IQ Store steht noch aus.
