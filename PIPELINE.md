# Pipeline de TicketDesk

## Schéma annoté

```
 MON ORDINATEUR              GITHUB                     GITHUB ACTIONS
 --------------              ------                     --------------
 1. J'écris le code
    et les tests
 2. git commit
    (sauvegarde)
 3. git push  ------------>  4. Le code arrive
    (envoi)                      sur la branche main --> 5. Le robot démarre
                                                         6. Il lance les tests
                                                            (unittest)
                                                              |
                                                  vert = tout est bon
                                                  rouge = le code est refusé
```

Annotations :
- Étapes 1 à 3 : manuelles, je les fais moi-même.
- Étapes 4 à 6 : automatiques, le robot de GitHub s'en occupe.
- Aujourd'hui, le chemin s'arrête aux tests.
- Étapes futures : lint, build d'une image, scan de sécurité,
  déploiement, supervision.

## Tableau

| Étape | Automatisée aujourd'hui ? | Outil ou séance où on l'ajoutera |
|---|---|---|
| Commit et push | Non, je les fais à la main | Reste manuel (c'est moi qui décide quand sauvegarder) |
| Lint (style, syntaxe) | Non | Un outil comme flake8 ou ruff, séance pas encore vue |
| Tests unitaires | Oui | Déjà fait : GitHub Actions + unittest |
| Build d'une image | Non | Docker, séance pas encore vue |
| Scan de sécurité | Non | Un outil comme Trivy, séance pas encore vue |
| Déploiement staging / prod | Non | GitHub Actions + un serveur, séance pas encore vue |
| Supervision | Non | Un outil comme Prometheus et Grafana, séance pas encore vue |
