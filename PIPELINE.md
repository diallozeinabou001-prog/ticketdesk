# Pipeline TicketDesk

## Schéma annoté

    1. Mon poste (WSL) : git add et git commit        (manuel)
              |
    2. Mon poste (WSL) : git push                     (manuel)
              |
    3. GitHub : le code arrive sur la branche main
              |
    4. GitHub Actions : se déclenche tout seul
                        - télécharge le code
                        - installe Python 3.13
                        - lance les tests
              |
          vert = tout va bien / rouge = problème
              |
    5. (futur) build d'une image, scan de sécurité,
               déploiement, supervision

Aujourd'hui, le pipeline s'arrête à l'étape 4.

## Tableau des étapes

| Étape | Automatisée aujourd'hui ? | Outil ou séance où on l'ajoutera |
|---|---|---|
| Commit et push | Non, je les lance à la main (mais le push déclenche la suite) | Hooks Git (pre-commit) |
| Lint (style, syntaxe) | Non | ruff ou flake8 dans la CI, séance à confirmer |
| Tests unitaires | Oui, GitHub Actions lance unittest à chaque push | Déjà en place dans ce TP |
| Build d'une image | Non | Docker, séance à confirmer |
| Scan de sécurité | Non | Trivy ou pip-audit, séance à confirmer |
| Déploiement staging / prod | Non | Livraison et déploiement continus, séance à confirmer |
| Supervision | Non | Outil de monitoring, séance à confirmer |
