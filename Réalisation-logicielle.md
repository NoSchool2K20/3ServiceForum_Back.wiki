# Réalisation logicielle

## Architecture développement

Nous avons décidé d'avoir une architecture de code structurée en séparant les différentes couches de notre API afin que cela soit plus facilement maintenable lors de futurs évolutions.
De ce fait, dans le dossier nous avons ainsi plusieurs parties distinctes : 
* <ins>controller</ins> : est appelé par 'routes' et va vérifié que les paramètres donnés sont corrects. Cette couche va ensuite appeler le repository (nous n'avons pas de couche intermédiaire car nous n'avons pas juger cela nécessaire).
* entity : correspond aux éléments utilisés lors des interactions avec la bases de données. Ces éléments et en particulier les types qui y sont utilisés seront détaillés dans une section particulière.
* logger : sert à afficher sur la sortie standard de l'application des informations sur les requêtes, les flux ... Et cela grâce à BsWinston.
* rabbit_receiver : contient la partie RabbitMQ et va écouter la file QNewCourse. Lorsque un élément est inséré dans la file par un autre service, celui va être récupéré et sauvegardé en base de données (via la couche 'repository').
* repository : est le dernier maillon de notre modèle. C'est ici que vont être insérés, modifiés ou récupérés les différents éléments qu'utilise l'application dans la base de données.
* routes : va contenir toutes les routes qui peuvent être utilisées sur l'API. D'ici on va appeler la couche 'controller'.

## Typage



