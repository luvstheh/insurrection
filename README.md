<picture>
<source media="(prefers-reduced-motion: reduce)" srcset="img/insurrection.jpg">
<source type="image/avif" srcset="img/insurrection.avif">
<img src="img/insurrection.webp" width="100%" alt="Des pavés se soulèvent, forment cinq colonnes (impact visuel, ressenti, contenu, finition, technique), puis un A cerclé">
</picture>

# Insurrection

Un skill pour agents IA qui améliore un projet existant en un seul lancement : jeu, présentation, code ou document.

1. L'agent note le projet sur 5 axes, avec des mesures.
2. Il sauvegarde, puis répartit le travail entre des experts : physique, graphismes, 3D, textures, illustrations.
3. Un dernier expert vérifie le résultat. Si la cible n'est pas atteinte, un nouveau passage repart.

## Installer

Copier `skills/insurrection` dans le dossier de skills de l'agent. Pour Claude Code : `~/.claude/skills/`.

Puis demander : « Revoyons les effets lumières. »

L'agent modifie beaucoup de fichiers : à lancer sur un projet sauvegardé ou connexion ssh.

En fonction des méthodes agentiques de chacun, vous pouvez y ajouter des skills comme "ponytail" et a contrario "superpoweslab".

## Crédits

Les guides des experts viennent de projets open source, renommés `GUIDE.md` :

- [EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills), MIT
- [majidmanzarpour/blender-game-skills](https://github.com/majidmanzarpour/blender-game-skills), MIT
- [HermeticOrmus/claude-code-game-development](https://github.com/HermeticOrmus/claude-code-game-development), MIT
- [gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills), Apache 2.0
- [Randroids-Dojo/Godot-Claude-Skills](https://github.com/Randroids-Dojo/Godot-Claude-Skills), MIT

Chaque expert garde ses licences d'origine dans `LICENSES/` et la liste de ses sources dans `SOURCES.md`.

## Licence

[MIT](LICENSE) pour le reste.
