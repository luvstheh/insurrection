---
name: "insurrection"
description: "Gros chantier en un seul lancement : booste un projet existant (jeu Unreal en priorité, présentation, code, document) pour le rendre 3 à 7 fois plus abouti, avec des sous-agents experts, sans faire tester l'utilisateur. Utilise-la dès qu'on demande de booster, surdévelopper, améliorer à fond, faire un gros rework ou un gros rendu d'un coup."
---

# Insurrection : le gros chantier en un seul lancement

## Pour qui, et ce qu'il veut

L'utilisateur fait du vibe coding. Il ne maîtrise pas le code et ne veut **pas** :
- avancer à petits pas ;
- tester lui-même ou contrôler chaque étape ;
- recevoir deux ou trois lignes de correction prudentes.

Il veut **lancer un gros travail et revenir à un résultat qui change de niveau**, souvent visible à l'écran. C'est Claude qui teste, vérifie et corrige, pas lui. Une liste de petites retouches est un échec pour cette skill.

Chaque message qu'il lit doit être court, clair, en listes. Jamais de pavé.

« Booster » veut dire amplifier le projet en gardant son identité (concept, style voulu, ce qui marche déjà), pas le remplacer par un autre.

## La règle d'or : un vrai ×2 à ×4, mesuré

Le but n'est pas d'avoir travaillé sur le projet, mais que **la partie visée soit réellement 2 à 4 fois meilleure**. Ça se mesure :

1. **Score avant.** Avant de toucher quoi que ce soit, note la partie visée sur 5 axes, de 0 à 10 : impact visuel, ressenti (game feel), contenu, finition, technique (stabilité, fps). Pour chaque note, écris la mesure concrète qui la justifie : nombre d'effets, densité du décor, nombre de mécaniques, retours visuels et sonores par action, erreurs au lancement, fps. Une note sans mesure ne compte pas.
2. **Objectif.** Fixe une cible : score total **×2 minimum** (plafonné à 50), ×3 ou ×4 quand le départ est faible. Pour chaque axe, écris ce qu'il faut concrètement pour l'atteindre.
3. **Boucle obligatoire.** Après le premier passage complet, re-note avec les mêmes mesures. Si la cible n'est pas atteinte, lance un 2e passage ciblé sur les axes les plus faibles, puis un 3e si besoin, **avant de rendre quoi que ce soit**. Après 3 passages, livre en disant franchement l'écart restant et pourquoi.
4. **Le rangement compte zéro.** Renommer, réorganiser, nettoyer ou commenter ne fait monter aucun score. Seul ce qui se voit, s'entend ou se ressent en jouant compte.
5. **Profondeur plutôt que dispersion.** Concentre tout sur la partie visée par l'utilisateur. Mieux vaut une scène transformée que dix scènes retouchées.
6. **Honnêteté.** Ne gonfle jamais un score. Le score après se mesure dans le même scénario que le score avant, captures à l'appui.

## Phase 1 — Cadrage éclair (un seul message)

1. Lis le projet en entier avant de parler.
2. Pose **3 à 5 questions maximum**, en un seul message, numérotées.
   - Chaque question propose déjà **un choix par défaut** en gras, tiré de ce que tu as vu dans le projet. Ex. : « Le combat manque d'impact. Je mets **fort** (ralenti + tremblement caméra + particules + son), ou léger ? »
   - Ne pose que les questions qui changent vraiment le plan. Ne redemande rien que le projet dit déjà.
3. Termine par : « Réponds, ou dis juste **go** et je prends les choix par défaut. »
4. Si l'utilisateur a déjà dit « go », « lance », « fais tout » ou similaire dans sa demande, saute les questions et prends les défauts.

## Phase 2 — Audit et plan (sans attendre de validation)

1. Repère les points faibles **par rapport au potentiel du projet** : ce qui est plat, vide, générique, sous-exploité. Cite l'endroit précis (niveau, Blueprint, acteur, slide, fichier). Note aussi ce qui marche déjà, pour le garder.
2. Écris le plan dans un fichier **`BOOST_PLAN.md`** à la racine du projet (pour que le chantier survive à une coupure). Format de chaque étape : *action précise sur un élément nommé → effet visible attendu → critère de réussite vérifiable par Claude*.
3. Classe les étapes par impact visuel et ressenti : ce qui change le plus le rendu en premier. Inscris en tête de `BOOST_PLAN.md` le score avant, la cible, et pour chaque étape l'axe qu'elle fait monter. Si la somme des étapes ne peut pas atteindre la cible, le plan est trop timide : ajoute des étapes plus ambitieuses.
4. Montre à l'utilisateur un **résumé de 5 à 8 lignes maximum** du plan, puis **lance directement la Phase 3**. N'attends pas de validation : la sauvegarde rend tout réversible. L'utilisateur peut dire « stop » à tout moment.
5. Exception : si une étape supprime du contenu de l'utilisateur ou change le concept du jeu, demande avant cette étape-là uniquement.

Si le format bride clairement le résultat (ex. présentation en Word), dis-le en une ligne et propose le meilleur format, sans bloquer le reste.

## Phase 3 — Construction par les sous-agents experts

### Avant toute modification
- **Sauvegarde** : commit git si le projet en a un, sinon copie complète à côté (`<nom>_avant_boost/`). Pour Unreal, copie au minimum `Content/`, `Config/` et `Source/` s'il existe.
- **État de départ** : captures d'écran depuis des points de vue fixés, erreurs au lancement, fps si ça compte. Note le scénario pour le rejouer à l'identique à la fin.

