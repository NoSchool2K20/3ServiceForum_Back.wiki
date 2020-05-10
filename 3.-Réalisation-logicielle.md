# Réalisation logicielle

## Architecture développement

Nous avons décidé d'avoir une architecture de code structurée en séparant les différentes couches de notre API afin que cela soit plus facilement maintenable lors de futurs évolutions.
De ce fait, dans le dossier nous avons ainsi plusieurs parties distinctes : 
* <ins>controller</ins> : est appelé par 'routes' et va vérifié que les paramètres donnés sont corrects. Cette couche va ensuite appeler le repository (nous n'avons pas de couche intermédiaire car nous n'avons pas juger cela nécessaire au vu de la complexité des algorithmes utilisés).
* <ins>entity</ins> : correspond aux éléments utilisés lors des interactions avec la bases de données. Ces éléments et en particulier les types qui y sont utilisés seront détaillés dans une section particulière.
* <ins>logger</ins> : sert à afficher sur la sortie standard de l'application des informations sur les requêtes, les flux ... Et cela grâce à BsWinston.
* <ins>rabbit_receiver</ins> : contient la partie RabbitMQ et va écouter la file QNewCourse. Lorsque un élément est inséré dans la file par un autre service, celui va être récupéré et sauvegardé en base de données (via la couche 'repository').
* <ins>repository</ins> : est le dernier maillon de notre modèle. C'est ici que vont être insérés, modifiés ou récupérés les différents éléments qu'utilise l'application dans la base de données.
* <ins>routes</ins> : va contenir toutes les routes qui peuvent être utilisées sur l'API. D'ici on va appeler la couche 'controller'.

## Typage

Pour développer cette application, nous avons créer plusieurs types et modules afin de couvrir tous nos besoins.

1. Concernant les messages nous avons créer trois types différents en fonction de l'état du message. 
* Le premier sert lorsque le front crée un message. En effet, comme il n'est pas nécessaire de fournir tous les champs lors de l'insertion de données (certains sont auto-générés et d'autres sont calculés), on utilise ce type avec les champs nécessaires.
* Le second sert lors de la récupération des messages dans la base de données puisqu'il y a tous les champs dont le front à besoin à l'affichage. 
* A cause de la complexité de la requête SQL pour récupérer les messages d'un cours, nous avons dû la faire manuellement. Cependant, cela implique que son résultat ne soit pas automatiquement traité par la dépendance Knex. Afin de pouvoir récupérer les différents messages contenus dans la réponse, nous avons dû créer un troisième type de message. Ce dernier permet de parser la réponse SQL et d'extraire la liste des messages qui seront ensuite transformés dans le format qui sera envoyé au front grâce au type précédant.

2. Le seconde type est celui qui permet de prendre en charge les likes. Contrairement au message, il n'y a pas de déclinaison en différents types puisqu'il y a autant de champs utilisés pour l'insertion et la suppression des likes. 

3. Le dernier type est celui des channels. Sur le même modèle que celui des likes, il ne se décline qu'en un seul type puisqu'il n'y pas presque pas de différence entre l'insertion qui provient de la file RabbitMQ et la récupération utilisé par le front.
