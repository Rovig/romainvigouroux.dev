---
title: "Code généré par IA : Anthropic veut passer de la confiance à la certitude"
description: "Rattle, le langage d'Anthropic qui vérifie mathématiquement le code jusqu'au binaire : ce qu'il apporterait aux usines agentiques, et ses limites à date."
date: 2026-12-20
lastmod: 2026-12-20
slug: rattle-anthropic-code-ia-verifie
tags: [Architecture IA, Agentic coding]
keywords: [Rattle, Anthropic, vérification formelle, usine agentique, agentic coding, code généré par IA, architecte IA]
tldr: "Rattle, publié par Anthropic le 17 décembre 2026, vérifie mathématiquement qu'un programme respecte son cahier des charges, jusqu'aux octets exécutés. Une direction prometteuse pour les usines agentiques, mais un prototype de recherche non maintenu, inutilisable en production à date."
problem: "Le code écrit par des agents IA est testé et relu, mais rarement garanti : un test ne vérifie que les cas auxquels on a pensé."
context: "Veille technologique sur Rattle, langage publié par Anthropic en research preview le 17 décembre 2026."
constraints:
  - "Prototype de recherche non maintenu et non audité"
  - "x86-64 Linux uniquement, FFI limitée au C"
  - "Gouvernance du langage non définie"
stack: [Rattle, AnTT, Rust]
outcome: "État des lieux au 20 décembre 2026 : une démonstration de recherche impressionnante, rien d'utilisable en l'état dans une usine agentique."
faq:
  - q: "Qu'est-ce que Rattle ?"
    a: "Rattle est un langage de programmation proche de Rust, publié par Anthropic en research preview le 17 décembre 2026. Chaque fonction a un cahier des charges, et l'outil AnTT vérifie mathématiquement que le programme le respecte, jusqu'au binaire x86 exécuté."
  - q: "Que changerait Rattle dans une usine agentique ?"
    a: "L'humain écrirait le cahier des charges, l'agent écrirait le code et de quoi le vérifier, et la machine trancherait. On relirait quelques lignes de règles plutôt que des milliers de lignes générées. Le risque se déplacerait du code vers la qualité du cahier des charges."
  - q: "Peut-on utiliser Rattle en production ?"
    a: "Non. Anthropic le présente comme un prototype de recherche non maintenu, non audité, qui n'accepte pas de contributions externes. Il ne tourne que sur x86-64 Linux et sa gouvernance n'est pas définie."
  - q: "Une vérification mathématique garantit-elle qu'un programme est juste ?"
    a: "Elle garantit que le programme respecte son cahier des charges, pas que le cahier des charges est le bon. Dans Rattle, la traduction du code source et le modèle x86/Linux restent par ailleurs testés, pas prouvés, et un programme vérifié peut encore manquer de mémoire."
linkedin: false
draft: false
---
Rattle n'est pas encore un outil pour nos usines agentiques. C'est par contre une piste à suivre de très près, et voici pourquoi.

Je l'avoue d'emblée : la semaine dernière, pour moi, « rattle » voulait dire hochet. Un objet qui fait du bruit, qui finit sous le canapé, et dont personne ne sait vraiment ce qu'il fait là.

Le 17 décembre 2026, Anthropic a sorti un autre Rattle. Celui-là fait aussi du bruit, mais chez les développeurs. C'est un langage de programmation qui promet une chose assez folle : vérifier mathématiquement que le code fait ce qu'on lui demande, jusqu'aux octets que le processeur exécute.

Quand on passe ses journées à faire écrire du code par des agents, ce genre de promesse attire l'attention. Alors j'ai lu la doc, les fils de discussion, et j'ai essayé de répondre à une question simple : est-ce que ça change quelque chose pour une usine agentique ?

## Rattle en deux minutes

Rattle est un langage proche de Rust, avec des types dépendants, publié par Anthropic sous forme de « research preview ». En clair : un prototype de laboratoire, pas un produit.

Ce qu'on trouve dans la boîte :

- **Un compilateur et AnTT**, l'outil de vérification maison. Chaque fonction a son cahier des charges, écrit avec `requires` (ce qui doit être vrai avant) et `ensures` (ce qui sera vrai après).
- **Une vérification mathématique qui descend jusqu'au binaire**, grâce à un modèle formel d'un processeur x86 et de Linux.
- **Un backend O3 entièrement vérifié**, annoncé comme compétitif avec LLVM O3.
- **Un dialecte Rust** : du Rust ordinaire, sans cahier des charges, peut obtenir une vérification de sûreté mémoire, souvent sans effort manuel.
- **Deux Agent Skills** à copier dans un outil de code, pour qu'un modèle écrive le code Rattle et sa vérification mathématique.

