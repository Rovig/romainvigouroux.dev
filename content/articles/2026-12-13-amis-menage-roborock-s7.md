---
title: "J'ai invité mes amis à faire le ménage chez moi"
description: "Mon Roborock S7 se pilote depuis le téléphone des invités : une page web sur un Raspberry Pi 4, sans appli ni compte, qui contourne les limites du robot."
date: 2026-12-13
slug: amis-menage-roborock-s7
tags: [Objets connectés, Architecture logicielle, Agentic coding]
keywords: [Roborock S7, télécommande Roborock, piloter un aspirateur robot, Raspberry Pi 4, python-roborock, agentic coding, domotique]
tldr: "J'ai rendu mon Roborock S7 pilotable depuis le téléphone de mes invités : une page web servie par un Raspberry Pi 4 sur le Wi-Fi de la maison, sans application ni compte. Elle contourne les limites du robot, qui n'aspire pas pendant la télécommande, et accepte déjà une manette."
problem: "Piloter un Roborock S7 comme une voiture télécommandée depuis n'importe quel téléphone de la maison, alors que le robot n'aspire pas en mode télécommande."
context: "Projet personnel, à la maison : un Roborock S7, un Raspberry Pi 4 et le Wi-Fi domestique."
constraints:
  - "Rien à installer pour les invités : ni application, ni compte"
  - "Le S7 n'aspire pas en mode télécommande et plafonne à 0,29 m/s"
  - "Le robot s'arrête de lui-même si le téléphone décroche"
  - "Page sans mot de passe, réservée au réseau local"
stack: [Roborock S7, Raspberry Pi 4, Python, aiohttp, python-roborock, evdev, JavaScript, systemd, pytest, Playwright, Claude Code]
outcome: "Un Roborock S7 pilotable depuis tout téléphone, clavier ou manette USB de la maison, couvert par 351 tests et 100 % de couverture."
faq:
  - q: "Le Roborock S7 peut-il aspirer pendant qu'on le pilote ?"
    a: "Non. En mode télécommande, le S7 se déplace sans aspirer, même dans l'application officielle. La page contourne cette limite avec « Aspirer ici », qui lance un nettoyage de 1 à 3 mètres autour du robot, et avec des zones tracées au doigt sur le plan."
  - q: "Faut-il rooter le robot ou installer une application ?"
    a: "Non. Le robot reste d'origine, appairé dans l'application Roborock. Un Raspberry Pi 4 sert une page web sur le Wi-Fi de la maison, que les invités ouvrent dans leur navigateur."
  - q: "Le pilotage passe-t-il par le cloud Roborock ?"
    a: "En partie seulement. Le compte et la carte passent par les serveurs de Roborock. Les ordres de pilotage et de nettoyage partent en local, sur le Wi-Fi de la maison."
  - q: "Que se passe-t-il si le téléphone perd le Wi-Fi pendant le pilotage ?"
    a: "Le robot s'arrête en moins d'une seconde. Chaque ordre de mouvement dure 0,6 seconde au plus et n'est renouvelé que tant qu'on pousse le joystick."
  - q: "Quelles manettes peut-on utiliser ?"
    a: "Les manettes que Linux reconnaît, branchées en USB sur le Raspberry Pi : Xbox, PlayStation ou 8BitDo. Les boutons sont lus par position, quelle que soit la marque. Une manette sans fil est la prochaine étape."
linkedin: false
linkedin_post: |
  Personne n'aime passer l'aspirateur. Mais tout le monde veut essayer une voiture télécommandée.

  J'ai donc rendu mon Roborock S7 pilotable depuis le téléphone de mes invités. Une page web servie par un Raspberry Pi 4 sur le Wi-Fi de la maison : pas d'application, pas de compte.

  Le plus intéressant, ce sont les limites du robot. Le S7 n'aspire pas en mode télécommande et plafonne à 1 km/h. La page les contourne : « Aspirer ici » lance un nettoyage de zone là où on a amené le robot.

  Côté sécurité, chaque ordre de mouvement dure 0,6 seconde au plus. Si le téléphone décroche, le robot s'arrête.

  Prochaine étape : piloter avec une manette sans fil.

  Et vous, quelle corvée aimeriez-vous transformer en jeu ?

  #AgenticCoding #RaspberryPi #Domotique
draft: false
---
Le ménage est une activité que l'humanité pratique depuis la préhistoire, sans jamais y avoir pris goût. Ma
solution : inviter mes amis à le faire chez moi. Mon Roborock S7 se pilote désormais comme une voiture
télécommandée, depuis un téléphone, une manette ou un clavier, grâce à une page web servie par un Raspberry Pi 4
et conçue en agentic coding.

Attention, je ne leur tends pas un balai. Ce serait grossier. Je leur tends une manette.

