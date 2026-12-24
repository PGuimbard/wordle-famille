# Wordle Famille

Wordle familial en français : un mot de 5 lettres par jour, le même pour toute la famille.

- Jouer : https://pguimbard.github.io/wordle-famille/
- Le mot change chaque jour à minuit (UTC).
- Statistiques (série, record) : stockées dans le navigateur de chaque joueur.

## Règles

- 6 essais pour trouver le mot de 5 lettres du jour.
- Vert : bonne place. Jaune : mal placée. Gris : absente.
- Clavier AZERTY, accents acceptés et normalisés.

## Proposer des mots

Ouvre mots.json et ajoute des mots de 5 lettres en majuscules, sans accents.
Le mot du jour est mots[jour % longueur de la liste] : toute la famille a le même mot le même jour.

## Mettre à jour le site

Modifie un fichier sur GitHub (bouton crayon) puis commit : le site se redéploie automatiquement.