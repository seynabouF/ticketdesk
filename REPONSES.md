# Réponses — TP 1

## A1
L'option `--global` veut dire que le réglage est valable pour tous mes projets
sur cet ordinateur, et pas seulement pour le projet ticketdesk. Git range cette
configuration dans un fichier caché qui s'appelle `.gitconfig`, dans mon dossier
personnel (chez moi : `C:\Users\hp\.gitconfig`).

## B1
Ces symboles montrent où se trouve chaque fichier :
- `??` veut dire "non suivi" : le fichier existe dans mon dossier de travail
  (le bureau), mais Git ne le connaît pas encore.
- `A` veut dire "ajouté" : après `git add`, le fichier est dans la zone de
  préparation (staging), prêt pour le prochain commit.
- Après `git commit`, le fichier est dans l'historique (le dépôt) et
  `git status` dit "working tree clean".

## B2
Le fichier `.gitignore` est une liste de fichiers que Git doit ignorer, donc ne
jamais ajouter aux commits. On y met `.env` parce que ce fichier contient des
secrets (mots de passe, tokens). Si un secret entre dans un commit puis est
envoyé sur GitHub, il reste dans l'historique.

## C1
"Fast-forward" veut dire que `main` n'avait pas changé pendant que je travaillais
sur ma branche. Git a juste avancé `main` jusqu'au dernier commit de la branche,
sans créer de nouveau commit. Git aurait créé un commit de fusion si `main` avait
reçu d'autres commits entre-temps, parce que les deux chemins auraient été
différents.

## D1
Un commit est une sauvegarde définitive. Si je supprime le fichier au commit
suivant, l'ancienne version reste dans l'historique et n'importe qui peut la
retrouver. Un secret publié doit donc être considéré comme volé, et il faut le
changer.

## E1
Le robot a été lancé par un `push` sur la branche `main` (ligne `on:` du fichier
ci.yml). Il s'est exécuté sur `ubuntu-latest`, un ordinateur Ubuntu prêté par
GitHub. Il a duré 7 secondes.

## E2
`permissions: contents: read` donne au robot le droit de lire le code seulement.
C'est le principe de donner le minimum de droits. Avec des droits plus larges,
un robot mal écrit ou piraté pourrait modifier mon dépôt.

## F1
La ligne qui explique l'échec est : `AssertionError: 3 != 5`. La fonction
renvoyait 3, mais le test attendait 5.

`git revert` est préférable parce qu'il ajoute un nouveau commit qui annule le
précédent, sans effacer l'historique. Un commit déjà envoyé a peut-être été
téléchargé par d'autres personnes, et le supprimer rendrait leur version
différente de la mienne.
