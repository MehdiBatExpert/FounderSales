# ARCHITECTURE FounderSales

> Ce document décrit l'orchestration des 7 commandes, leur chaînage, et la logique de détection hybride (skills maison présents vs absents).

## Vue d'ensemble

FounderSales est un **plugin Claude Code** composé de 7 commandes indépendantes mais chaînables. Chaque commande est un skill isolé (un fichier SKILL.md + références) qui peut être utilisé seul ou dans un workflow complet.

### Principe directeur

**Chaque commande produit un artefact markdown sauvegardable.** L'user est libre de le coller dans Notion, Obsidian, un doc Google, ou directement dans sa session Claude suivante. Aucune commande ne dépend d'un stockage interne au plugin.

---

## Les 7 commandes

| # | Trigger | Mission | Input | Output |
|---|---|---|---|---|
| 1 | `/fs-icp` | Définir un ICP B2B actionnable | Description produit + vertical cible | `icp-[produit].md` (2 à 3 pages) |
| 2 | `/fs-find` | Identifier 20 à 50 leads qualifiés | ICP + canal (Reddit, X, LinkedIn, Product Hunt, Indie Hackers) | `leads-[date].md` (tableau scoré) |
| 3 | `/fs-qualify` | Scorer la douleur d'un lead unique | Profil lead + contexte | `qualif-[lead].md` (score 0-10 + raisonnement) |
| 4 | `/fs-outreach` | Rédiger un message d'outreach personnalisé | Lead qualifié + canal + ton | Message prêt à coller |
| 5 | `/fs-sequence` | Planifier une séquence de relance | Premier message envoyé | Séquence 4 touches sur 14 jours |
| 6 | `/fs-prep` | Préparer un call découverte | Lead + produit + enjeu | Agenda 30 min + questions MEDDIC adaptées |
| 7 | `/fs-debrief` | Débriefer un call et scorer | Notes brutes du call | Compte rendu structuré + score MEDDIC + next step |

---

## Flow de chaînage (le happy path)

```
/fs-icp
   │
   ▼ (ICP validé)
/fs-find  ─────────────────► 20 à 50 leads scorés
   │
   ▼ (lead prioritaire sélectionné)
/fs-qualify  ───────────────► score 0-10 + raisonnement
   │
   ▼ (si score ≥ 7)
/fs-outreach  ──────────────► message 1 prêt
   │
   ▼ (message envoyé par l'user, hors plugin)
/fs-sequence  ──────────────► relances J+3, J+7, J+14
   │
   ▼ (le lead répond et book un call)
/fs-prep  ──────────────────► agenda + questions
   │
   ▼ (call réalisé)
/fs-debrief  ───────────────► compte rendu + next step
```

### Règle de chaînage

Chaque commande prend en input soit :
- Un prompt utilisateur direct (mode standalone)
- Le fichier markdown produit par la commande précédente (mode chaîné)

**L'user peut entrer ou sortir du workflow à n'importe quelle étape.** Les commandes ne sont pas obligées d'être utilisées dans l'ordre. Un user qui a déjà son ICP peut sauter directement à `/fs-find`.

---

## Mode hybride : détection des skills maison

FounderSales détecte au runtime la présence de 2 skills internes Mehdi et adapte son comportement :

### Skill `reddit-mmn` (scoring Reddit avancé)

**Si présent :** `/fs-find` avec `canal=reddit` délègue à `reddit-mmn` pour le scraping + scoring fin. FounderSales reçoit les leads et formate l'output. Le scoring est plus précis (9 signaux pondérés vs 5 signaux génériques).

**Si absent :** `/fs-find` utilise un scoring générique Reddit (5 signaux : mention douleur, question vs statement, post récent, karma auteur, subreddit high intent). L'user peut scraper manuellement via le moteur de recherche Reddit et coller les posts dans Claude.

### Skill `brevo-outreach` (envoi email)

**Si présent :** `/fs-sequence` propose en fin d'output un appel direct à `brevo-outreach` pour programmer l'envoi des relances J+3, J+7, J+14.

