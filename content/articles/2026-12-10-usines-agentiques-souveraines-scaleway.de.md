---
title: "KI-Agenten in Produktion, ohne dass die Daten den Kunden verlassen"
description: "Eine eigene Agenten-Fabrik pro Kunde auf Scaleway, Wissensbasis on-prem oder isoliert: in 3 Wochen bis 3 Monaten produktiv."
date: 2026-12-10
slug: souveraene-agenten-fabriken-scaleway
tags: [KI-Architektur, Multi-Agenten-Systeme, Souveräne Cloud]
keywords: [KI-Architekt, Agenten-Fabrik, Multi-Agenten-Systeme, souveräne Cloud, Scaleway, RAG, Datensouveränität]
tldr: "Damit KI-Agenten die Sicherheitsprüfung bestehen, baue ich für jeden Kunden eine eigene Agenten-Fabrik auf Scaleway, mit einer Wissensbasis, die beim Kunden bleibt: on-prem oder in einer isolierten Umgebung. Ein bewährtes Terraform-Fundament bringt sie je nach Bedarf in 3 Wochen bis 3 Monaten in Produktion."
problem: "KI-Agenten bei Kunden in Produktion bringen, die nicht wollen, dass ihre Dokumente und Prompts zu einem Anbieter außerhalb Europas gehen."
context: "Partner und Kunden aus allen Branchen, je nach Einsatz 10 bis 120 Partner oder Anwendungsfälle."
constraints:
  - "Die Wissensbasis des Kunden verlässt nie seinen Bereich"
  - "Keine gemeinsam genutzten Daten zwischen Kunden"
  - "Hosting in Frankreich oder Europa, außerhalb des US CLOUD Act"
  - "Produktionsfest: Ausfall einer Zone, eines Modells oder eines Werkzeugs"
stack: [Scaleway Kubernetes Kapsule, Scaleway Generative APIs, PostgreSQL, Object Storage, VPC, IAM, Secret Manager, Key Manager, Cockpit, Terraform]
outcome: "Agenten-Fabriken je nach Bedarf in 3 Wochen bis 3 Monaten in Produktion, für 10 bis 120 Partner oder Anwendungsfälle, in allen Branchen."
faq:
  - q: "Was ist eine Agenten-Fabrik?"
    a: "Ein Fundament, um KI-Agenten in großem Maßstab zu entwickeln und zu betreiben: Orchestrierung mehrerer Agenten, Modelle auf kontrollierter Infrastruktur, eine Wissensbasis, die dem Kunden gehört, und Betriebswerkzeuge. Ein neuer Anwendungsfall wird zu einem neuen Agenten auf einem bereits gesicherten Fundament, nicht zu einem neuen Projekt."
  - q: "Wie bleiben die Daten eines Kunden für andere Kunden unerreichbar?"
    a: "Jeder Kunde erhält seine eigene Fabrik, in einem eigenen Scaleway-Projekt und privaten Netz, oder mit einer Wissensbasis, die in seinem Rechenzentrum bleibt. Keine Wissensbasis wird zwischen Kunden geteilt, und jeder Agent erreicht nur die Daten, die er braucht."
  - q: "Warum Scaleway statt eines US-Hyperscalers?"
    a: "Scaleway ist ein französischer Anbieter der iliad-Gruppe mit Rechenzentren in Europa und außerhalb des CLOUD Act. Er ist nach ISO 27001 und HDS zertifiziert, die SecNumCloud-Qualifizierung durch die französische Cybersicherheitsbehörde ANSSI läuft. Seine Generative APIs stellen Open-Weight-Modelle bereit, ohne Prompts zu speichern."
  - q: "Wie lange dauert der Aufbau einer souveränen Agenten-Fabrik?"
    a: "Je nach Bedarf 3 Wochen bis 3 Monate. Das Fundament ist in Terraform beschrieben und wird von Kunde zu Kunde wiederverwendet: Es wird an Netz, Verzeichnisdienst und Datenquellen des Kunden angepasst, danach geht es um die fachlichen Agenten."
draft: false
---
Um KI-Agenten bei Kunden in Produktion zu bringen, deren Daten ihren Bereich nicht verlassen dürfen, baue ich für jeden
eine eigene **Agenten-Fabrik** auf Scaleway, einer französischen Cloud. Die Wissensbasis bleibt beim Kunden, on-prem
oder in einem isolierten privaten Netz. Dank eines bewährten Terraform-Fundaments ist jede Fabrik in 3 Wochen bis
3 Monaten produktiv.

## Die Demo begeistert, bis der CISO sie sieht

Die Geschichte wiederholt sich. Ein Fachbereich entdeckt Aufgaben, bei denen Agenten enorm Zeit sparen würden:
Anfragen vorsortieren, Dokumente analysieren, Ausschreibungen beantworten, interner Support. Der Proof of Concept auf
einer US-API überzeugt alle.

Dann landet das Projekt beim CISO, beim Datenschutzbeauftragten oder in der Rechtsabteilung. Gehen interne Dokumente
an einen Anbieter, der dem CLOUD Act unterliegt? Werden Prompts gespeichert? Wer kann die Wissensbasis lesen? Hier
endet das Projekt, und die Agenten bleiben eine Demo.

## Die Kundendaten dürfen ihren Bereich nie verlassen

