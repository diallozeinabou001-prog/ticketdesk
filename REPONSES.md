# Réponses — TP 1

## A1
L'option `--global` applique la configuration à mon utilisateur, pour tous mes dépôts, et non à un seul projet. Git la range dans le fichier `~/.gitconfig`, dans mon dossier personnel. Pour un seul dépôt, l'option `--local` écrit dans `.git/config`, et `--system` écrit pour tous les utilisateurs de la machine dans `/etc/gitconfig`.

## B1
Le marqueur `??` signifie que le fichier n'est pas suivi : Git le voit, mais ne l'a jamais enregistré. Il se trouve seulement dans le répertoire de travail. Après `git add`, le marqueur devient `A` (added) : le fichier est dans la zone de préparation (staging), prêt à entrer dans le prochain commit. Après `git commit`, il est enregistré dans le dépôt, c'est-à-dire dans l'historique, et `git status` indique que le répertoire de travail est propre.

## B2
Le fichier `.gitignore` liste les fichiers et dossiers que Git doit ignorer : ils ne sont ni suivis, ni commités, et n'apparaissent pas dans `git status`. Cela évite d'encombrer le dépôt avec des fichiers générés (`__pycache__/`, `*.pyc`) ou propres à ma machine (`.venv/`). On y met `.env` parce que ce fichier contient habituellement des secrets (mots de passe, tokens, clés). S'il était commité puis publié sur GitHub, ces secrets deviendraient accessibles à tout le monde. En l'ignorant, il reste uniquement sur ma machine.

## C1
« Fast-forward » signifie que `main` n'avait reçu aucun nouveau commit pendant que je travaillais sur la branche : l'historique de la branche prolongeait celui de `main` en ligne droite. Git n'avait donc rien à combiner. Il a simplement avancé le pointeur de `main` jusqu'au dernier commit de la branche (`6a71aad`), sans créer de nouveau commit. Git crée un commit de fusion quand `main` et la branche ont chacune des commits que l'autre n'a pas, c'est-à-dire quand les historiques ont divergé. Ce commit a alors deux parents et réunit les deux historiques. Si les deux branches ont modifié les mêmes lignes, Git signale en plus un conflit à résoudre à la main.

## D1
Git conserve tout l'historique dans le dossier `.git` : chaque commit est une version complète du projet à un instant donné. Supprimer le fichier au commit suivant crée seulement un nouveau commit sans ce fichier. L'ancien commit existe toujours, `git log` le montre, et n'importe qui peut revenir dessus pour lire le secret. Toute personne qui clone le dépôt, ou l'a cloné avant la suppression, récupère aussi l'historique complet. Des robots parcourent d'ailleurs GitHub en permanence pour repérer des secrets. Un secret publié, même brièvement, doit être considéré comme compromis : il faut le révoquer et en générer un nouveau, car effacer le fichier ne suffit pas.

## E1
Le workflow a été déclenché par un événement `push` sur la branche `main` : c'est le `git push` qui a envoyé le commit « Ajoute le workflow CI », conformément à la section `on:` du fichier. Il s'est exécuté sur une machine virtuelle fournie par GitHub, sous Ubuntu (`runs-on: ubuntu-latest`). Il a duré 13 secondes.

## E2
La ligne `permissions: contents: read` limite le jeton que GitHub donne au workflow à la simple lecture du dépôt, ce qui suffit pour récupérer le code et lancer les tests. Avec des droits plus larges, notamment en écriture, une action externe piratée, une dépendance malveillante ou un script défaillant pourrait modifier le code, pousser des commits, publier une version ou changer les workflows eux-mêmes. C'est le principe du moindre privilège : ne donner que les droits strictement nécessaires, pour limiter les dégâts en cas de problème.

## F1
La ligne du journal qui explique l'échec est `AssertionError: 3 != 5` : le test `test_haute` attendait la valeur 5, mais la fonction `niveau_priorite("haute")` a renvoyé 3. `git revert` est préférable parce qu'un commit déjà poussé a pu être récupéré par d'autres personnes. Supprimer ce commit revient à réécrire l'historique (par exemple avec `git reset` puis un push forcé) : l'historique des autres ne correspond plus à celui du dépôt distant, ce qui provoque des conflits et peut faire perdre du travail. `git revert`, lui, ajoute un nouveau commit qui annule le précédent : l'historique n'est jamais modifié, il reste complet et lisible (l'erreur et sa correction y figurent), et il n'y a rien à forcer. C'est la méthode sûre pour annuler une modification déjà partagée.
