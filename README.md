

Au cours de ces exercices, j’ai réalisé trois projets distincts :
 Exercice 1 – Premiers pas avec Git
Cet exercice m’a permis de découvrir les commandes de base : création d’un dépôt, ajout de fichiers, commit et push vers GitHub.

J’ai compris comment suivre les changements dans l’historique et garder un projet bien versionné.  >  C’était la première étape vers la compréhension du fonctionnement de Git.

  Exercice 2 – Gestion des branches et Pull Requests 
J’ai appris à travailler sur une branche séparée (`myself`), y apporter des modifications, puis créer une pull request pour fusionner avec la branche principale (`main`). 
Cette étape m’a fait comprendre l’importance des branches pour travailler en équipe sans casser le code principal. 
> J’ai aussi découvert l’outil GitHub CLI (`gh`) pour créer directement mes pull requests depuis le terminal.

 Exercice 3 – Gestion et résolution de conflits 
Le dernier exercice m’a confronté à une situation de conflit entre deux branches. 
J’ai appris à identifier le conflit, l’ouvrir dans un éditeur, analyser les différences et résoudre manuellement le problème avant de valider le merge. 
>  C’est à ce moment que j’ai réellement compris comment Git protège l’intégrité du projet et garde un historique clair de toutes les modifications.


À travers ces exercices, j’ai développé plusieurs compétences clés :
- Utilisation des commandes Git fondamentales (`clone`, `add`, `commit`, `push`, `pull`, `merge`, `branch`).
- Création et gestion des branches pour isoler et tester des fonctionnalités.
- Gestion de collaboration avec les pull requests et merges.
- Résolution de conflits et compréhension du fonctionnement interne de Git.
- Utilisation du terminal et de GitHub CLI pour travailler efficacement.

 Exemples de commandes utilisées


# Initialiser ou cloner un dépôt
gh repo create git-learning-1 --public --clone
git clone <url_du_repo>

# Suivre et valider les changements
git add .
git commit -m "Message du commit"
git push origin main

# Créer et basculer sur une nouvelle branche
git checkout -b new-feature

# Fusionner une branche dans la branche principale
git merge new-feature

# Créer une pull request depuis le terminal
gh pr create --base main --head new-feature --title "Ajout de la fonctionnalité" --body "Description de la mise à jour"



