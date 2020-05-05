Welcome to the 3ServiceForum_Back wiki!

## Bilan Projet

## Qualité du projet

### Gestion de projet
(pilotage, gestion des risques, ...)
Participation aux réunions hebdomadaires pour parler de l'avancement du projet, des différents points bloquants et des besoins potentielles.
 


### Réalisation logicielle
(typage, tests unitaires, tests de propriété, sketchbook, ...)

### Intégration
(tests d'intégration, documentations d'API, documentation d'intégration de composants, ...)

### Exploitation
(CI/CD, PaaS, environnement immutables, tests, ...)

L'historique du CI : Nous avons tout d'abord voulu utiliser TravisCI une solution OpenSource est plébiscité par le client avec un CD sur Heroku.
Cependant après plusieurs semaines de configuration et d'installation de  Travis puis d'Heroku, ce duo ne fonctionnait toujours pas. Le build sur Travis fonctionne correctement, l'intégration sur Heroku se déroule correctement mais l'application se stoppe au bout d'une minute.

La solution pour le CI : Nous avons fait le choix de passer par CircleCI. Nous avons choisi CircleCI car nous ne connaissions pas cette solution et nous voulions apprendre un nouvel outil. De plus CircleCI s'inscrit très bien avec l'outil CleverCloud en tant que CD.

Nous avons défini dans CircleCI le workflow suivant : 
* build : Qui va builder le projet et vérifier qu'il ne comporte pas d'erreur.
* newman-collection-test : Cette commande va exécuter les tests Postman que nous avons défini. Le prérequis pour exécuter la commande est la bonne exécution de la commande build. 
* deploy : Cette commande va déployer l'application sur CleverCloud. Le prérequis pour exécuter la commande est la bonne exécution de la commande newman-collection-test.   