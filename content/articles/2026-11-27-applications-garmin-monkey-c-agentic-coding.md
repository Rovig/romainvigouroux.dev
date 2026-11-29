---
title: "Agentic coding en Monkey C : un cadran Hokusai et un émetteur Morse pour montre Garmin"
description: "Deux applications Connect IQ conçues en agentic coding dans un langage de niche, sous de fortes contraintes d'énergie, d'écran et d'API matérielle."
date: 2026-11-27
lastmod: 2026-11-29
slug: applications-garmin-monkey-c-agentic-coding
tags: [Agentic coding, Objets connectés]
keywords: [Garmin, Connect IQ, Monkey C, cadran de montre, Morse, CRR, agentic coding, budget énergétique]
tldr: "Un agent de code est utile même dans un langage de niche comme Monkey C, à condition de l'encadrer par des mesures et des tests : budget d'énergie mesuré dans le simulateur, tests unitaires, prototype matériel avant toute conception. Résultat : un cadran qui affiche marées et tâches du jour, et un émetteur Morse par la lampe de la montre."
problem: "Construire des applications pour montre Garmin, dans un langage peu documenté, sur un matériel où chaque milliseconde de calcul et chaque pixel comptent."
context: "Deux projets personnels Connect IQ pour fēnix 7, développés en novembre 2026 en agentic coding."
constraints:
  - "Budget d'énergie strict du cadran en mode économie"
  - "Écrans de 240 à 280 pixels, polices affichées sans lissage"
  - "API de la lampe absente sur certains modèles qui en ont pourtant une"
  - "Aucune donnée ni clé sensible dans le dépôt"
stack: [Monkey C, Connect IQ SDK, Python, Open-Meteo Marine, SwiftUI, Claude Code]
outcome: "Un cadran à trois styles qui tient environ 7,7 ms par seconde de calcul en mode économie, pour une limite de l'ordre de 30 ms, avec 10 tests automatiques ; et un émetteur Morse avec catalogue de 75 messages du CRR, éditeur sur la montre et application compagnon iPhone. LED testée sur la montre ; compagnon iPhone à compiler, publication sur le Connect IQ Store à venir."
faq:
  - q: "Peut-on utiliser un agent de code pour programmer une montre Garmin ?"
    a: "Oui, à condition de l'encadrer. Pour ces deux applications en Monkey C, le langage de Connect IQ, l'agent travaillait avec de quoi vérifier chaque étape : compilation pour plusieurs modèles de montre, tests unitaires, mesures dans le simulateur et documents de conception rédigés avant le code."
  - q: "Comment afficher les marées sur un cadran Garmin ?"
    a: "Le cadran ne peut pas appeler internet à chaque minute. Une tâche en arrière-plan interroge l'API gratuite Open-Meteo Marine toutes les trois heures, enregistre les pleines et basses mers, et le cadran calcule le niveau actuel entre deux extrêmes. Ces marées sont indicatives et ne servent pas à la navigation."
  - q: "Une montre Garmin peut-elle émettre du Morse avec sa lampe ?"
    a: "Sur les modèles dont la lampe est accessible aux applications, oui, via l'API Connect IQ de la lampe. Ce n'est pas le cas de toutes les montres équipées d'une LED : l'application vérifie donc que la lampe s'allume vraiment et, sinon, bascule sur l'écran blanc et le rétroéclairage. Elle complète les moyens de détresse réglementaires, elle ne les remplace pas."
linkedin: false
linkedin_post: |
  Un agent de code dans un langage que presque personne n'écrit : Monkey C, celui des montres Garmin.

  Deux applications en sont sorties cette semaine. Un cadran « 36 Vues de l'Heure », dont un style inspiré d'Hokusai fait monter la mer avec la marée réelle. Et un émetteur Morse qui fait clignoter la lampe de la montre, avec les messages du certificat de radiotéléphoniste maritime.

  Ce qui a rendu l'agent fiable, ce n'est pas le langage. Ce sont les garde-fous que je lui ai posés : compiler pour trois modèles avant chaque commit, des tests unitaires, et une mesure du budget d'énergie : 7,7 ms de calcul par seconde pour une limite d'environ 30.

  Pour le Morse, le premier livrable n'était pas l'application, mais un prototype de dix lignes pour vérifier que la lampe répond.

  Quel est le langage le plus inattendu dans lequel vous avez fait travailler un agent ?

  #AgenticCoding #IA #Garmin
---
Un agent de code tient la route même dans un langage que presque personne n'écrit, à condition de lui poser des
garde-fous. J'ai conçu deux applications Connect IQ en Monkey C pour une montre Garmin fēnix 7, en encadrant l'agent
par des mesures et des tests : un cadran qui affiche marées, météo et tâches du jour sous un budget d'énergie mesuré,
et un émetteur Morse qui fait clignoter la lampe de la montre.

## Une montre, deux idées fixes

