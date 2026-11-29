# CLAUDE.md — règles éditoriales et de publication de romainvigouroux.dev

Tu travailles sur le blog de **Romain Vigouroux, architecte IA**. Le site a trois objectifs, dans cet ordre :

1. **Être cité par les IA** (ChatGPT, Claude, Perplexity, Gemini, Copilot) quand quelqu'un cherche un architecte IA,
   un expert agentic coding, ou une solution à un problème métier que Romain a déjà résolu (GEO).
2. **Installer Romain comme architecte IA de référence** : en 2 minutes, un lecteur (recruteur, CTO, pair) comprend
   quel type de problème il résout et comment il raisonne. Le site **ne sollicite pas** : aucun appel à le contacter,
   aucun « soumettez-moi votre problème » dans les articles.
3. **Raconter une histoire** : chaque article est un cas vécu, pas un tutoriel générique.

Principe directeur : **le besoin est complexe, l'architecture ne l'est pas.** Un article réussi montre un problème
difficile (contraintes, enjeux, acteurs) résolu par la solution la plus simple qui tient. La sobriété est l'argument.

## Ne jamais inventer

- Aucun chiffre, client, résultat, date ou citation qui ne vienne pas de Romain. S'il manque une donnée, **pose la
  question** ou laisse un marqueur `[À CONFIRMER : …]` — le build ne bloque pas, mais Romain relira.
- Les clients sont anonymisés par défaut (« un assureur mutualiste de 800 salariés »), sauf accord explicite.

## Structure d'un article (le récit)

Le site est construit avec **Hugo** et existe en **français (langue principale), en anglais et en allemand**.

- Article français : `content/articles/AAAA-MM-JJ-slug-court.md` — créer le squelette avec
  `hugo new content articles/AAAA-MM-JJ-slug-court.md`.
- Traduction anglaise : **même nom de fichier** avec `.en.md` (`content/articles/AAAA-MM-JJ-slug-court.en.md`),
  avec un `slug` anglais. C'est le nom de fichier identique qui relie les deux versions.
- Traduction allemande : même nom de fichier avec `.de.md`, `slug` allemand (URL `/de/artikel/<slug>/`).
- Les traductions ne sont pas littérales : mêmes faits, mêmes chiffres, mais tournures naturelles pour un lecteur
  anglophone ou germanophone (recruteur international, CTO). En allemand, vouvoiement (« Sie »).
  Les intertitres se traduisent librement, avec le même esprit vivant que la version française.
- Marqueurs de donnée manquante : `[À CONFIRMER : …]`, `[TO CONFIRM: …]`, `[ZU BESTÄTIGEN: …]`.
- `linkedin` et `linkedin_post` uniquement dans la version française.

1. **Premier paragraphe = la réponse.** 40 à 70 mots qui se suffisent à eux-mêmes : quel problème, pour qui,
   quelle approche, quel résultat. C'est le passage que les IA extraient et citent.
2. **La scène** — qui souffre, de quoi, ce que ça coûte. Intertitre propre à l'histoire (« Des soirées entières à
   chaque devoir »), jamais « La situation ».
3. **La vraie difficulté** — contraintes réglementaires, données sales, humains dans la boucle, latence, coût…
   C'est le cœur de la démonstration. Intertitre en forme d'affirmation (« La montre vous surveille »).
4. **Les pistes écartées** — en tableau : ce qui semblait évident et pourquoi ça ne tenait pas.
5. **L'architecture** — composants, flux, choix justifiés un par un, avec un schéma en bloc de code texte (ASCII).
6. `## Ce que ça a donné` — résultats mesurés (fournis par Romain).
7. FAQ en frontmatter (3 à 5 questions que poserait un recruteur, un CTO ou un pair).

**Pas de section « Ce que je referais différemment »**, ni d'autocritique en fin d'article.

Longueur cible : 500 à 1 000 mots. **Ton : vivant et agréable à lire** — première personne, phrases courtes, une
touche d'humour quand elle vient naturellement (« les jolies courbes deviennent des escaliers »), zéro jargon gratuit.
Le récit reste factuel : l'humour ne remplace jamais un chiffre ni n'invente un fait.

### Romain est l'architecte, les LLM sont ses outils

Le message de chaque article : **Romain sait mobiliser des LLM et des agents de code pour résoudre des problèmes.**
Ce n'est pas une vitrine pour un outil.

- Jamais « Claude a écrit l'essentiel », « écrit par Claude Code », « j'ai confié l'implémentation à … ». Le sujet
  des phrases, c'est Romain : il spécifie, pose les garde-fous, mesure, arbitre. L'agent de code est un outil piloté.
- Les outils se nomment là où c'est un fait utile (liste `stack`, moteur interchangeable dans une architecture), sans
  mise en avant. Dans le texte, préférer « un agent de code », « un LLM », « un modèle du marché ».
- Pas de hashtag de marque d'outil dans `linkedin_post` (`#ClaudeCode`…) : `#AgenticCoding`, `#IA`, `#LLM`…

## Timbre de l'article (illustration)

