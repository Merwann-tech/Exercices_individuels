# Guess a Number (Deviner un nombre)

Petit jeu web pour deviner un nombre entre 0 et 50.

## Fichiers importants
- `index.html` — interface (champ numérique et bouton).
- `index.css` — styles pour la page.
- `index.js` — logique du jeu (mode 1 ou 2 joueurs, génération du nombre, gestion des tentatives).
- `test.js` — copie / variante du script pour tests ou développement.

## Comment lancer
1. Ouvrir `index.html` dans un navigateur.
2. Choisir si vous jouez à deux joueurs (prompt) :
   - En 2 joueurs : le joueur 1 choisit un nombre à deviner.
   - En solo : le nombre est choisi aléatoirement.
3. Saisir une valeur dans le champ et cliquer sur « valider ». L'interface indique si le nombre est plus grand/plus petit et affiche le nombre de tentatives.

## Améliorations possibles
- Empêcher la saisie hors bornes côté UI (min/max de l'input).
- Afficher l'historique des essais.
- Corriger les petites erreurs dans l'affichage des GIFs (balises mal fermées).
- Ajouter tests unitaires et separation des responsabilités pour faciliter le test.