La première idée : un cadran qui dit tout d'un coup d'œil. Météo, pression, soleil, lune, marées et la liste des
choses à faire aujourd'hui, sur un écran de la taille d'une pièce de deux euros.

La seconde : envoyer du Morse avec la lampe de la montre. Un SOS, ou l'un des messages de procédure du certificat de
radiotéléphoniste maritime, sur une fēnix 7X Pro qui a justement une LED.

Le terrain de jeu s'appelle Monkey C, le langage maison de Garmin. Documentation éparpillée, exemples rares,
matériel qui ne pardonne rien. Le genre d'endroit où un agent de code, laissé seul, improvise.

## La montre vous surveille

**Chaque milliseconde est comptée.** En mode économie, la montre mesure le temps que le cadran passe à calculer.
Au-delà d'environ 30 ms par seconde en moyenne, elle coupe l'affichage des secondes, sans discussion. Chaque trait
dessiné se paie.

**L'écran ne lisse rien.** Le fēnix 7 affiche les polices ajoutées sans anticrénelage : les jolies courbes
deviennent des escaliers. Et il faut que ça tienne sur trois tailles d'écran, de 240 à 280 pixels.

**Internet, c'est de temps en temps.** Un cadran ne peut pas interroger le web à chaque minute. Marées et tâches
arrivent par une tâche d'arrière-plan, à intervalle fixe.

**La lampe n'obéit pas toujours.** L'API qui allume la LED n'existe pas sur toutes les montres qui en ont une. Sur
certains modèles, elle répond poliment « non supporté ». Concevoir tout l'émetteur Morse avant de le vérifier aurait
été bâtir sur du sable.

## Les raccourcis laissés de côté

| Raccourci tentant | Pourquoi je ne l'ai pas pris |
|---|---|
| Laisser l'agent coder sans mesurer | On crève le budget d'énergie sans le voir, ou on casse un modèle d'écran |
| Se contenter des polices de la montre | Adieu les styles Bauhaus et Hokusai |
| Un clavier classique pour taper le Morse | Pénible sur une montre à boutons : remplacé par un carrousel de mots |

## Le cadran « 36 Vues de l'Heure » : la mer monte avec la vraie marée

```text
ServiceFond (arrière-plan, toutes les 30 min) ─► tâches du jour (Gist) ; marées Open-Meteo (toutes les 3 h)
                     │
Donnees ─► capteurs, météo Garmin, soleil, lune calculée, marées, tâches
                     │
FaceView ─► style choisi : Tactique │ Bauhaus │ Hokusai (mer au niveau de la marée réelle)
```

Trois styles partagent les mêmes données. Le plus réjouissant, c'est Hokusai : la mer dessinée monte et descend
avec la marée réelle, calculée entre la dernière et la prochaine pleine ou basse mer. Le soleil suit sa course, et un
requin avance vers un bateau au fil des minutes. Les tâches du jour viennent d'un Gist alimenté par un raccourci
iPhone.

Pour les escaliers de pixels, deux scripts Python génèrent les polices et des chiffres pré-lissés pour chaque
palette. Résultat mesuré dans le simulateur : environ 7,7 ms de calcul par seconde en mode économie, à peu près quatre
fois moins que la limite. Dix tests automatiques gardent la lecture des tâches et le calcul des marées.

## L'émetteur Morse : d'abord vérifier que la lampe s'allume

```text
MorseCodec (texte → segments allumé/éteint, testé) ─► Emitter (machine à états, échéances absolues)
                                                          │
                                  SwitchingOutput ─► lampe LED │ secours : écran blanc + rétroéclairage
```

Le tout premier livrable n'était pas l'application. C'était un prototype de quelques lignes, juste pour mesurer la
latence et la régularité de la lampe. Une fois la question tranchée, le reste a pu suivre.

Le codec respecte la norme de timing PARIS : 6 mots par minute par défaut, soit 200 ms par unité. Pour que le rythme
ne dérive pas, chaque signal vise une échéance absolue plutôt qu'un délai relatif. Et si la lampe ne s'allume pas
vraiment, la sortie bascule toute seule sur l'écran blanc et le rétroéclairage.

À l'intérieur : un catalogue de 75 messages du CRR, le Certificat restreint de radiotéléphoniste maritime
(détresse, signaux à une lettre, procédure), un éditeur par « jetons » sur la montre, des réglages synchronisés avec
le téléphone et une application compagnon iPhone en SwiftUI. Elle vient en plus de la VHF, de la balise de détresse
et des feux réglementaires, jamais à leur place.

## Ce que ça donne au poignet

Un cadran à trois styles qui tourne sur fēnix 7, 7S et 7X avec une marge d'énergie mesurée, et un émetteur Morse
complet côté montre. Les deux dépôts documentent leur conception et leur maintenance.

La LED a été essayée sur la vraie montre : elle fonctionne très bien. Prochaine étape, compiler le compagnon iPhone ;
la publication sur le Connect IQ Store n'est pas encore faite.
