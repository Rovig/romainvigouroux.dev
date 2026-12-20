---
title: "KI-generierter Code: Anthropic will Gewissheit statt Vertrauen"
description: "Rattle, die Sprache von Anthropic, die Code bis zum Binärcode mathematisch prüft: was sie Agenten-Fabriken bringen würde und wo sie heute an Grenzen stößt."
date: 2026-12-20
lastmod: 2026-12-20
slug: rattle-anthropic-verifizierter-ki-code
tags: [KI-Architektur, Agentic Coding]
keywords: [Rattle, Anthropic, formale Verifikation, Agenten-Fabrik, Agentic Coding, KI-generierter Code, KI-Architekt]
tldr: "Rattle, am 17. Dezember 2026 von Anthropic veröffentlicht, prüft mathematisch, ob ein Programm sein Lastenheft erfüllt, bis hinunter zu den ausgeführten Bytes. Eine vielversprechende Richtung für Agenten-Fabriken, aber ein nicht gepflegter Forschungsprototyp, der heute nicht produktionstauglich ist."
problem: "Von KI-Agenten geschriebener Code wird getestet und geprüft, aber selten garantiert: Ein Test prüft nur die Fälle, an die jemand gedacht hat."
context: "Technologiebeobachtung zu Rattle, einer Sprache, die Anthropic am 17. Dezember 2026 als Research Preview veröffentlicht hat."
constraints:
  - "Nicht gepflegter, nicht auditierter Forschungsprototyp"
  - "Nur x86-64 Linux, FFI auf C beschränkt"
  - "Keine festgelegte Governance der Sprache"
stack: [Rattle, AnTT, Rust]
outcome: "Bestandsaufnahme am 20. Dezember 2026: eine beeindruckende Forschungsdemo, aber nichts, was sich so in einer Agenten-Fabrik einsetzen ließe."
faq:
  - q: "Was ist Rattle?"
    a: "Rattle ist eine Rust-ähnliche Programmiersprache, die Anthropic am 17. Dezember 2026 als Research Preview veröffentlicht hat. Jede Funktion hat ein Lastenheft, und das Werkzeug AnTT prüft mathematisch, ob das Programm es einhält, bis zum ausgeführten x86-Binärcode."
  - q: "Was würde Rattle in einer Agenten-Fabrik ändern?"
    a: "Der Mensch schriebe das Lastenheft, der Agent den Code samt dem, was zu seiner Prüfung nötig ist, und die Maschine entschiede. Man läse einige Zeilen Regeln statt Tausender generierter Zeilen. Das Risiko verlagerte sich vom Code auf die Qualität des Lastenhefts."
  - q: "Lässt sich Rattle in Produktion einsetzen?"
    a: "Nein. Anthropic stellt es als nicht gepflegten, nicht auditierten Forschungsprototyp vor, der keine externen Beiträge annimmt. Es läuft nur auf x86-64 Linux, und seine Governance ist nicht festgelegt."
  - q: "Garantiert eine mathematische Prüfung, dass ein Programm richtig ist?"
    a: "Sie garantiert, dass das Programm sein Lastenheft erfüllt, nicht, dass das Lastenheft das richtige ist. Bei Rattle sind zudem die Übersetzung des Quellcodes und das x86/Linux-Modell getestet, nicht bewiesen, und ein geprüftes Programm kann weiterhin an Speichermangel scheitern."
draft: false
---
Rattle ist noch kein Werkzeug für unsere Agenten-Fabriken. Es ist aber eine Spur, die man sehr genau verfolgen sollte. Hier ist, warum.

Ich gebe es gleich zu: Bis letzte Woche war „Rattle" für mich eine Babyrassel. Ein Ding, das Lärm macht, unter dem Sofa landet und von dem niemand so genau weiß, was es dort zu suchen hat.

Am 17. Dezember 2026 hat Anthropic eine andere Rattle herausgebracht. Auch sie macht Lärm, allerdings unter Entwicklern. Es ist eine Programmiersprache mit einem kühnen Versprechen: mathematisch zu prüfen, dass Code tut, was man von ihm verlangt, bis hinunter zu den Bytes, die der Prozessor ausführt.