Das eigentliche Problem ist nicht das Modell. Es ist die **Wissensbasis**: alle Dokumente des Kunden, so indexiert,
dass ein Agent vor der Antwort die richtige Stelle findet. Das ist das Prinzip von RAG, Retrieval-Augmented
Generation: Das Modell antwortet nur auf Grundlage der Auszüge, die es erhält.

Diese Wissensbasis enthält das Sensibelste des Kunden: Verträge, Abläufe, Kundenhistorie. Sie muss beim Kunden
bleiben, darf nie neben der eines anderen Kunden liegen und nur für die Agenten lesbar sein, die sie brauchen.

Dazu kommt eine Betriebsanforderung: Eine Fabrik, die täglich genutzt wird, wird geschäftskritisch. Sie muss den
Ausfall einer Zone, eines Modells oder eines Werkzeugs überstehen.

## Was an der Sicherheitsprüfung scheiterte

| Option | Warum ich sie verworfen habe |
|---|---|
| Agenten an eine US-LLM-API anbinden | Dokumente und Prompts verlassen Europa, Anbieter unterliegt dem CLOUD Act |
| Eine gemeinsam genutzte Agenten-SaaS-Plattform | Daten mehrerer Kunden auf derselben Plattform, schwache Reversibilität |
| Alles on-prem betreiben, inklusive GPUs | Kauf und Betrieb von GPUs für die meisten Kunden unerreichbar, lange Vorlaufzeiten |

## Eine Fabrik pro Kunde, eine Wissensbasis, die zu Hause bleibt

```text
Fachteams des Kunden
        │
Public Gateway + Load Balancer        ← einziger öffentlicher Zugang
        │
┌─ Eigenes Scaleway-Projekt des Kunden · privates VPC ──────────────┐
│  Kubernetes Kapsule: Multi-Agenten-Orchestrierung, Rechte je Agent │
│        │                    │                        │             │
│  Generative APIs     Wissensbasis             IAM, Secret Manager, │
│  Open-Weight-Modelle PostgreSQL mit Vektoren  Key Manager, Cockpit │
│                      + verschlüsselter Object Storage              │
└────────────────────────────────────────────────────────────────────┘
        │  oder, On-prem-Variante: verschlüsselte private Verbindung
Rechenzentrum des Kunden: Wissensbasis, nichts wird nach außen repliziert
```

**Scaleway**, weil es ein französischer Anbieter der iliad-Gruppe ist, mit Rechenzentren in Europa und außerhalb des
CLOUD Act. Er ist nach ISO 27001 und HDS zertifiziert, und die
[SecNumCloud-Qualifizierung](https://www.scaleway.com/en/security-and-compliance/secnumcloud/) durch die ANSSI läuft.
Ich habe mehrere Scaleway-Zertifizierungen: Ich kenne die Dienste einzeln und übertrage auf diese Cloud, was ich auf
Google Cloud umsetze.

**Die Modelle** laufen über die [Generative APIs](https://www.scaleway.com/en/docs/generative-apis/): serverless für
einen schnellen Start, als dedizierte Bereitstellung, wenn reservierte GPUs, garantierter Durchsatz oder ein
isoliertes Netz nötig sind. Die Modelle sind Open-Weight, und Scaleway speichert keine Prompts.

**Die Wissensbasis** liegt an einem von zwei Orten. Entweder bleibt sie im Rechenzentrum des Kunden, und die Agenten
erreichen sie über eine verschlüsselte private Verbindung. Oder sie liegt in einem eigenen Scaleway-Projekt des
Kunden: eine PostgreSQL-Datenbank mit Vektoren und Object-Storage-Buckets, ohne öffentlichen Zugang, im Ruhezustand
verschlüsselt.

**Die Abschottung** folgt drei Regeln: Nur das Gateway ist öffentlich, jeder Agent erreicht nur seine eigenen
Werkzeuge und Daten, und jede Agentenaktion wird protokolliert: wer was wann mit welchen Daten getan hat.

**Die Ausfallsicherheit** ist von Anfang an eingeplant: Knoten über die Zonen der Region Paris verteilt, verwaltetes
PostgreSQL in Hochverfügbarkeit mit Backups, Umschalten von der dedizierten Bereitstellung auf serverless, wenn ein
Endpunkt nicht mehr antwortet. Ein Agent, der ein Werkzeug verliert, meldet das, statt still zu scheitern.

**Die Geschwindigkeit** kommt aus dem Code: Die ganze Fabrik ist in Terraform beschrieben, als Module, die von Kunde zu
Kunde wiederverwendet werden. Ich fange nie bei null an. Ich passe ein bereits gehärtetes Fundament an Netz,
Verzeichnisdienst und Quellen des Kunden an, dann geht es um die fachlichen Agenten.

## Was dabei herauskam

Diese Fabriken sind je nach Bedarf in **3 Wochen bis 3 Monaten** produktiv. Sie bedienen **10 bis 120 Partner oder
Anwendungsfälle** und skalieren nach Bedarf. Die Kunden kommen aus **allen Branchen**: Das Fundament bleibt gleich,
nur die Agenten ändern sich.

Die Sicherheitsprüfung ist nicht mehr der Moment, in dem das Projekt endet. Sondern der, in dem die Architektur
vorgestellt wird.
