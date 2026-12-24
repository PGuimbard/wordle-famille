# Wordle Famille

Wordle familial en français : un mot de 5 lettres par jour, le même pour toute la famille.

- Jouer : https://pguimbard.github.io/wordle-famille/
- Le mot change chaque jour à minuit (UTC).
- Chaque joueur choisit son prénom au démarrage (liste dans famille.json).
- Statistiques et classement enregistrés dans le navigateur (appareil partagé recommandé).
- Les essais sont validés contre le dictionnaire officiel ODS (chargé depuis wordle-fr, open source).

## Configuration

- famille.json : liste des joueurs et adresse email pour les propositions de mots.
- mots.json : les mots du jour (5 lettres, majuscules, sans accents).

## Proposer un mot

Bouton "Proposer un mot" : vérifie que le mot existe, puis l'envoie par email pour l'ajouter à mots.json.

## Mettre à jour le site

Modifie un fichier sur GitHub (bouton crayon) puis commit : le site se redéploie automatiquement.