Wer seine Tage damit verbringt, Code von Agenten schreiben zu lassen, wird bei so einem Versprechen hellhörig. Also habe ich die Dokumentation und die Diskussionen gelesen und versucht, eine einfache Frage zu beantworten: Ändert das etwas für eine Agenten-Fabrik?

## Rattle in zwei Minuten

Rattle ist eine Rust-ähnliche Sprache mit abhängigen Typen, die Anthropic als „Research Preview" veröffentlicht hat. Im Klartext: ein Laborprototyp, kein Produkt.

Was im Karton steckt:

- **Ein Compiler und AnTT**, das hauseigene Prüfwerkzeug. Jede Funktion hat ihr Lastenheft, geschrieben mit `requires` (was vorher gelten muss) und `ensures` (was danach gelten wird).
- **Eine mathematische Prüfung bis zum Binärcode**, dank eines formalen Modells eines x86-Prozessors und von Linux.
- **Ein vollständig verifiziertes O3-Backend**, das als konkurrenzfähig mit LLVM O3 beschrieben wird.
- **Ein Rust-Dialekt**: Gewöhnlicher Rust-Code ohne Lastenheft kann eine Prüfung der Speichersicherheit erhalten, oft ganz ohne Handarbeit.
- **Zwei Agent Skills** für ein Coding-Werkzeug, damit ein Modell Rattle-Code samt seiner mathematischen Prüfung schreiben kann.

Nehmen wir einen Geldautomaten. Sein Lastenheft sagt: Ist die Karte gültig und das Guthaben ausreichend, erhält der Kunde genau 50 €, und sein Konto wird mit genau 50 € belastet. Nicht 49, nicht 51 und niemals zweimal. Rattle prüft mathematisch, dass das Programm diese Regeln in allen Fällen einhält, nicht nur in denen, an die man beim Testen gedacht hat.

Der Compiler verwandelt jedes Lastenheft in eine Liste zu prüfender Punkte. Der Borrow Checker erledigt die einfachen Fälle, der Rest läuft über eine automatische Taktik oder eine von Hand geschriebene Begründung. Um es der Großmutter zu erklären: Es ist eine Hauptuntersuchung beim TÜV, nur dass nicht die Bremsen auf dem Parkplatz getestet werden, sondern jedes Teil des Autos geprüft wird, bis zur letzten Schraube.

Die Demos geben den Ton an: ein verifizierter Compiler, eine verifizierte zlib, in einem vorläufigen Test etwa 1,5-mal so schnell wie libdeflate, und der größte Teil von Mathlib (Lean), portiert nach AnTT. Laut README sollen Debug-Builds zudem etwa 10-mal schneller sein als bei Rust.

Das Kernargument von Anthropic passt in einen Satz: Formale Verifikation lohnt sich erst richtig, wenn Modelle den Großteil des Codes schreiben. Und je besser die Modelle werden, desto schwierigere Programme können sie prüfen.

## Was Rattle in einer Agenten-Fabrik ändern würde

Heute gleicht eine Agenten-Fabrik einer Restaurantküche. Manche Agenten schreiben, andere prüfen, Tests probieren die Soße. Am Ende der Kette gibt ein Mensch frei und hofft, dass ihm nichts entgangen ist.

Das Problem ist bekannt: Ein Test prüft nur die Fälle, an die jemand gedacht hat. Ein prüfender Agent kann sich genauso irren wie der schreibende. Kurz: viel Vertrauen, wenig Garantien.

Rattle schlägt vor, einen Richter hinzuzufügen, der nie müde wird und nicht verhandelt: die mathematische Prüfung. Die Kette sähe dann so aus:

1. **Der Mensch schreibt das Lastenheft.** Was die Funktion als Eingabe verlangt und was sie als Ausgabe garantiert.
2. **Der Agent schreibt den Code und das, was zu seiner Prüfung nötig ist**, mit den mitgelieferten Agent Skills.
3. **AnTT führt die mathematische Prüfung durch.** Sie besteht oder sie besteht nicht. Kein „sieht gut aus".
4. **Der Binärcode kommt mit seinem Zertifikat**, gültig bis zu den x86-Bytes.

