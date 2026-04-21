# scoring-rubric.md — Grille de scoring commune

> Référence partagée par fs-qualify et fs-find. Utilisée pour scorer les leads de manière cohérente, quel que soit le canal de découverte.

## Principe

La grille score un lead sur **10 points** répartis sur **5 signaux**. Chaque signal est indépendant : un lead peut scorer 10/10 sans mentionner son CA et 0/10 en ayant un gros compte LinkedIn.

Le scoring n'est pas une mesure de la personne : c'est une mesure de la **fenêtre d'opportunité** au moment T. Un lead à 4/10 aujourd'hui peut être à 8/10 dans 3 mois si son contexte change.

---

## Les 5 signaux et leur pondération

### Signal 1 : Douleur explicite (3 points)

**Ce qu'on mesure :** est-ce que le lead a exprimé une douleur précise, en ses propres mots, qui correspond à ce que le produit résout ?

| Score | Critère |
|---|---|
| 3/3 | Douleur nommée précisément, avec impact chiffré ou conséquence concrète ("je perds 30% MRR sur le churn") |
| 2/3 | Douleur nommée sans chiffre mais clairement formulée ("mon onboarding est catastrophique") |
| 1/3 | Douleur implicite ou vague ("j'ai des problèmes de rétention") |
| 0/3 | Aucune douleur exprimée, ou douleur hors scope produit |

**Exemples positifs :**
- "Spending 3h a day on cold outreach and getting 2% reply rate"
- "On a perdu 8 clients ce mois, tous partis avant le 7e jour"
- "Mon pipeline est vide, je code au lieu de prospecter"

**Exemples négatifs :**
- "Je veux améliorer ma prospection" (trop vague, score 1/3 max)
- "Des conseils sur le growth ?" (pas de douleur, score 0)

---

### Signal 2 : Intent (question vs statement) (2 points)

**Ce qu'on mesure :** est-ce que le lead cherche activement une solution, ou est-il en mode broadcast ?

| Score | Critère |
|---|---|
| 2/2 | Pose une question directe, demande une recommandation, cherche explicitement de l'aide |
| 1/2 | Partage une situation difficile mais ne pose pas de question (statement) |
| 0/2 | Post purement informatif, aucun signal de recherche de solution |

**Logique :** un post "comment vous gérez ça ?" = la fenêtre est ouverte. Un post "voilà mon problème" = la fenêtre est entrouverte. Un post "j'ai lancé mon SaaS" = pas de fenêtre.

**Exemples positifs :**
- "How do you guys handle follow-ups without burning the list?"
- "Quelqu'un a des recommandations pour qualifier des leads rapidement ?"
- "Any tools for automating cold outreach that actually work?"

