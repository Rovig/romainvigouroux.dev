---
title: "Des agents IA en production sans que la donnée quitte le client"
description: "Des usines agentiques dédiées à chaque client sur Scaleway, base de connaissances on-prem ou isolée : en production en 3 semaines à 3 mois."
date: 2026-12-10
slug: usines-agentiques-souveraines-scaleway
tags: [Architecture IA, Systèmes multi-agents, Cloud souverain]
keywords: [architecte IA, usine agentique, systèmes multi-agents, cloud souverain, Scaleway, RAG, souveraineté des données]
tldr: "Pour que des agents IA passent le comité sécurité, je déploie une usine agentique dédiée à chaque client sur Scaleway, avec une base de connaissances qui reste chez lui, on-prem ou dans un environnement isolé. Un socle Terraform éprouvé ramène la mise en production à 3 semaines à 3 mois selon le besoin."
problem: "Mettre des agents IA en production chez des clients qui refusent que leurs documents et leurs prompts partent chez un fournisseur hors d'Europe."
context: "Partenaires et clients de tous corps de métier, de 10 à 120 partenaires ou cas d'usage selon les déploiements."
constraints:
  - "La base de connaissances du client ne quitte pas son périmètre"
  - "Aucune donnée mutualisée entre clients"
  - "Hébergement en France ou en Europe, hors du CLOUD Act américain"
  - "Tenir la production : panne d'une zone, d'un modèle ou d'un outil"
stack: [Scaleway Kubernetes Kapsule, Scaleway Generative APIs, PostgreSQL, Object Storage, VPC, IAM, Secret Manager, Key Manager, Cockpit, Terraform]
outcome: "Des usines agentiques en production en 3 semaines à 3 mois selon le besoin, pour 10 à 120 partenaires ou cas d'usage, dans tous les corps de métier."
faq:
  - q: "Qu'est-ce qu'une usine agentique ?"
    a: "C'est un socle qui permet de produire et d'exploiter des agents IA à l'échelle : orchestration de plusieurs agents, modèles servis sur une infrastructure maîtrisée, base de connaissances propre au client et outils d'exploitation. Un nouveau cas d'usage devient un nouvel agent branché sur un socle déjà sécurisé, pas un nouveau projet."
  - q: "Comment garder la donnée d'un client hors de portée des autres clients ?"
    a: "Chaque client a sa propre usine, dans un projet Scaleway et un réseau privé qui lui sont dédiés, ou avec une base de connaissances qui reste dans son datacenter. Aucune base n'est partagée entre clients, et chaque agent n'accède qu'aux données dont il a besoin."
  - q: "Pourquoi Scaleway plutôt qu'un hyperscaler américain ?"
    a: "Scaleway est un fournisseur français, filiale du groupe iliad, avec des datacenters en Europe et hors du CLOUD Act. Il est certifié ISO 27001 et HDS, et sa qualification SecNumCloud auprès de l'ANSSI est en cours. Ses Generative APIs servent des modèles open-weight sans conserver les prompts."
  - q: "Combien de temps faut-il pour déployer une usine agentique souveraine ?"
    a: "Entre 3 semaines et 3 mois selon le besoin. Le socle est décrit en Terraform et réutilisé d'un client à l'autre : on l'adapte au réseau, à l'annuaire et aux sources de données du client, puis on se concentre sur les agents métier."
linkedin: false
linkedin_post: |
  Le POC d'agents IA plaît à tout le monde. Puis il arrive devant le RSSI.

  « Nos documents partent où ? Les prompts sont conservés ? Qui peut lire la base de connaissances ? »

  Ces questions sont légitimes, et elles bloquent plus de projets que la technique.

  Ma réponse : une usine agentique dédiée à chaque client, sur Scaleway. La base de connaissances reste chez lui, on-prem ou dans un réseau privé isolé. Rien n'est mutualisé.

  Avec un socle Terraform éprouvé, ces usines passent en production en 3 semaines à 3 mois selon le besoin, de 10 à 120 partenaires ou cas d'usage.

  Et chez vous, qu'est-ce qui bloque le passage des agents IA en production ?

  #IA #CloudSouverain #AgentsIA
draft: false
---
Pour mettre des agents IA en production chez des clients qui refusent que leurs données sortent de leur périmètre, je
déploie une **usine agentique** dédiée à chacun sur Scaleway, cloud français. Sa base de connaissances reste chez lui,
on-prem ou dans un réseau privé isolé. Grâce à un socle Terraform éprouvé, chaque usine passe en production en
3 semaines à 3 mois.

## Le POC plaît, puis il arrive devant le RSSI

Le scénario se répète. Une direction métier repère des tâches où des agents feraient gagner un temps fou :
qualification de demandes, analyse documentaire, réponse aux appels d'offres, support interne. Le POC sur une API
américaine convainc tout le monde.