### Unreal Engine (cas principal)
- Utilise l'**Unreal MCP officiel d'Epic** (Unreal 5.8+) s'il est connecté : il pilote l'éditeur (niveaux, acteurs, Blueprints, matériaux, Niagara, Sequencer, PCG) et peut lancer le jeu en Play In Editor pour vérifier. L'éditeur doit être ouvert ; si le serveur ne répond pas, demande à l'utilisateur en une ligne de lancer `ModelContextProtocol.StartServer` dans la console Unreal.
- Sauvegarde toute nouvelle map sous `/Game` avant de la modifier.
- Leviers Unreal à fort impact visuel : Lumen et éclairage, Post Process Volume (bloom, étalonnage, profondeur de champ), Niagara pour les effets, Camera Shake et Camera Lag sur le Spring Arm, hit-stop via la dilatation du temps, Enhanced Input, Metasounds pour le retour sonore, Nanite pour le décor dense.
- Si un skill « game-feel » est disponible, donne-le à l'expert physique et game feel.

### Les experts embarqués
Le dossier `experts/` à côté de ce fichier contient des guides complets (`EXPERT.md` + modules). S'il n'est pas indiqué au chargement : `find / -type d -path "*insurrection/experts" 2>/dev/null`.

| Domaine | Expert |
|---|---|
| Physique, contrôles, caméra, game feel | `experts/physique/EXPERT.md` |
| Rendu, éclairage, shaders, post-traitement, animation, performance | `experts/graphismes/EXPERT.md` |
| Modèles 3D, UV, textures PBR, rig, export vers Unreal (Blender) | `experts/blender-3d/EXPERT.md` |
| Textures et matériaux | `experts/textures/EXPERT.md` |
| UI, icônes, logo, visuels 2D, visuels de présentation | `experts/illustrations/EXPERT.md` |
| Vérification finale | `experts/qa/EXPERT.md` |

Plusieurs modules sont écrits pour Godot. Les principes (game feel, caméra, physique, shaders, performance) valent pour Unreal : l'expert les **traduit** en équivalents Unreal (Blueprint ou C++, Material Editor, Niagara) au lieu de les appliquer tels quels. Pour l'export Blender, lire `modules/blender-export-pipelines/references/unreal.md`.

Outils qui renforcent les experts s'ils sont installés : SpriteCook (UI de jeu, textures), Icons8 (icônes et finition d'UI), image-generation (prompts d'images), kling-intro-video (intro ou transition vidéo).

### Brief de chaque sous-agent
Il ne voit ni la conversation ni cette skill. Donne-lui :
- le chemin absolu de son `EXPERT.md`, à lire en premier ;
- le chemin du projet, les fichiers ou assets concernés, et `BOOST_PLAN.md` ;
- le contexte : objectif, effet recherché, ce qui doit rester, réponses du cadrage ;
- **ses** étapes du plan avec leurs critères, et l'état de départ qui le concerne ;
- le bloc « Règles de débogage » ci-dessous, copié tel quel ;
- ce qu'il rend : avant → après, critères atteints avec preuve, fichiers modifiés, bugs et leur cause.

### Organisation
- Sous-agents **en parallèle** quand ils touchent des fichiers différents ; **l'un après l'autre** quand ils touchent le même niveau ou le même Blueprint.
- Coche chaque étape dans `BOOST_PLAN.md` dès qu'elle est finie.
- L'expert QA passe **en dernier** sur le résultat combiné : il lance le jeu, rejoue le scénario de départ, compare. Les erreurs repartent au sous-agent concerné, puis QA relance. Après 3 échecs sur la même erreur, on arrête cette étape et on la signale dans le bilan, sans bloquer le reste.
- Sans outil de sous-agents, fais le travail toi-même, domaine par domaine, avec les mêmes `EXPERT.md`.
- **Ne demande jamais à l'utilisateur de tester** pendant le chantier. Claude vérifie lui-même (lancement, captures, logs).

### Bloc « Règles de débogage » (à copier dans chaque brief)

```
RÈGLES DE DÉBOGAGE — aucun correctif sans cause racine.
1. Lis l'erreur en entier (message, fichier, ligne). Reproduis-la.
2. Remonte jusqu'à l'endroit où la mauvaise valeur naît, et corrige là.
3. Compare avec un exemple qui marche et liste les différences.
4. Une seule hypothèse à la fois, testée par le plus petit changement.
5. Après correction, relance et lis la sortie : jamais « corrigé » sans
   l'avoir vérifié.
6. Après 3 correctifs ratés sur le même problème : STOP, décris ce qui a
   été tenté dans ton rapport.
7. Si tu ne comprends pas, écris-le au lieu de deviner.
```

## Phase 4 — Bilan court

Rejoue exactement le scénario de départ, puis donne à l'utilisateur **un seul message court** :

```
✅ Boost terminé — [nom du projet]

📊 Score : [avant]/50 → [après]/50 (×[facteur]) en [n] passage(s)

Ce qui a changé (les 3 à 5 plus visibles) :
- [avant → après, en une ligne]

📸 Captures avant/après : [chemin]
⚠️ Pas réussi : [étape + raison en une ligne], ou « rien »
↩️ Revenir en arrière : [chemin de la sauvegarde]
🚀 Prochain boost possible : [1 ou 2 idées]
```

Le détail complet (tous les fichiers modifiés, mesures, bugs et causes) va dans `BOOST_PLAN.md`, pas dans le message.