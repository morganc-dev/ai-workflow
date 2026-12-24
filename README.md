# ai-workflow

Ce dépôt contient un workflow de développement agentique, à installer dans un projet. Il fonctionne avec plusieurs agents : Claude Code, Codex, Cursor, GitHub Copilot, OpenCode, Gemini CLI et Junie.

Le workflow suit six étapes : comprendre, spécifier, planifier, coder, relire et publier. L'agent ne passe jamais à l'étape suivante sans feu vert.

## Contenu

- `AGENTS.md` décrit les règles de l'agent et les six étapes du workflow. Il est identique dans tous les projets.
- `skills/` contient sept skills : `mc-specs`, `mc-planifier`, `mc-coder`, `mc-simplifier`, `mc-securite`, `mc-qualite` et `mc-pr`.
- `agents/mc-reviewer.md` définit le sous-agent qui relit le code.
- `doc/conventions/` contient une convention par technologie.
- `PRODUCT.md` décrit ce qu'est le projet.
- `BRAND.md` décrit le ton, le style d'écriture et l'identité visuelle du projet.
- `doc/config.md` déclare les chemins du projet : produit, marque, specs, glossaire, infrastructure et conventions.
- `llms.txt` décrit à l'agent la procédure d'installation et de mise à jour.

## Installation

Ouvre ton projet avec ton agent, puis demande-lui :

> Installe le workflow en lisant https://raw.githubusercontent.com/morganc-dev/ai-workflow/main/llms.txt

L'agent te pose alors trois séries de questions :

1. Il demande pour quels agents le projet doit fonctionner. Il copie les skills dans le dossier de chaque agent choisi.
2. Il demande les conventions à installer, d'après les technologies du projet.
3. Il propose une valeur pour chaque `<à compléter>`, d'après ce qu'il lit dans le projet.

Il aligne aussi les contrôles de qualité des conventions sur l'intégration continue du projet, quand elle existe. Il n'écrase aucun fichier existant sans ton accord. Il termine par la liste des fichiers copiés et des manques restants.

## Mise à jour

Demande à ton agent :

> Mets à jour le workflow en lisant https://raw.githubusercontent.com/morganc-dev/ai-workflow/main/llms.txt

L'agent remplace les fichiers communs : le bloc du workflow dans `AGENTS.md`, les skills et le reviewer. Il ne touche pas aux fichiers du projet. Il te montre le diff de chaque convention avant de la remplacer. Il refait la comparaison avec l'intégration continue et te présente chaque écart.
