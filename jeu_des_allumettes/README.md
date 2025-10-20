# Jeu des allumettes

Version JavaScript d'un petit jeu d'allumettes utilisant des prompts / alerts.

## Contenu
- `index.html` — page minimale qui charge le script.
- `script.js` — logique du jeu :
  - nombre initial d'allumettes : 50
  - choix entre partie solo (bot) ou multijoueur (prompt)
  - chaque joueur peut retirer entre 1 et 6 allumettes

## Comment jouer
1. Ouvrir `index.html` dans un navigateur (double‑clic ou serveur local).
2. Le jeu utilise des boîtes de dialogue (`confirm`, `prompt`, `alert`) pour interagir.
3. Suivre les instructions à l'écran pour retirer des allumettes. Le joueur qui retire la dernière gagne.

## Améliorations possibles
- Remplacer les prompts/alerts par une interface HTML interactive.
- Ajouter validation plus claire des entrées et affichage du tour en cours.
- Ajouter tests et règles configurables (nombre initial, max retiré).
