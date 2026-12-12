Charte de collaboration DevOps

1\. Introduction



Cette charte définit les règles et les bonnes pratiques de collaboration adoptées dans le cadre du projet DevOps S1.

Elle vise à garantir une organisation efficace du travail, une bonne communication entre les contributeurs, une gestion rigoureuse des versions et une amélioration continue de la qualité du projet.



2\. Convention de nommage des branches



Pour faciliter l'identification des modifications, les branches doivent respecter une convention de nommage claire.

Les conventions retenues sont :

main : branche principale contenant les versions stables et validées du projet.

feature/nom-fonctionnalite : branche destinée au développement d'une nouvelle fonctionnalité.

fix/nom-correction : branche destinée à la correction d'une anomalie.

docs/nom-document : branche destinée à la modification de la documentation.

Chaque branche doit avoir un nom court, explicite et écrit en minuscules.



3\. Règles de commits



Les commits doivent être atomiques, c'est-à-dire qu'ils doivent correspondre à une modification précise et cohérente.

Les règles suivantes doivent être respectées :

Un commit doit représenter une seule intention de modification.

Le message doit être court, explicite et compréhensible.

Les messages doivent commencer par un verbe d'action.

Les modifications doivent être vérifiées avant leur validation.



Exemples de messages :

Ajouter le README du projet

Créer la charte de collaboration

Documenter les règles de revue

4\. Critères de revue des modifications



Avant toute fusion dans la branche principale, les modifications doivent être examinées.

Les critères de revue sont :

Vérifier que les fichiers modifiés correspondent à l'objectif annoncé.

Vérifier la qualité et la lisibilité de la documentation.

Vérifier l'absence de fichiers inutiles ou sensibles.

Vérifier que les modifications ne suppriment pas accidentellement des éléments existants.

S'assurer que les messages de commits sont explicites.

La fusion ne doit être réalisée qu'après validation de la revue.



5\. Traitement des conflits



Un conflit Git peut apparaître lorsque plusieurs modifications incompatibles concernent une même partie d'un fichier.

La méthode de résolution adoptée est la suivante :

Identifier les fichiers concernés par le conflit.

Examiner les différentes modifications proposées.

Échanger avec les contributeurs concernés si nécessaire.

Choisir et intégrer le contenu cohérent.

Supprimer les marqueurs de conflit.

Vérifier le fichier corrigé.

Ajouter le fichier résolu avec git add.

Finaliser l'opération de fusion ou de rebase.

Aucun conflit ne doit être résolu sans vérifier le contenu final.



6\. Definition of Done (DoD)



Une tâche est considérée comme terminée lorsque les conditions suivantes sont réunies :

Le travail demandé est réalisé conformément aux objectifs.

Les fichiers sont correctement organisés.

Les modifications sont enregistrées dans des commits explicites.

La revue des modifications est effectuée.

Les changements sont intégrés dans la branche main.

Le dépôt distant est synchronisé.

Les fichiers et l'historique sont vérifiés après clonage.

Les preuves nécessaires sont disponibles.

7\. Communication et collaboration



Les contributeurs doivent communiquer clairement sur les modifications réalisées, signaler les difficultés rencontrées et partager les informations utiles.

La collaboration repose sur le respect mutuel, la transparence, le partage des connaissances et le feedback constructif.



8\. Amélioration continue



À chaque étape, les pratiques de travail doivent être évaluées afin d'identifier les difficultés et les possibilités d'amélioration.

L'objectif est de réduire les erreurs, faciliter la collaboration, améliorer la qualité des livrables et accélérer les retours.



9\. Conclusion



Cette charte constitue un cadre de référence pour organiser le travail collaboratif du projet DevOps S1.

Son application favorise la traçabilité, la qualité, la responsabilisation des contributeurs et l'amélioration continue. 10. Suivi et traçabilité des modifications

Afin de garantir la transparence du travail réalisé, chaque modification doit être traçable dans l'historique Git.

Les pratiques suivantes sont retenues :

Chaque contributeur travaille sur une branche adaptée à la modification.

Les commits doivent être réalisés régulièrement.

Les messages de commits doivent permettre de comprendre rapidement les changements.

Les branches de fonctionnalité doivent être publiées sur le dépôt distant.

Toute modification doit être examinée avant son intégration dans main.


11. Gestion de la qualité et des responsabilités

Chaque contributeur est responsable de la qualité des modifications qu'il propose.

Il doit notamment :

Vérifier les fichiers avant leur publication.

Respecter les conventions définies dans cette charte.

Éviter les doublons et les fichiers inutiles.

Signaler rapidement les difficultés rencontrées.

Participer activement à l'amélioration continue du projet.


12. Validation de la charte

Cette charte constitue une référence commune pour organiser les activités du projet DevOps S1.

Elle peut être améliorée en fonction des retours des contributeurs et des difficultés observées pendant le travail collaboratif.