Diese Verschiebung ist wichtig. Niemand muss mehr freitags um 18 Uhr 3.000 generierte Zeilen lesen. Man liest das Lastenheft, und das passt in ein paar Zeilen. Die Rolle des Entwicklers wandert in Richtung Spezifikationsarchitekt.

## Wo es sich wirklich auszahlen kann

| Bereich | Was Rattle bringen würde | Warum es für uns zählt |
| --- | --- | --- |
| Vertrauen in generierten Code | Eine mathematische Prüfung durch die Maschine ersetzt „der Agent hält es für richtig" | Agentischen Code zum Festpreis liefern, ohne das Testbudget zu sprengen |
| Menschliche Prüfung | Kurze Lastenhefte lesen statt Tausender Zeilen | Weniger Engpass bei den Experten |
| Speichersicherheit | Der Rust-Dialekt bringt Prüfungen der Speichersicherheit, oft ohne Handarbeit | Systemkomponenten, Parser, exponierte Konnektoren |
| Kritische Komponenten | Kompression, Kryptografie, Parsing, geprüft bis zum Binärcode | Regulierte Kunden: Versicherungen, Banken, Gesundheitswesen, öffentlicher Sektor |
| Auditierbarkeit | Spezifikationen und Prüfungen sind versionierte Artefakte (`specs/`, `proofs/`) | Eine mathematische Prüfung lässt sich einem Auditor zeigen, ein Qualitätseindruck nicht |
| Performance | Verifiziertes O3-Backend angeblich auf LLVM-O3-Niveau, Debug angeblich 10-mal schneller als Rust | Keine Wahl mehr zwischen korrekt und schnell |
| Souveränität | Apache-2.0-Lizenz, alles läuft lokal auf x86-64 Linux | Passt zu Fabriken beim Kunden, auf Scaleway oder on-prem |

Der letzte Punkt ist der interessanteste. Die gesamte Prüfung läuft auf den eigenen Maschinen, ohne Aufruf eines externen Dienstes. Für eine souveräne Fabrik ist das ein gutes Zeichen.

## Die Probleme und Risiken

So viel zur Postkarte. Jetzt das Kleingedruckte auf der Rückseite.

**1. Nicht für die Produktion gemacht.** Anthropic sagt es schwarz auf weiß: kein Einsatz, kein Sicherheitsaudit, keine Wartung, keine externen Beiträge. Es handelt sich um einen Forschungsprototyp.

**2. Die Prüfung kontrolliert, was man verlangt, nicht, was man meinte.** Ein schlecht geschriebenes Lastenheft ergibt ein perfekt geprüftes Programm … das perfekt falsch ist. Das Risiko wandert vom Code zur Spezifikation. Es verschwindet nicht.

**3. Die Vertrauensbasis hat Lücken.** Die Übersetzung des Quellcodes in die Zwischendarstellung ist nicht bewiesen, weil die Sprache noch keine formale Semantik hat. Das Programm `rattle` selbst ist nicht verifiziert. Und das x86/Linux-Modell ist getestet, nicht bewiesen.

**4. Ein geprüftes Programm kann trotzdem abstürzen.** Ihm können Stack oder Speicher ausgehen. Und die Option `--unproved` überspringt alle Prüfungen: Sie hat in keiner ernsthaften Pipeline etwas verloren.

**5. Der Umfang ist eng.** Nur x86-64 Linux, kein ARM oder RISC-V, ein auf C beschränktes FFI, eine unvollständige Standardbibliothek. Die Prüfungen decken keine Programme ab, die Fremdcode aufrufen.

**6. Die Werkzeuge sind schwer.** Der Compiler braucht zum Bauen 4 bis 6 Stunden auf 12 Kernen mit 32 GiB RAM. Für die ersten Beispiele sind mindestens 16 GiB RAM und AVX2 nötig. Das muss in einer Fabrik eingeplant werden.

