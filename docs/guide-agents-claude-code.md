# Guide : Créer et utiliser des agents Claude Code

> Pour Raymond Perruchoud — NeuroGolfPerformance

---

## 1. Qu'est-ce qu'un agent Claude Code ?

Un agent est un fichier `.md` dans `.claude/agents/` qui définit une mission spécialisée.
Claude peut déléguer du travail à cet agent comme un "assistant spécialisé".

```
monprojet/
  .claude/
    agents/
      scientific-researcher.md    ← agent de recherche
      accessibility-checker.md    ← agent d'audit
      code-reviewer.md            ← agent de revue
```

---

## 2. Anatomie d'un agent

```markdown
# Nom de l'agent

Description du rôle (1-2 phrases).

## Mission
Ce que l'agent doit faire.

## Instructions
Comment il doit le faire, étape par étape.

## Contraintes
Ce qu'il ne doit PAS faire.

## Format de sortie
Comment structurer les résultats.
```

### Règles importantes

- **Sois précis** : plus les instructions sont détaillées, meilleur est le résultat
- **Donne des exemples** : l'agent imite ce que tu lui montres
- **Définis la sortie** : fichier markdown, JSON, réponse directe, etc.

---

## 3. Comment invoquer un agent

### Depuis une conversation Claude Code

```
Utilise l'agent scientific-researcher pour rechercher [sujet]
```

Claude lit le fichier `.claude/agents/scientific-researcher.md` et délègue.

### Depuis une commande personnalisée

Créer `.claude/commands/recherche.md` :

```markdown
Utilise l'agent scientific-researcher pour rechercher $ARGUMENTS.
Fais au minimum 10 recherches web différentes.
Ouvre chaque lien pertinent avec WebFetch pour extraire les détails.
```

Puis invoquer : `/recherche théorie polyvagale golf`

---

## 4. Le problème des permissions web

### Ce qui NE MARCHE PAS

Les agents lancés **en arrière-plan** (background) n'ont pas accès à :
- `WebSearch` (recherche web)
- `WebFetch` (lecture de pages web)

Car ces outils nécessitent votre approbation interactive, et un agent
en arrière-plan ne peut pas vous la demander.

### Ce qui MARCHE

| Méthode | Web ? | Vitesse | Profondeur |
|---|---|---|---|
| Agent en arrière-plan | NON | Rapide | Limité aux connaissances internes |
| Agent au premier plan | OUI (avec approbation) | Moyen | Accès web complet |
| Recherche directe (vous demandez à Claude) | OUI | Lent mais complet | Maximum |
| Commande personnalisée | OUI (premier plan) | Moyen | Selon instructions |

### La meilleure stratégie : recherche directe itérative

Au lieu de déléguer à un sous-agent, demandez directement :

```
Fais une recherche approfondie sur la HRV et la performance sportive.
- Fais au moins 8 recherches web avec des mots-clés différents
- Pour chaque résultat pertinent, ouvre le lien avec WebFetch
- Extrais les détails : auteurs, année, méthode, résultats, conclusions
- Continue jusqu'à avoir au moins 30 études
- Sauvegarde dans research/2026-02-13-hrv-performance.md
```

---

## 5. Faire tourner une recherche "en boucle"

### Stratégie 1 : Recherche en profondeur (recommandé)

Dites à Claude de creuser chaque résultat :

```
Pour chaque étude trouvée :
1. Ouvre le lien avec WebFetch
2. Extrais la section "References" ou "Related articles"
3. Recherche ces références aussi
4. Continue sur 3 niveaux de profondeur
```

### Stratégie 2 : Recherche par variation de mots-clés

