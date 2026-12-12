Projet DevOps S1 — Mini-charte de collaboration

1\. Présentation du projet



Nom du projet : devops-s1-zouley-mamouda-mahaman



Ce projet est réalisé dans le cadre du cours DevOps, semaine 1, dans le but de mettre en pratique les principes fondamentaux de la collaboration avec Git.



Il consiste à élaborer une mini-charte de collaboration définissant les bonnes pratiques de gestion des versions, de travail en équipe, de revue de code et d'intégration des modifications.



2\. Objectifs du projet

Comprendre le fonctionnement d'un dépôt Git.

Utiliser une branche principale et une branche de fonctionnalité.

Réaliser des commits atomiques avec des messages explicites.

Publier les modifications vers un dépôt distant.

Effectuer une revue avant la fusion des changements.

Vérifier le résultat à travers un nouveau clonage.

3\. Prérequis



Pour utiliser ce projet, les outils suivants sont nécessaires :



Windows 10 ou Windows 11.

Git version 2.52.0 ou supérieure.

Git Bash.

Un éditeur de texte (Visual Studio Code ou Bloc-notes).

Un compte GitHub si un dépôt distant est utilisé.

4\. Structure du projet

text

devops-s1-zouley-mamouda-mahaman/

├── README.md

├── docs/

│   ├── charte-collaboration.md

│   └── retour-experience.md

└── preuves/

&#x20;   ├── 01-historique.png

&#x20;   ├── 02-branche-et-distant.png

&#x20;   └── 03-clone-verification.png



5\. Commandes de démarrage



Cloner le dépôt :



bash

git clone URL\_DU\_DEPOT





Accéder au projet :



bash

cd devops-s1-zouley-mamouda-mahaman





Vérifier l'état du dépôt :



bash

git status





Consulter l'historique :



bash

git log --oneline --graph --all --decorate



6\. Organisation des branches

main : branche principale contenant les versions validées du projet.

feature/charte-collaboration : branche dédiée à la réalisation de la charte de collaboration.

7\. Contributeurs

Zouley Mamouda Mahaman — Auteur du projet.

8\. Méthodologie de travail



Le projet suit un workflow Git collaboratif reposant sur les étapes suivantes :



Création d'une branche de fonctionnalité.

Réalisation des modifications.

Création de commits explicites.

Revue des modifications.

Fusion dans la branche principale.

Vérification du dépôt après clonage.

9\. Conclusion



Ce projet permet de mettre en application les bonnes pratiques DevOps en privilégiant la collaboration, la traçabilité des modifications, la qualité du travail et l'amélioration continue.