**7. Die Wette auf einen Anbieter.** Auf Hacker News zögern mehrere Entwickler, auf eine Sprache von Anthropic zu setzen. Die Governance ist noch nicht festgelegt. Eine Sprache lebt Jahre, ein nicht gepflegter Prototyp deutlich kürzer.

**8. Die Kosten der Prüfung.** Eine vom Agenten vorbereitete Prüfung kostet Tokens und Prüfzeit. Bei einem Festpreisprojekt muss man wissen, wo sich dieser Mehraufwand rechnet.

**9. Die Kompetenzen.** Ein in AnTT geschriebenes Lastenheft zu lesen ist kein Java. Wenn im Team niemand eine Spezifikation beurteilen kann, wird die Prüfung zur nächsten Blackbox.

## Was man beobachten sollte, bevor man loslegt

Rattle morgen früh in eine Kundenfabrik zu bringen, kommt nicht infrage. Hier sind die Signale, die das Thema von „Beobachtung" zu „Pilot" machen würden.

**Auf Projektseite**

- Eine angekündigte Governance und die Öffnung für externe Beiträge
- Eine offizielle Wartung mit einem Release-Rhythmus
- Ein veröffentlichtes Sicherheitsaudit
- Eine formale Semantik der Oberflächensprache, die die Lücke zwischen Quellcode und Zwischendarstellung schließt
- ARM-Unterstützung, nützlich für aktuelle Cloud-Instanzen
- Ein FFI über C hinaus und Prüfungen, die Aufrufe von Fremdcode abdecken

**Auf Seiten des Ökosystems**

- Erfahrungen aus dem echten Einsatz, jenseits der Demos von Anthropic
- Unabhängige Vergleiche mit Verus, SPARK oder Lean
- Agenten anderer Anbieter, die Rattle-Prüfungen vorbereiten können, um nicht von einem einzigen Anbieter abzuhängen

## Bestandsaufnahme am 20. Dezember 2026

Drei Tage nach der Veröffentlichung ist Rattle eine beeindruckende Forschungsdemo, kein Werkzeug. So ist der Stand.

- **Was es gibt:** einen Compiler, das Prüfwerkzeug AnTT, ein Modell von x86 und Linux, Demos (verifizierter Compiler und zlib) und zwei Agent Skills, mit denen ein Modell Rattle schreiben kann.
- **Was fehlt:** Wartung, ein Sicherheitsaudit, eine Governance, die Öffnung für Beiträge und eine formale Semantik der Sprache selbst.
- **Angekündigt, nicht gemessen:** Die Leistungsgewinne stammen aus der Dokumentation von Anthropic. Unabhängige Tests sind noch nicht veröffentlicht.
- **Was die Community sagt:** viel Begeisterung für das Design, Zweifel an der Vertrauensbasis und Vorsicht gegenüber einer Sprache, hinter der nur ein Anbieter steht.

Für eine Agenten-Fabrik ist derzeit nichts einsatzbereit. Der Wert von Rattle liegt woanders: Es zeigt eine mögliche Richtung, in der Agenten den Code schreiben, Menschen die Lastenhefte und eine Maschine das Ganze prüft. Ob diese Richtung außerhalb des Labors trägt, bleibt abzuwarten.

Und die Rassel, die echte, ist schließlich unter dem Sofa wieder aufgetaucht. Produktionsreif war sie auch nicht.

## Quellen

- [Rattle, GitHub-Repository von Anthropic](https://github.com/anthropics/rattle)
- [README von Rattle](https://github.com/anthropics/rattle/blob/main/rattle/README.md)
- [Diskussion auf Hacker News](https://news.ycombinator.com/item?id=50953345)
- [AI-TLDR-Seite zu Rattle](https://ai-tldr.dev/releases/anthropic-rattle-language/)
- [RuntimeWire: Anthropic veröffentlicht Rattle](https://runtimewire.com/article/anthropic-makes-rust-like-rattle-public-as-an-unmaintained-research-preview)
