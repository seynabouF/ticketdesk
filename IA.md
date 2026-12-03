# Usage de l'IA

## 1. 

### Outil
Claude (Anthropic)

### Prompt
Propose une architecture CI/CD pour une petite API de tickets.

### Résumé de la réponse
L'IA propose un chemin en plusieurs étapes pour le code : vérifier le style,
lancer les tests, mettre le programme dans une "boîte" (Docker), chercher des
failles de sécurité, le mettre en ligne sur un serveur, puis le surveiller.

### Hypothèses non justifiées et mes propositions

1. **Hypothèse :** une équipe relit et valide chaque modification.
   **Pourquoi c'est discutable :** mon TP est individuel, personne ne peut
   relire mon travail.
   **Ma proposition :** demander seulement que les tests soient verts avant
   de fusionner dans main.

2. **Hypothèse :** on a un serveur et un budget pour mettre le programme en ligne.
   **Pourquoi c'est discutable :** je suis étudiant, je n'ai qu'un ordinateur
   et pas d'argent à dépenser pour un projet d'école.
   **Ma proposition :** rester sur mon ordinateur et sur GitHub, qui est
   gratuit, tant que le projet n'est pas fini.

3. **Hypothèse :** le projet est assez gros pour avoir toutes ces étapes.
   **Pourquoi c'est discutable :** TicketDesk n'a qu'une seule fonction
   et quelques tests. Il n'y a pas encore de quoi justifier autant d'outils.
   **Ma proposition :** garder pour l'instant seulement les tests automatiques,
   et ajouter les autres étapes quand le projet aura grandi.

## 2. Autres usages de l'IA pendant le TP

J'ai utilisé Claude tout au long du TP pour :
- m'expliquer le sujet sous forme de cours (zones de Git, commandes) ;
- me guider pour taper les commandes et créer les fichiers ;
- comprendre mes erreurs (installation de Python, clé SSH, `git revert`
  lancé deux fois).

Ce que j'ai vérifié moi-même : les résultats des tests, les exécutions
vertes et rouges dans l'onglet Actions, et les captures d'écran.
