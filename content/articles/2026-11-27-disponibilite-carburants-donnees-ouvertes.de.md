---
title: "Kraftstoffengpässe in der Umgebung sehen – mit den offenen Daten des französischen Staates"
description: "Ein macOS-Widget, das Verfügbarkeit und Preise von Kraftstoffen auf einer IGN-Karte anzeigt – aus dem amtlichen Datenstrom, der alle 10 Minuten aktualisiert wird, ohne API-Schlüssel und ohne Abhängigkeiten."
date: 2026-11-27
lastmod: 2026-11-29
slug: kraftstoffverfuegbarkeit-open-data
tags: [Open Data, Softwarearchitektur, Agentic Coding]
keywords: [Kraftstoffpreise, Open Data, data.economie.gouv.fr, IGN, Übersicht, Node.js, hexagonale Architektur]
tldr: "Der amtliche französische Kraftstoffpreis-Datenstrom meldet auch Engpässe, Tankstelle für Tankstelle. Ein abhängigkeitsfreier Node.js-Kern macht daraus ein Anzeige-JSON, und ein Desktop-Widget zeichnet es nur noch auf eine IGN-Karte. Kein API-Schlüssel, kein Server."
problem: "Vor der Fahrt wissen, welche Tankstellen in der Nähe den gewünschten Kraftstoff noch haben – und zu welchem Preis."
context: "Privates Open-Source-Werkzeug für macOS, per Agentic Coding entwickelt."
constraints:
  - "Nur amtliche, offene Daten, ohne API-Schlüssel"
  - "Keine zu installierende npm-Abhängigkeit"
  - "Logik ohne Anzeigeumgebung testbar"
  - "Den Wohnort nie in einem öffentlichen Repository veröffentlichen"
stack: [Node.js, React (JSX), Übersicht, API prix-carburants, IGN-Géoplateforme, geo.api.gouv.fr, Claude Code]
outcome: "Ein Desktop-Widget, das nahe Tankstellen oder eine gewählte Liste anzeigt – mit Verfügbarkeitspunkten, Preisen, interaktiver Karte, Suche nach Ort, Postleitzahl oder Tankstelle und einem Finder-Starter. [ZU BESTÄTIGEN: tatsächliche Nutzung, Anzahl der Nutzer]"
faq:
  - q: "Wo findet man die Verfügbarkeit von Kraftstoffen in Frankreich in Echtzeit?"
    a: "Im Datensatz „Prix des carburants en France – flux instantané v2“ auf data.economie.gouv.fr unter der Licence Ouverte. Er nennt Preise und Engpässe Tankstelle für Tankstelle und wird alle zehn Minuten aktualisiert. Für die Abfrage ist kein Schlüssel nötig."
  - q: "Warum zeigt das Widget keine Tankstellennamen an?"
    a: "Weil der amtliche Datensatz weder Namen noch Marke der Tankstellen enthält. Das Widget zeigt Adresse, Ort und die amtliche Kennung der Tankstelle, mit der man sie auf prix-carburants.gouv.fr wiederfindet."
  - q: "Warum trennt man Logik und Anzeige in einem so kleinen Widget?"
    a: "Um alle Regeln – Verfügbarkeit, Suche, Entfernungsberechnung – testen zu können, ohne die grafische Umgebung zu starten. Der Kern ist reines Node.js und erzeugt JSON; die Anzeige zeichnet es nur. Die Tests laufen mit dem in Node eingebauten Test-Runner, ganz ohne Abhängigkeiten."
---
Der amtliche französische Kraftstoffpreis-Datenstrom veröffentlicht auch Engpässe, Tankstelle für Tankstelle, alle zehn
Minuten. Daraus habe ich pump-radar gemacht, ein macOS-Desktop-Widget, das Verfügbarkeit und Preise rund um den eigenen
Standort auf einer IGN-Karte zeigt – ohne API-Schlüssel, ohne Server und ohne npm-Abhängigkeit. Der Bedarf ist einfach;
der eigentliche Wert liegt in der strikten Trennung von Daten, Logik und Anzeige.

