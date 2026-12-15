# Usage de l'IA

## Activité de la partie G

**Outil utilisé :** Claude

**Prompt :** Propose une architecture CI/CD pour une petite API de tickets.

**Résumé de la réponse :** L'IA propose un dépôt GitHub avec Pull Requests, une CI qui lance lint, tests et couverture, la construction d'une image Docker publiée dans un registre, un scan de sécurité, un déploiement automatique en staging puis manuel en production, un hébergement managé et une supervision avec logs et alertes.

## Hypothèses non justifiées

1. **Une image Docker à construire et à publier.** L'IA suppose qu'il y a une image Docker à construire et à publier dans un registre. Ce n'est pas justifié, car TicketDesk n'est pour l'instant qu'une fonction Python testée, sans serveur ni route web : il n'y a rien à emballer. Je proposerais d'ajouter Docker plus tard, quand l'API existera vraiment.

2. **Deux environnements, staging et production.** L'IA suppose un déploiement automatique vers un environnement de staging, puis vers la production. Ce n'est pas justifié, car cela demande des serveurs, du temps de gestion et probablement un coût, alors qu'il n'y a rien à déployer. Je proposerais un seul environnement tant que le projet reste un TP, avec ma machine et GitHub Actions.

3. **Des secrets et un scan de sécurité simples à mettre en place.** L'IA cite ces outils sans dire comment les configurer, ni s'ils sont utiles pour un projet sans secret ni image. Ce n'est pas justifié ici. Je proposerais d'appliquer d'abord les bases vues dans le TP : un `.gitignore` qui exclut `.env` et aucune clé ni token dans le dépôt.

## Autres usages de l'IA pendant ce TP

J'ai utilisé Claude pour comprendre les commandes Git et les concepts du TP, et pour obtenir des propositions de réponses que j'ai relues et reformulées dans mon rapport. Claude m'a aussi aidée à identifier les hypothèses non justifiées de sa propre réponse, que j'ai ensuite sélectionnées et reformulées.