**Exemples négatifs :**
- "Just launched my SaaS" (broadcast, 0/2)
- "Cold email is broken in 2026" (opinion, 0/2 sauf si suivi d'une question)

---

### Signal 3 : Récence (1 point)

**Ce qu'on mesure :** est-ce que le contexte est encore d'actualité ? Un lead qui a exprimé sa douleur il y a 3 semaines sur X a très probablement déjà trouvé une solution ou tourné la page.

La fenêtre varie fortement selon le canal : X et Reddit ont un feed chronologique brutal où un post de 10 jours est enterré. LinkedIn recycle le contenu via son algorithme, un post de 3 semaines peut encore générer des interactions. Product Hunt, c'est le launch day ou rien.

| Canal | Chaud (1/1) | Tiède (0.5/1) | Froid (0/1) |
|---|---|---|---|
| Reddit | < 7 jours | 7 à 14 jours | > 14 jours |
| X | < 5 jours | 5 à 10 jours | > 10 jours |
| LinkedIn | < 14 jours | 14 à 30 jours | > 30 jours |
| Indie Hackers | < 14 jours | 14 à 21 jours | > 21 jours |
| Product Hunt | < 48h | 48h à 5 jours | > 5 jours |

**Cas particulier :** si le post cible est tiède ou froid mais que le lead a posté sur un autre sujet récemment, ça confirme qu'il est encore actif sur la plateforme. Scorer 0.5/1 dans ce cas plutôt que 0/1.

**Note sur LinkedIn :** la date de dernière activité (commentaires, posts) prime sur la date du post cible. Un profil sans activité depuis 60 jours = 0/1 même si le post cible est récent.

---

### Signal 4 : Contexte professionnel (2 points)

**Ce qu'on mesure :** est-ce que le lead est bien dans l'ICP cible ? Un problème réel exprimé par quelqu'un hors ICP ne vaut pas le temps.

| Score | Critère |
|---|---|
| 2/2 | Bio ou historique confirme clairement : founder, freelance B2B, indé, vibe coder, early stage team |
| 1/2 | Contexte professionnel probable mais non confirmé (pas de bio claire, contexte du post suggère entrepreneur) |
| 0/2 | Profil étudiant, salarié en entreprise, B2C, ou contexte incompatible avec l'ICP |

**Signaux positifs de contexte pro :**
- "Founder @", "Building", "Solo founder", "Freelance", "Bootstrapped"
- MRR mentionné dans le profil ou le post
- Historique de posts sur des sujets early stage (pricing, churn, acquisition)

**Signaux négatifs de contexte :**
- "Marketing Manager @ [grand groupe]" (salarié, hors ICP solo)
- Pas de bio, pas d'historique (risque faible, à traiter avec prudence)
- B2C : mention d'audience, creators economy, pas de clients B2B

---

### Signal 5 : Sérieux / Audience (2 points)

**Ce qu'on mesure :** est-ce que le lead a une activité minimum qui confirme qu'il existe vraiment en tant que professionnel actif et qu'il sera réceptif ?

| Score | Critère |
|---|---|
| 2/2 | Audience significative (>500 followers X, >200 connections LinkedIn, >100 karma Reddit) ET historique de posts cohérents sur 3 mois+ |
| 1/2 | Audience minimale (>100 followers) OU historique court mais cohérent |
| 0/2 | Compte vide, nouveau, <100 followers/karma, pas d'historique clair |

**Attention :** l'audience n'est pas un critère de richesse ou de status. Un founder bootstrappé avec 150 followers peut être un meilleur lead qu'un influencer SaaS avec 10k followers qui ne cherche pas de solution. L'audience mesure ici le sérieux de la présence en ligne, pas l'influence.

---

## Score total et interprétation

| Score | Couleur | Interprétation | Action recommandée |
|---|---|---|---|
| 8 à 10 | Vert foncé | Lead hot, fenêtre ouverte, ICP parfait | Lancer `/fs-outreach` dans les 48h |
| 6 à 7.9 | Vert clair | Lead warm, contexte bon, intent partiel | Outreach possible avec angle doux, ou chercher plus de contexte |
| 4 à 5.9 | Orange | Lead tiède, 1 ou 2 signaux manquants | Mettre en veille, revenir dans 30 jours |
| 0 à 3.9 | Rouge | Lead froid, hors ICP ou pas de fenêtre | Passer, ne pas forcer |

**Règle absolue :** ne JAMAIS lancer `/fs-outreach` sur un lead < 6/10. L'outreach sur un mauvais lead brûle une opportunité et dégrade la réputation de domaine.

---

## Application par commande

### Dans `/fs-find`

La grille est utilisée pour pré-scorer des leads trouvés en batch. L'user évalue rapidement chaque lead trouvé et remplit la colonne Score dans le tableau de leads. Objectif : trier 20 à 50 leads en 15 à 20 minutes, ne garder que les >= 6.

**Mode rapide (batch) :**
- Lire le post ou profil, 1 minute max par lead
- Scorer mentalement les 5 signaux
- Saisir le score dans le tableau
- Passer au suivant sans s'attarder sur les < 5

### Dans `/fs-qualify`

La grille est utilisée pour analyser en profondeur un lead unique. Chaque signal est décortiqué, justifié par une citation ou un élément précis du profil/post. L'output inclut la grille complète avec les observations.

**Mode approfondi (lead unique) :**
- Extraire une citation exacte pour chaque signal si possible
- Justifier le score intermédiaire (pas juste "2/3", mais "2/3 parce que la douleur est nommée mais sans chiffre")
- Signaler si un signal est incertifiable (ex: Signal 4 si le profil est incomplet)

---

## Cas particuliers

### Lead sans profil public (Reddit ou email direct)

Les signaux 4 et 5 sont souvent partiels ou absurdes (Reddit = karma en proxy). Adapter :
- Signal 4 : évaluer sur le contenu du post uniquement, pas la bio
- Signal 5 : utiliser karma Reddit comme proxy. >100 karma = 1/2. >500 karma + post history pertinent = 2/2.

### Lead via referral (quelqu'un me l'a recommandé)

Le signal 2 (intent) peut être considéré 2/2 par défaut si la recommandation vient d'un client ou contact qui a vérifié le besoin. À noter dans la colonne "Source" du tableau leads.

### Lead inbound (il t'a contacté en premier)

Score automatique >= 7/10. Les signaux 2 et 3 sont automatiquement maximaux. Confirmer les signaux 1, 4 et 5 dans la conversation initiale avant de lancer `/fs-prep` directement.

---

## Règles anti-biais

1. **Ne pas surévaluer parce qu'on aime le profil.** Si le fondateur est sympa sur X, ça ne booste pas le score. La grille est factuelle.
2. **Ne pas sous-évaluer par humilité.** Un score 9/10 est possible et légitime. Ne pas lisser vers le milieu.
3. **Ne pas ajuster en fonction du nombre de leads déjà trouvés.** Si on a 3 leads ce soir et que les 3 scorent 4/10, on ne prospecte pas ce soir. On relance la recherche plutôt que de baisser les standards.
4. **Un score n'est pas un jugement de valeur.** Un lead à 3/10 n'est pas une mauvaise personne : c'est un mauvais timing. Traiter tous les leads avec respect, quoi qu'il arrive.

---

Version 1.0, 21 avril 2026.