## „Wo gibt es noch Diesel?“

Vor der Fahrt lautet die Frage nicht nur „Wo ist es am billigsten?“, sondern „Wo gibt es den Kraftstoff, den ich
brauche, überhaupt noch?“. Die amtlichen Websites antworten Tankstelle für Tankstelle. Das Widget antwortet auf einen
Blick, direkt auf dem Schreibtisch. Die Idee: einen Bedarf sofort decken und zeigen, dass
ich unter Zeitdruck eine Lösung liefern kann.

## Offene Daten … mit ihren Lücken

**Die Daten sind auf ihre eigene Art unvollständig.** Der amtliche Datenstrom liefert Preise und Engpässe, aber weder
Namen noch Marke der Tankstellen. Und manche Preise sind mehrere Tage alt.

**Ein Desktop-Widget ist eine enge Umgebung.** Übersicht führt einen Befehl aus und zeigt dessen Ausgabe: kein Server,
wenige Testwerkzeuge, ein Neuladen bei jeder Dateiänderung.

**Das Repository ist öffentlich.** Die Standardkonfiguration enthält einen geografischen Bezugspunkt, und dieser Punkt
darf nie der Wohnort sein.

## Was nicht passte

| Option | Warum ich sie verworfen habe |
|---|---|
| Eine Mobile-App von Drittanbietern | Keine Ansicht auf dem Desktop, Daten und Logik außerhalb meiner Kontrolle |
| Eine kommerzielle Kraftstoff-API | Schlüssel, Kontingent und Kosten für öffentliche, kostenlose Daten |
| Alles in der Widget-Komponente programmieren | Logik nicht testbar, ohne die Anzeige zu starten |

## Ein testbarer Kern, eine Anzeige, die nur zeichnet

```text
config.json ─► core/main.mjs ─► Adapter: Kraftstoffpreis-API, Gemeinde-API, IGN-Kacheln, Standort
                     │
                     ├─► Domäne: Station, Verfügbarkeitsregeln
                     ├─► Anwendung: Dashboard, Suche, Ortsvorschläge
                     ▼
               „Ansicht“-JSON auf der Standardausgabe ─► index.jsx (Übersicht) zeichnet Karte und Liste
```

**Die Adapter** kapseln jede Quelle: den Datenstrom der Preise und Engpässe, die API der Verwaltungsgliederung für die
Gemeinden und die IGN-Géoplateforme für die Hintergrundkarte. Alle öffentlich, keine braucht einen Schlüssel.

**Die Domäne** enthält die fachlichen Regeln, mit einem einfachen Farbcode: grün, wenn alle beobachteten Kraftstoffe
verfügbar sind, orange bei teilweisem Engpass, rot, wenn nichts mehr da ist, grau, wenn die Tankstelle keinen davon
führt. Ein Preis, der älter als 24 Stunden ist, wird ausgegraut.

**Die Anwendungsschicht** baut die Ansicht: Tankstellen in einem bestimmten Umkreis, eine feste Liste, Suche nach Ort
mit Vorschlägen, nach Postleitzahl oder nach Kennung.

**Die Anzeige** zeichnet nur das empfangene JSON: interaktive Karte (verschieben, zoomen, Infofenster je Tankstelle mit
Routenlink), Liste und Menü. Die gesamte Logik wird mit dem in Node eingebauten Test-Runner getestet, ohne etwas zu
installieren.

Zugabe: ein kleiner Finder-Starter, `Essence.app`, legt den Widget-Link an, falls er fehlt, startet Übersicht und
protokolliert jeden Start.

## Was es gebracht hat

Ein als Open Source auf GitHub veröffentlichtes Widget, mit Installationsanleitung, ausführlichem Entwurfsdokument und
einer abhängigkeitsfreien Testsuite.

[ZU BESTÄTIGEN: tatsächliche Nutzung, Rückmeldungen von Nutzern.]