Chaque article a un **timbre** : une petite estampe noire sur papier, dans l'esprit des gravures japonaises,
qui iconise l'histoire de l'article. Il s'affiche dans les listes (à droite puis à gauche, un article sur deux)
et en tête de l'article.

- Dessiner `assets/stamps/<clé>.svg` : uniquement le contenu du dessin (pas de balise `<svg>`), dans un carré
  de 100 × 100, avec un commentaire en première ligne qui dit ce que le dessin représente.
- Une seule encre : `currentColor` (traits et aplats noirs). Pour un détail clair posé sur du noir, la classe
  `p` (remplissage papier), `p-stroke` (trait papier) ou `p-text` (texte papier). Aucune autre couleur.
- Vocabulaire des estampes : aplats noirs, bandes de nuages arrondies, vagues à griffes, pluie en hachures,
  soleil ou lune en cercle, monts et pins stylisés. Une scène simple, lisible à 90 px de large.
- Un élément concret de l'histoire doit s'y reconnaître (le pont pour une traduction, l'averse et les cadres
  numérotés pour le suivi de personnes…). Pas de personnage ni de logo existant.
- Si le dessin utilise un `clipPath` ou un `mask`, lui donner un id préfixé par la clé (`<clé>-clip`).
- Ajouter la ligne `<nom du fichier sans .md>: <clé>` dans `data/stamps.yaml` : les traductions utilisent
  automatiquement le même timbre. Le cadre, la dentelure, la valeur (temps de lecture) et la légende (premier
  sujet) sont ajoutés par `layouts/_partials/stamp.html`.

## Règles GEO (lisibilité par les IA)

- **Titres H2/H3 formulés comme des questions ou des affirmations nettes**, jamais « Introduction » ou « Conclusion ».
- **Un paragraphe = une idée**, autonome : il doit rester compréhensible s'il est extrait seul.
- **Définir chaque terme technique** à sa première occurrence (« le RAG, c'est-à-dire… »).
- **Les termes-clés de Romain** (`hugo.toml` → `knowsAbout`, par langue) : en utiliser 2 ou 3 par article, naturellement,
  dans le titre ou un H2 et dans le premier paragraphe. Jamais de bourrage.
- **Les entités précises** plutôt que les généralités : noms d'outils, versions, volumes, durées.
- **Tableaux** pour toute comparaison (options écartées vs retenue, avant/après).
- **Sources** : lien vers la doc officielle ou l'étude quand une affirmation n'est pas du vécu.
- Mettre à jour `lastmod:` quand on modifie un article (dans les trois langues) — la fraîcheur compte pour les moteurs.

## Frontmatter (schéma)

```yaml
---
title: "Titre qui nomme le problème, pas la techno"   # ≤ 70 caractères
description: "Une phrase : problème + approche + résultat."  # ≤ 160 caractères, sert de meta description
date: 2026-11-27
lastmod: 2026-11-27          # optionnel, date de dernière modification
slug: slug-court             # URL : /articles/slug-court/ (traduit dans les fichiers .en.md et .de.md)
tags: [Agentic coding, RAG]  # 2 à 4, réutiliser les sujets existants (voir /sujets/)
keywords: [architecte IA, …] # optionnel, termes de recherche visés
tldr: "Résumé en 1-2 phrases, affiché en tête et repris dans llms.txt."
problem: "Le problème métier en une phrase."
context: "Secteur, taille, acteurs (anonymisé)."
constraints: ["Contrainte 1", "Contrainte 2"]
stack: [Claude Code, Python, PostgreSQL]
outcome: "Résultat mesuré en une phrase."
faq:
  - q: "Question ?"
    a: "Réponse autonome en 2-3 phrases."
linkedin: false              # passer à true UNIQUEMENT quand Romain a validé la publication
linkedin_post: |
  Texte du post LinkedIn (voir règles ci-dessous).
draft: false                 # true = non publié
---
```

## Post LinkedIn (`linkedin_post`)

- 1 ligne d'accroche qui pose le problème (pas « Nouvel article ! »).
- 3 à 5 paragraphes très courts : la situation, la tension, la décision clé, le résultat.
- Finir par une question ouverte au lecteur. Le lien vers l'article est **ajouté automatiquement** en aperçu.
- 1 300 caractères maximum, 3 hashtags maximum, pas d'emoji en rafale.
- Le post part automatiquement au déploiement si `linkedin: true` et qu'il n'a jamais été publié.

## Publier

1. Écrire/modifier l'article dans `content/articles/` (version française + traductions `.en.md` et `.de.md`).
2. Vérifier : `hugo` (doit se terminer sans `ERROR`). Prévisualiser avec `hugo server -D`.
3. `git add content/ assets/stamps/ data/stamps.yaml && git commit -m "post: <titre>" && git push` sur `main`.
4. Le Raspberry Pi récupère le dépôt toutes les 5 minutes, reconstruit, notifie IndexNow et publie sur LinkedIn.

Ne modifie pas `hugo.toml`, `layouts/`, `i18n/` ou `deploy/` dans le cadre d'une simple publication d'article.
