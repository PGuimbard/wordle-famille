# Wordle Famille

Wordle familial en français : un mot de 5 lettres par jour, le même pour toute la famille.

- Jouer : https://pguimbard.github.io/wordle-famille/
- Classement global : chaque partie met à jour scores.json dans ce dépôt via l'API GitHub.

## Configuration (famille.json)

- "joueurs" : liste des prénoms.
- "email" : adresse qui reçoit les propositions de mots.
- "repo" : dépôt utilisé comme base de données.
- "token" : fine-grained token GitHub, restreint à CE dépôt, permission Contents: Read and write uniquement. Il est public par conception : la portée minimale est la protection.

## Proposer un mot

Bouton "Proposer un mot" : vérifie contre le dictionnaire ODS, puis ouvre un email prérempli. Ajoute ensuite le mot à mots.json.

## Créer le token

1. https://github.com/settings/personal-access-tokens/new
2. Repository access : Only select repositories > wordle-famille
3. Permissions : Contents > Read and write. Rien d'autre.
4. Copier le token dans le champ "token" de famille.json.