**Si absent :** `/fs-sequence` produit 4 templates d'emails clé en main avec metadata (objet, date d'envoi suggérée, CTA) que l'user copie dans son outil préféré (Gmail, Outlook, Lemlist, Instantly, Brevo manuel).

### Mécanique de détection

Dans chaque SKILL.md concerné, une section "Mode hybride" instruit Claude à vérifier la présence des skills via la liste `available_skills` en début de runtime. Pas de code exécuté, juste une vérification déclarative.

---

## Dépendances externes

**Aucune.** FounderSales n'appelle aucune API externe, ne requiert aucun credential, ne scrape rien automatiquement. Tout le travail se fait dans la session Claude de l'user, avec les données qu'il fournit en input.

C'est un choix produit fort :
- Pas de friction d'onboarding (pas de config API)
- Pas de risque de leak de credentials
- Pas de dépendance à des services tiers qui peuvent disparaître
- Compatible avec Claude Code, Claude app, Claude.ai web

---

## Arborescence du plugin

```
foundersales/
├── plugin.json              → Métadonnées (nom, version, auteur, description)
├── README.md                → Documentation user (install, commandes, exemples)
├── docs/
│   ├── ICP.md              → Source de vérité persona
│   ├── ARCHITECTURE.md     → Ce document
│   ├── SECURITY.md         → Guards RGPD + prompt injection
│   └── COMMANDS.md         → Spec détaillée des 7 commandes
├── commands/
│   ├── fs-icp/SKILL.md
│   ├── fs-find/SKILL.md
│   ├── fs-qualify/SKILL.md
│   ├── fs-outreach/SKILL.md
│   ├── fs-sequence/SKILL.md
│   ├── fs-prep/SKILL.md
│   └── fs-debrief/SKILL.md
└── references/
    ├── channels.md          → Spécificités par canal (Reddit, X, LinkedIn, PH, IH)
    ├── meddic.md            → Framework MEDDIC simplifié pour fs-prep et fs-debrief
    ├── cold-email-patterns.md → Structures de messages éprouvées
    ├── objection-handling.md → Réponses aux 10 objections classiques B2B early stage
    └── scoring-rubric.md    → Grille de scoring commune à fs-qualify et fs-find
```

---

## Principes de design

### 1. Chaque commande est un expert vertical

Pas de commande généraliste. `/fs-outreach` ne sait pas définir un ICP. `/fs-icp` ne sait pas rédiger un message. Chaque skill est monotâche et excellent sur sa tâche.

### 2. Output markdown, jamais JSON

L'user copie, colle, partage, archive. Le markdown sert mieux cet usage que du JSON.

### 3. Pas de "generate more" infinis

Chaque commande produit un artefact fini. Si l'user veut plus de leads, il relance `/fs-find` avec des paramètres différents. Pas de pagination, pas de "suite".

### 4. Contexte métier à chaque appel

Chaque SKILL.md rappelle explicitement l'ICP (solo founder B2B 0-15k MRR) pour éviter la dérive vers des conseils génériques de sales enterprise.

### 5. Principe de moindre surprise

Le trigger de chaque commande est littéralement son nom (`/fs-icp`, `/fs-find`, etc.). Pas d'alias obscurs, pas de raccourcis. La mémorabilité prime.

---

## Évolutions futures (hors scope v1.0)

Listées ici pour tracer la réflexion, PAS à implémenter maintenant :

- `/fs-offer` : générer une offre commerciale post call (proposal)
- `/fs-case-study` : transformer un client signé en case study marketing
- `/fs-referral` : script de demande de referral à un client signé
- Intégration CRM (Airtable, Notion) via MCP
- Version Sales Teams : multi user, dashboards, lead assignment
- Version Freelance : focus sur lead gen Upwork/Malt

Ces évolutions dépendent entièrement des retours des 5 à 10 premiers users.

---

Version 1.0, 21 avril 2026.
