# Jouons avec les palindromes

Exercice JavaScript pour détecter les palindromes et trouver des dates-palindromes.

## Description
Ce script contient plusieurs fonctions pour :
- valider une date au format `jj/mm/aaaa`,
- vérifier si une chaîne est un palindrome,
- trouver les prochaines dates qui sont des palindromes.

Fichier principal :
- `jouons_avec_les_palindromes.js`

## Comment l'exécuter
1. Installer Node.js si ce n'est pas déjà fait.
2. Depuis le dossier `jouons_avec_les_palindromes`, lancer :
   ```
   node jouons_avec_les_palindromes.js
   ```
   Le script appelle actuellement `getNextPalindromes(999999)` et affiche les dates-palindromes trouvées dans la console.

## Points d'attention / améliorations possibles
- Vérifier la robustesse de la validation de date (gestion des types, format d'entrée).
- Factoriser et documenter les fonctions (`isValidDate`, `maxDaysInMonth`, `isPalindrome`).
- Ajouter des tests unitaires et permettre de passer en argument le nombre de palindromes recherchés au lieu d'un appel en dur.