```
Recherche sur PubMed avec ces variations :
Ronde 1 : "HRV sport performance"
Ronde 2 : "heart rate variability athletic"
Ronde 3 : "cardiac vagal activity exercise"
Ronde 4 : "RMSSD athlete training"
Ronde 5 : "autonomic modulation sport"
Ronde 6 : "parasympathetic activity sport performance"
Ronde 7 : "variabilité cardiaque sport" (français)
Ronde 8 : "vagal tone elite athlete recovery"
Pour chaque ronde, ouvre les 5 premiers résultats PubMed.
```

### Stratégie 3 : Recherche par base de données

```
Recherche le même sujet sur des sources différentes :
1. PubMed (études biomédicales)
2. Google Scholar (toutes disciplines)
3. ResearchGate (PDF complets)
4. Frontiers (open access)
5. MDPI (open access)
6. ScienceDirect (payant mais abstracts)
7. SpringerLink (reviews)
```

### Stratégie 4 : Sessions multiples accumulées

Comme Claude Code a une mémoire persistante via les fichiers,
vous pouvez accumuler les résultats sur plusieurs sessions :

```
Session 1 : "Recherche HRV + sport → sauve dans research/hrv-sport.md"
Session 2 : "Lis research/hrv-sport.md et complète avec de nouvelles recherches"
Session 3 : "Lis research/hrv-sport.md et ajoute les études françaises"
```

Chaque session enrichit le même fichier.

---

## 6. Template d'agent de recherche optimisé

Voici un agent amélioré qui maximise le nombre d'études :

```markdown
# Agent : Recherche Scientifique Approfondie

Tu es un chercheur scientifique. Ta mission : trouver le MAXIMUM
d'études sur un sujet donné.

## Protocole de recherche (OBLIGATOIRE)

### Phase 1 : Recherche large (minimum 8 requêtes WebSearch)
- Varie les mots-clés (synonymes, anglais, français)
- Varie les filtres (meta-analysis, systematic review, RCT, 2020-2025)
- Note TOUS les résultats, même ceux qui semblent marginaux

### Phase 2 : Exploration en profondeur (WebFetch)
- Ouvre chaque lien PubMed/Frontiers/PMC trouvé
- Extrais : titre complet, auteurs, année, journal, PMID/DOI
- Extrais : méthode, taille échantillon, résultats clés, conclusion
- Note les "Related Articles" et "References" mentionnés

### Phase 3 : Suivi des citations
- Recherche les articles les plus cités dans les références
- Recherche les auteurs principaux pour trouver leurs autres travaux
- Cherche "citing articles" pour les études fondatrices

### Phase 4 : Synthèse
- Classe par niveau de preuve (méta-analyse > RCT > étude observationnelle > opinion)
- Identifie les consensus et les controverses
- Note les gaps dans la recherche

## Objectif quantitatif
- Minimum 30 études référencées par rapport
- Minimum 10 avec détails complets (méthode + résultats)
- Maximum de sources primaires (pas de blogs)

## Format de sortie
Fichier research/YYYY-MM-DD-[sujet].md
```

---

## 7. Résumé des commandes utiles

| Action | Commande |
|---|---|
| Recherche rapide | "Cherche 5 études sur [sujet]" |
| Recherche approfondie | "Fais 10 recherches web différentes sur [sujet], ouvre chaque lien" |
| Enrichir un rapport | "Lis research/fichier.md et ajoute 20 études supplémentaires" |
| Recherche ciblée PubMed | "Cherche sur PubMed : [termes exacts] et ouvre les 10 premiers résultats" |
| Suivi d'auteur | "Trouve toutes les publications de [auteur] sur [sujet]" |

---

## 8. Limitations à connaître

1. **WebSearch renvoie ~10 résultats par requête** → il faut multiplier les requêtes
2. **WebFetch peut échouer** sur certains sites (paywall, captcha) → toujours avoir un plan B
3. **Les sous-agents background n'ont pas le web** → utilisez le premier plan
4. **Claude a une fenêtre de contexte limitée** → pour les très grosses recherches, découpez en sessions
5. **Les URLs générées par Claude peuvent être incorrectes** → toujours vérifier les liens