Puis le projet arrive devant le RSSI, le DPO ou la direction juridique. Les documents internes partent-ils chez un
fournisseur soumis au CLOUD Act ? Les prompts sont-ils conservés ? Qui peut lire la base de connaissances ? Le projet
s'arrête là, et les agents restent une démo.

## La donnée du client ne doit jamais sortir de son périmètre

Le cœur du problème n'est pas le modèle. C'est la **base de connaissances**, la KB : l'ensemble des documents du
client, indexés pour qu'un agent retrouve le bon passage avant de répondre. C'est le principe du RAG, c'est-à-dire la
génération augmentée par la recherche : le modèle ne répond qu'à partir des extraits qu'on lui fournit.

Cette KB contient ce que le client a de plus sensible : contrats, procédures, historique client. Elle doit rester chez
lui, ne jamais côtoyer celle d'un autre client, et rester lisible seulement par les agents qui en ont besoin.

S'ajoute une contrainte d'exploitation : une usine utilisée chaque jour devient critique. Elle doit survivre à la
panne d'une zone, d'un modèle ou d'un outil.

## Ce qui ne passait pas le comité sécurité

| Option | Pourquoi je l'ai écartée |
|---|---|
| Brancher les agents sur une API de LLM américaine | Documents et prompts envoyés hors d'Europe, chez un acteur soumis au CLOUD Act |
| Une plateforme agentique SaaS mutualisée | Données de plusieurs clients sur la même plateforme, réversibilité faible |
| Tout héberger on-prem, GPU compris | Achat et exploitation de GPU hors de portée de la plupart des clients, délais longs |

## Une usine par client, une base qui reste chez lui

```text
Équipes métier du client
        │
Public Gateway + Load Balancer        ← seul point d'entrée exposé
        │
┌─ Projet Scaleway dédié au client · VPC privé ─────────────────────┐
│  Kubernetes Kapsule : orchestration multi-agents, droits par agent │
│        │                    │                        │             │
│  Generative APIs     Base de connaissances    IAM, Secret Manager, │
│  modèles open-weight PostgreSQL vectoriel     Key Manager, Cockpit │
│                      + Object Storage chiffré                      │
└────────────────────────────────────────────────────────────────────┘
        │  ou, option on-prem : lien privé chiffré
Datacenter du client : base de connaissances, rien n'est répliqué hors site
```

**Scaleway**, parce que c'est un fournisseur français, filiale du groupe iliad, avec des datacenters en Europe et hors
du CLOUD Act. Il est certifié ISO 27001 et HDS, et sa
[qualification SecNumCloud](https://www.scaleway.com/fr/security-and-compliance/secnumcloud/) auprès de l'ANSSI est en
cours. Je suis multi-certifié Scaleway : je connais ses services un par un, et je sais transposer sur ce cloud ce que
je fais sur Google Cloud.

**Les modèles** passent par les [Generative APIs](https://www.scaleway.com/en/docs/generative-apis/) : en serverless
pour démarrer vite, en déploiement dédié quand il faut des GPU réservés, un débit garanti ou un réseau isolé. Les
modèles sont open-weight, et Scaleway ne conserve pas les prompts.

**La KB** se loge de deux façons. Soit elle reste dans le datacenter du client, et les agents y accèdent par un lien
privé chiffré. Soit elle vit dans un projet Scaleway propre au client : base PostgreSQL vectorielle et buckets Object
Storage, sans exposition publique, chiffrés au repos.

**Le cloisonnement** suit trois règles : seule la passerelle est exposée, chaque agent n'accède qu'à ses outils et à
ses données, et chaque action d'agent est journalisée pour savoir qui a fait quoi, quand et sur quelle donnée.

**La résilience** est prévue dès le départ : nœuds répartis sur les zones de la région Paris, PostgreSQL managé en
haute disponibilité avec sauvegardes, bascule possible du déploiement dédié vers le serverless si un endpoint ne
répond plus. Un agent qui perd un outil le signale au lieu d'échouer en silence.

**La vitesse** vient du code : toute l'usine est décrite en Terraform, en modules réutilisés d'un client à l'autre. Je
ne repars jamais d'une page blanche. J'adapte un socle déjà durci au réseau, à l'annuaire et aux sources du client,
puis on passe aux agents métier.

## Ce que ça a donné

Ces usines passent en production en **3 semaines à 3 mois** selon le besoin. Elles servent de **10 à 120 partenaires
ou cas d'usage** et montent en charge à la demande. Les clients viennent de **tous les corps de métier** : le socle
reste le même, seuls les agents changent.

Le comité sécurité n'est plus le moment où le projet s'arrête. C'est celui où l'architecture se présente.