Prenons un distributeur de billets. Son cahier des charges dit : si la carte est valide et le solde suffisant, le client reçoit exactement 50 €, et son compte est débité d'exactement 50 €. Pas 49, pas 51, et jamais deux fois. Rattle vérifie mathématiquement que le programme respecte ces règles dans tous les cas, pas seulement dans ceux qu'on a pensé à tester.

Le compilateur transforme chaque cahier des charges en une liste de points à vérifier. Le borrow checker règle les cas simples, le reste passe par une tactique automatique ou un raisonnement écrit à la main. Pour l'expliquer à sa grand-mère : c'est un contrôle technique, sauf qu'au lieu de tester les freins sur le parking, on vérifie chaque pièce de la voiture, jusqu'à la dernière vis.

Les démos donnent le ton : un compilateur vérifié, une zlib vérifiée environ 1,5 fois plus rapide que libdeflate dans un test préliminaire, et la majeure partie de Mathlib (Lean) portée vers AnTT. Le README annonce aussi des builds de debug environ 10 fois plus rapides que ceux de Rust.

L'argument central d'Anthropic tient en une phrase : la vérification formelle devient vraiment utile quand ce sont des modèles qui écrivent la majorité du code. Et plus les modèles progressent, plus ils peuvent vérifier des programmes difficiles.

## Ce que Rattle changerait dans une usine agentique

Aujourd'hui, une usine agentique ressemble à une cuisine de restaurant. Des agents écrivent, d'autres relisent, des tests goûtent la sauce. Au bout de la chaîne, un humain valide en espérant ne rien avoir raté.

Le problème est connu : un test ne vérifie que les cas auxquels on a pensé. Un agent relecteur peut se tromper de la même manière que l'agent rédacteur. Bref, on a beaucoup de confiance et peu de garanties.

Rattle propose d'ajouter un juge qui ne se fatigue pas et qui ne négocie pas : la vérification mathématique. La chaîne deviendrait :

1. **L'humain écrit le cahier des charges.** Ce que la fonction exige en entrée, ce qu'elle garantit en sortie.
2. **L'agent écrit le code et de quoi le vérifier**, avec les Agent Skills fournies.
3. **AnTT fait la vérification mathématique.** Elle passe ou elle ne passe pas. Pas de « ça m'a l'air bon ».
4. **Le binaire sort avec son certificat**, valable jusqu'aux octets x86.

Le déplacement est important. L'humain arrête de relire 3 000 lignes générées un vendredi à 18 h. Il relit le cahier des charges, qui tient en quelques lignes. Le rôle du développeur glisse vers celui d'architecte de spécifications.

## Les axes où ça peut vraiment rapporter

| Axe | Ce que Rattle apporterait | Où ça compte pour nous |
| --- | --- | --- |
| Confiance dans le code généré | Une vérification mathématique faite par la machine remplace « l'agent pense que c'est bon » | Livrer du code agentique au forfait sans exploser le budget de recette |
| Revue humaine | On relit des cahiers des charges courts, plus des milliers de lignes | Moins de goulot d'étranglement côté experts |
| Sécurité mémoire | Le dialecte Rust apporte une vérification de sûreté mémoire, souvent sans effort manuel | Briques système, parsers, connecteurs exposés |
| Composants critiques | Compression, crypto, parsing vérifiés jusqu'au binaire | Clients régulés : assurance, banque, santé, secteur public |
| Auditabilité | Les spécifications et les vérifications sont des artefacts versionnés (`specs/`, `proofs/`) | Une vérification mathématique se montre à un auditeur, une impression de qualité ne se montre pas |
| Performance | Backend O3 vérifié annoncé au niveau de LLVM O3, debug annoncé 10 fois plus rapide que Rust | Pas besoin de choisir entre correct et rapide |
| Souveraineté | Licence Apache-2.0, tout tourne en local sur x86-64 Linux | Compatible avec des usines hébergées chez le client, sur Scaleway ou on-prem |

Le point le plus intéressant est le dernier. Toute la vérification s'exécute sur nos machines, sans appel à un service externe. Pour une usine souveraine, c'est un bon signe.

## Les problèmes et les risques

Voilà pour la carte postale. Maintenant, les petits caractères au dos.

**1. Ce n'est pas fait pour la production.** Anthropic le dit noir sur blanc : pas de déploiement, pas d'audit de sécurité, pas de maintenance, pas de contributions externes. On parle d'un prototype de recherche.