L'agentic coding, c'est concevoir un logiciel en pilotant un agent de code : je pose la spécification et les
garde-fous, l'agent écrit, les tests tranchent. Voici le dispositif.

## Le concept : Tom Sawyer, version domotique

Dans le roman de Mark Twain, Tom Sawyer doit repeindre une palissade. Il persuade ses copains que c'est un
privilège, et ils le paient pour s'en charger. J'ai simplement remplacé la palissade par un salon, et la peinture
par des miettes.

Le dispositif tient en trois éléments :

- **Un Roborock S7** : l'employé.
- **Un Raspberry Pi 4**, un mini-ordinateur de la taille d'une carte bancaire : le contremaître. Il héberge une
  page web sur le Wi-Fi de la maison.
- **Les invités** : la main-d'œuvre, équipée de son propre téléphone.

Pas d'application à installer, pas de compte à créer. Le mot de passe du Wi-Fi sert de carton d'invitation : on se
connecte, on ouvre la page, on prend le volant.

Quand un invité pilote, les autres voient s'afficher « Quelqu'un pilote depuis un autre écran ». Un bouton permet
de lui reprendre la main. J'ai donc inventé, sans le vouloir, un nouveau motif de brouille entre amis.

## L'équipement fourni aux invités

Un bon patron fournit les outils. Voici la panoplie, disponible dès la connexion au Wi-Fi :

- **Un plan de l'appartement.** Chaque pièce a sa couleur. On touche la cuisine et l'entrée, et le gros bouton
  devient « Nettoyer Cuisine et Entrée ». Même les invités qui ne trouvent jamais les toilettes s'y retrouvent.
- **Un joystick sur le téléphone.** On le glisse pour avancer, on le lâche pour s'arrêter. Les puristes ont droit
  aux touches ZQSD.
- **Une manette branchée sur le Pi**, pour ceux qui ont grandi avec une console.
- **Le bouton « Aspirer ici ».** On amène le robot sur la scène du crime, il nettoie un carré de 1 à 3 mètres
  autour de lui.
- **Les zones tracées au doigt.** Un rectangle sous le canapé, et le robot y va tout seul.
- **« Tout aspirer sans eau ».** Pour les soirées où personne ne veut assumer la serpillière.
- **La voix et le volume**, à choisir parmi les voix officielles Roborock.

## Sous le capot, un seul service parle au robot

L'ensemble tient en trois étages : la maison et ses écrans, le Raspberry Pi, et Roborock. Au centre, un seul
service parle au robot. Dix invités connectés ne le sollicitent pas davantage qu'un seul.

```text
MAISON, SUR LE WI-FI
┌─────────────────────────┐  ┌────────────────┐  ┌┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┐
│ Téléphone ou ordinateur │  │ Manette USB    │  ┆ Manette sans  ┆
│ plan, joystick,         │  │ Xbox, PS,      │  ┆ fil Bluetooth ┆
│ réglages                │  │ 8BitDo         │  ┆ bientôt       ┆
└────────────┬────────────┘  └────────┬───────┘  └┄┄┄┄┄┄┄┬┄┄┄┄┄┄┄┘
             │ HTTP                   │ evdev            ┆
RASPBERRY PI 4, SERVICE SYSTEMD       │                  ┆
┌────────────▼────────────┐  ┌────────▼──────────────────▼───────┐
│ Serveur web (aiohttp)   │  │ Contrôleur de manette             │
│ page et API : /robot/   │  │ lit boutons et joysticks          │
│ refuse les domaines     │  │ un ordre de 0,6 s au plus         │
│ extérieurs              │  │                                   │
└────────────┬────────────┘  └─────────────────┬─────────────────┘
             ▼                                 │
┌─────────────────────────┐◄───────────────────┘
│ SERVICE ROBOT           │──► Plan en PNG, 1 couleur par pièce
│ seul accès au robot     │──► Catalogue des voix, gardé 6 h
│ état toutes les 3 s     │◄─► Carte SD : session, cache, réglages
│ vérifie les démarrages  │
└─────────┬─────────────┬─┘
ROBOROCK  │ en local    │ cloud
┌─────────▼────────┐ ┌──▼─────────────────────┐
│ Roborock S7      │ │ Cloud Roborock         │
│ ordres et état   │ │ compte et carte (MQTT) │
│ sur le Wi-Fi     │ │ liste des voix (HTTPS) │
└──────────────────┘ └────────────────────────┘
```

Chaque étage se remplace sans toucher aux autres. Une nouvelle manette ne concerne que le contrôleur de manette. Un
autre modèle de Roborock concerne surtout le service robot. Le schéma se décline donc pour d'autres robots ou
d'autres télécommandes.

