---
title: "Aus einem Gebäudeplan ein Satellitenbild erzeugen – mit Pix2Pix"
description: "Ein bedingtes GAN (U-Net + PatchGAN), trainiert auf dem Datensatz Inria Aerial Image Labeling, verwandelt eine Gebäudemaske in ein Satellitenbild – mit vier Umgebungsstilen."
date: 2026-11-27
lastmod: 2026-11-28
slug: satellitenbilder-erzeugen-pix2pix
tags: [Computer Vision, KI-Architektur]
keywords: [Pix2Pix, bedingtes GAN, U-Net, PatchGAN, Satellitenbild, Inria Aerial Image Labeling, PSNR]
tldr: "Pix2Pix lernt die Zuordnung zwischen einer Gebäudemaske und dem echten Satellitenbild. Die meiste Arbeit steckt nicht im – bekannten – Netz, sondern in allem drumherum: Kacheln zuschneiden, früher Abbruch anhand des PSNR, fortsetzbares Training, Architektur aus dem Checkpoint erkennen."
problem: "Aus einer einfachen Binärkarte, die zeigt, wo Gebäude stehen, ein plausibles Satellitenbild erzeugen."
context: "Projekt des Moduls RCP211, in Python, trainiert auf dem öffentlichen Datensatz Inria Aerial Image Labeling."
constraints:
  - "Bilder und Masken Kachel für Kachel gepaart"
  - "Langes Training, das unterbrochen und fortgesetzt werden kann"
  - "Lauffähig auf NVIDIA-GPU, Apple-Silicon-Mac oder CPU"
  - "Erzeugung aus einem handgezeichneten Plan, nicht nur aus dem Datensatz"
stack: [Python, PyTorch, Pix2Pix, U-Net, PatchGAN, Weights & Biases]
outcome: "Eine vollständige Trainings- und Erzeugungspipeline mit vier Umgebungsstilen (urban, maritim, Natur, Standard), optionaler Vergrößerung und Unit-Tests. [ZU BESTÄTIGEN: erreichter PSNR, Anzahl der Epochen, Beispielbilder]"
faq:
  - q: "Was ist Pix2Pix?"
    a: "Pix2Pix ist ein bedingtes generatives gegnerisches Netzwerk: Ein Generator lernt, ein Eingabebild in ein Ausgabebild zu verwandeln, während ein Diskriminator lernt, echte Paare von erzeugten zu unterscheiden. Es dient der Bild-zu-Bild-Übersetzung, etwa von einem Plan zu einem Foto."
  - q: "Warum ein PatchGAN-Diskriminator?"
    a: "Statt das ganze Bild zu beurteilen, bewertet der PatchGAN-Diskriminator jeden kleinen Ausschnitt. Das treibt den Generator zu realistischen lokalen Texturen – entscheidend für Dächer, Straßen oder Vegetation aus der Vogelperspektive."
  - q: "Wann sollte man das Training eines GAN beenden?"
    a: "Die Verluste eines GAN schwanken und zeigen nicht klar, wann das Modell gut ist. Dieses Projekt misst den PSNR alle fünf Epochen auf einem Validierungsdatensatz und beendet das Training nach zwanzig Validierungen ohne Verbesserung – das beste Modell bleibt erhalten."
---
Für das Modul RCP211 habe ich ein bedingtes GAN vom Typ Pix2Pix trainiert, das eine binäre Gebäudekarte in ein
Satellitenbild verwandelt. Das Netz ist klassisch: ein U-Net-Generator gegen einen PatchGAN-Diskriminator. Die
eigentliche Arbeit steckte in allem drumherum: Vorbereitung der Kacheln, Abbruchkriterium, fortsetzbares Training und
Erzeugung aus einem handgezeichneten Plan.

## Von Schwarz-Weiß zur Vogelperspektive

Am Anfang eine ganz einfache Maske: weiß, wo ein Gebäude steht, schwarz überall sonst. Am Ende muss ein Bild stehen,
das wie eine echte Satellitenaufnahme aussieht, mit glaubwürdigen Dächern, Straßen und Vegetation.

Der Datensatz Inria Aerial Image Labeling liefert genau diese Paare: Luftbildkacheln und ihre Gebäudemasken.

## Ein GAN weiß nicht, wann Schluss ist

**Es braucht einen externen Schiedsrichter.** Die Verluste von Generator und Diskriminator schwanken gegeneinander. Ob
die Bilder wirklich besser werden, zeigt erst ein unabhängiges Maß.

**Die Kacheln sind zu groß für das Netz.** Sie müssen zerschnitten und skaliert werden, ohne dass Bild und Maske um
auch nur ein Pixel verrutschen.

**Das Training dauert lange.** Standardmäßig zweihundert Epochen, Checkpoints von mehreren Hundert Megabyte: Man muss
anhalten und weitermachen können, ohne etwas zu verlieren.

**Ein handgezeichneter Plan ist keine Kachel aus dem Datensatz.** Er hat weder die Größe noch die Proportionen der
Trainingsdaten.

## Gute Ideen, die keine waren

| Option | Warum ich sie verworfen habe |
|---|---|
| Ein unbedingtes GAN | Erzeugt beliebige Satellitenbilder, ohne den vorgegebenen Plan zu beachten |
| Abbruch anhand des Generatorverlusts | Für ein GAN unzuverlässig: Der Verlust spiegelt die wahrgenommene Qualität nicht wider |
| Eine einzige feste Bildgröße | Zu starr; das Projekt beherrscht 256 und 512 Pixel |

## Die Pipeline, von der Maske zum Bild

```text
Inria-Kachel (Bild + Maske) ─► 4 Ausschnitte ─► Skalierung (256 oder 512)
                                                    │
              U-Net-Generator ◄─────────────────────┤ Maske
                    │ erzeugtes Bild                │
                    ▼                               ▼
          PatchGAN-Diskriminator  ◄──  echtes Satellitenbild
                    │
     Adversarial-Verlust + 100 × L1-Verlust ─► PSNR-Validierung alle 5 Epochen
                                              └─► bestes Modell, Abbruch nach 20 Validierungen ohne Fortschritt
```

**Die Daten**: 20 % der Kacheln werden für die Validierung zurückgehalten, und jede Kachel liefert vier Ausschnitte.

**Das Training** kombiniert den Adversarial-Verlust mit einem mit 100 gewichteten L1-Verlust, damit das erzeugte Bild
dem Plan treu bleibt. Der in der Validierung gemessene PSNR (Spitzen-Signal-Rausch-Verhältnis) wählt das beste Modell
und löst den frühen Abbruch aus.

**Die Fortsetzung** gelingt ab jedem periodischen Checkpoint, und die Berechnung wählt selbst zwischen CUDA, der GPU
eines Apple-Silicon-Macs (MPS) und der CPU.

**Die Erzeugung** erkennt die Architektur (256 oder 512) aus dem Checkpoint, skaliert den Eingabeplan entsprechend und
bietet vier Stimmungen an: urban, maritim, Natur und Standard, mit optionaler Vergrößerung.

## Was es gebracht hat

Eine vollständige Pipeline: fortsetzbares Training, bei jedem Schritt erzeugte Beispielbilder, Verlustdiagramme,
optionales Tracking in Weights & Biases, Erzeugung aus beliebigen Plänen und Unit-Tests.

[ZU BESTÄTIGEN: erreichter Validierungs-PSNR, tatsächlich trainierte Epochen, zu veröffentlichende Beispielbilder.]