**2. La vérification contrôle ce qu'on lui demande, pas ce qu'on voulait.** Un cahier des charges mal écrit donne un programme parfaitement vérifié… et parfaitement faux. Le risque se déplace du code vers la spécification. Il ne disparaît pas.

**3. La base de confiance a des trous.** La traduction du code source vers la représentation intermédiaire n'est pas prouvée, car le langage n'a pas encore de sémantique formelle. L'exécutable `rattle` lui-même n'est pas vérifié. Et le modèle x86/Linux est testé, pas prouvé.

**4. Un programme vérifié peut quand même planter.** Il peut s'arrêter faute de pile ou de mémoire. Et l'option `--unproved` saute toutes les vérifications : à bannir de toute pipeline sérieuse.

**5. Le périmètre est étroit.** x86-64 Linux uniquement, pas d'ARM ni de RISC-V, une FFI limitée au C, une bibliothèque standard incomplète. Les vérifications ne couvrent pas les programmes qui appellent du code étranger.

**6. L'outillage est lourd.** Compiler le compilateur prend 4 à 6 heures sur 12 cœurs et 32 Gio de RAM. Il faut au minimum 16 Gio de RAM et AVX2 pour les premiers exemples. Ça se dimensionne dans une usine.

**7. Le pari sur un éditeur.** Sur Hacker News, plusieurs développeurs hésitent à miser sur un langage d'Anthropic. La gouvernance n'est pas encore définie. Un langage vit des années ; un prototype non maintenu, beaucoup moins.

**8. Le coût de la vérification.** Une vérification préparée par agent coûte des tokens et du temps de vérification. Sur un projet au forfait, il faut savoir où ce surcoût se rembourse.

**9. Les compétences.** Lire un cahier des charges écrit en AnTT n'est pas du Java. Si personne dans l'équipe ne sait juger une spécification, la vérification devient une boîte noire de plus.

## Ce qu'il faut surveiller avant de se lancer

Pas question de mettre Rattle dans une usine client demain matin. Voici les signaux qui feraient passer le sujet de « veille » à « pilote ».

**Côté projet**

- Une gouvernance annoncée, et l'ouverture aux contributions externes
- Une maintenance officielle, avec un rythme de versions
- Un audit de sécurité publié
- Une sémantique formelle du langage de surface, qui fermerait le trou entre le source et la représentation intermédiaire
- Le support d'ARM, utile pour les instances cloud récentes
- Une FFI plus large que le C, et des vérifications qui couvrent les appels à du code étranger

**Côté écosystème**

- Des retours d'usage réel, hors démos d'Anthropic
- Des comparaisons indépendantes avec Verus, SPARK ou Lean
- Des agents d'autres éditeurs capables de préparer des vérifications Rattle, pour éviter la dépendance à un seul fournisseur

## État des lieux au 20 décembre 2026

Trois jours après sa sortie, Rattle est une démonstration de recherche impressionnante, pas un outil. Voici où en sont les choses à date.

- **Ce qui existe :** un compilateur, l'outil de vérification AnTT, un modèle de x86 et de Linux, des démos (compilateur et zlib vérifiés) et deux Agent Skills pour faire écrire du Rattle par un modèle.
- **Ce qui manque :** une maintenance, un audit de sécurité, une gouvernance, l'ouverture aux contributions, et une sémantique formelle du langage lui-même.
- **Ce qui reste annoncé, pas mesuré :** les gains de performance viennent de la documentation d'Anthropic. Aucun test indépendant n'est encore publié.
- **Ce qu'en dit la communauté :** un accueil enthousiaste sur la conception, des doutes sur la base de confiance, et de la prudence face à un langage porté par un seul éditeur.

Pour une usine agentique, rien n'est utilisable en l'état. L'intérêt de Rattle est ailleurs : il montre une direction possible, où les agents écrivent le code, les humains écrivent les cahiers des charges, et une machine vérifie l'ensemble. Reste à voir si cette direction tiendra hors du laboratoire.

Quant au hochet, le vrai, il a fini par réapparaître sous le canapé. Lui non plus n'était pas prêt pour la production.

## Sources

- [Rattle, dépôt GitHub d'Anthropic](https://github.com/anthropics/rattle)
- [README de Rattle](https://github.com/anthropics/rattle/blob/main/rattle/README.md)
- [Discussion sur Hacker News](https://news.ycombinator.com/item?id=50953345)
- [Fiche AI TLDR sur Rattle](https://ai-tldr.dev/releases/anthropic-rattle-language/)
- [RuntimeWire : Anthropic rend Rattle public](https://runtimewire.com/article/anthropic-makes-rust-like-rattle-public-as-an-unmaintained-research-preview)