Côté technique, la page est faite de HTML, de CSS et de JavaScript, sans framework. Le serveur tourne en Python,
avec aiohttp et la bibliothèque libre [python-roborock](https://github.com/Python-roborock/python-roborock).
Le contrôleur de manette lit les boutons avec evdev, l'interface de Linux pour les manettes et les claviers.

Le tout est couvert par **351 tests**, 298 en Python et 53 dans un vrai navigateur, avec 100 % de couverture. J'ai
fixé les règles du projet dans un fichier de consignes que l'agent de code applique à chaque modification. La page
refuse aussi les noms de domaine extérieurs.

## Les consignes de sécurité distribuées à l'entrée

Confier un robot à des amis après l'apéritif demande quelques garde-fous. La règle d'or : si plus personne ne lui
parle, il s'arrête.

- Chaque ordre de mouvement dure **0,6 seconde au plus**. Tant qu'on pousse le joystick, un nouvel ordre part
  toutes les 200 millisecondes.
- On lâche le joystick : un ordre d'arrêt part aussitôt.
- Le téléphone perd le Wi-Fi ou s'éteint : plus d'ordre, donc arrêt en moins d'une seconde.
- Au bout de 2 minutes sans mouvement, la page coupe la télécommande.

Le pire scénario reste donc un aspirateur immobile au milieu du salon. En fin de soirée, il se fond très bien dans
le décor.

## Les limites du S7, et comment la page les contourne

Le S7 est un excellent aspirateur. C'est un pilote de course nettement moins convaincant. Voici ce qu'il refuse de
faire, et comment la page s'en accommode.

| Limite du robot | Ce que ça change | Ce que fait la page |
|---|---|---|
| Il n'aspire pas en roulant | La télécommande ne fait que déplacer le robot, même dans l'application officielle | « Aspirer ici » et les zones tracées prennent le relais |
| Vitesse plafonnée | 0,29 m/s au plus, à peine 1 km/h : un escargot motivé | Le mode « Rapide » utilise tout le plafond |
| Il s'ennuie vite | Il quitte la télécommande de lui-même après une quarantaine de secondes sans ordre | La page referme le panneau de pilotage |
| Il met un instant à quitter la télécommande | Pendant ce temps, il ignore les ordres de nettoyage | La page attend qu'il soit sorti, puis vérifie qu'il démarre |
| Nettoyage localisé de taille fixe | Le bouton du robot nettoie environ 1,5 m, pas plus | « Aspirer ici » envoie une zone de 1 à 3 mètres |
| Voix verrouillées | Depuis le S6, Roborock signe ses packs de voix : impossible de lui faire dire ses propres phrases sans le démonter pour le rooter, c'est-à-dire en prendre le contrôle complet | Choix parmi les voix officielles, et réglage du volume |
| Le cloud reste nécessaire | Le compte et la carte passent par les serveurs de Roborock | Les ordres, eux, partent en local sur le Wi-Fi |

## Prochaine étape : une vraie manette sans fil

Pour l'instant, on conduit au téléphone, au clavier, ou avec une manette reliée au Pi par un câble. Bientôt, je
piloterai avec une autre manette, sans fil. Le jour où elle passera de main en main, le ménage deviendra
officiellement un jeu de société.

La page est déjà prête. Elle reconnaît d'elle-même les manettes que Linux connaît, en USB comme en Bluetooth :
PlayStation, Xbox récentes, 8BitDo. C'est tout l'intérêt de l'étage « contrôleur de manette » du schéma : on change
de manette sans toucher au reste.

Les commandes suivent la position des boutons, quelle que soit la marque :

- **Le bouton du bas** lance et arrête le pilotage.
- **Le joystick gauche ou la croix** font rouler le robot.
- **Une gâchette maintenue** passe en mode rapide.
- **Start**, pendant le pilotage, déclenche « Aspirer ici ».
- **Le bouton du haut** renvoie le robot à sa base, **celui de gauche** le fait sonner.

Il ne restera plus qu'à trouver des invités. Ce sera, de loin, la partie la plus difficile du projet.

## Pour organiser la même soirée chez vous

Pas besoin de rooter quoi que ce soit, ni d'ouvrir le robot. La liste des courses :

- **Un Roborock appairé dans l'application Roborock** (pas Xiaomi Home). Testé ici avec un S7.
- **Un Raspberry Pi 4**, avec Python 3.11 ou plus récent.
- **La bibliothèque libre [python-roborock](https://github.com/Python-roborock/python-roborock)**, non
  officielle, celle qu'utilise Home Assistant.
- **Des amis équipés d'un smartphone.** Une manette USB, en bonus.

Un détail sérieux : la page n'a pas de mot de passe. Elle est faite pour le Wi-Fi de la maison et ne doit jamais
être ouverte sur Internet. Sinon, ce ne sont plus vos amis qui font le ménage.
