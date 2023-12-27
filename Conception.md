# Conception de l'API

Le système de réservation est conçu à l'aide de créneaux de réservation. Ces créneaux sont calculés en fonction du nombre d'heures d'ouverture dans la journée et de la durée d'une session.

Dans notre cas, avec des heures d'ouverture de 10h à 22h, cela équivaut à 720 minutes d'ouverture pour des séances de 45 minutes. Ainsi, nous disposons de 16 séances réservables par jour.

> [Retour à l'accueil](https://github.com/prevostclementDev/api.mybad.fr/wiki)

## Sommaire :
<hr>

- [Structure du projet avec express.js](#structure-du-projet-avec-expressjs)
- [Dictionnaire des données]()
- [Endpoint & information supplémentaire]()
- [Modèle conceptuel des données MCD]()

## Structure du projet avec express.js

### controllers
Le dossier "controllers" contient les routeurs du projet. Cela permet de découper le projet en plusieurs petits routeurs.

### Filters
Le dossier "filter" contient les filtres que l'on souhaite appliquer sur nos routes, dans notre cas, l'authentification.

### models
Le dossier "models" contient les objets/models permettant de relier nos entités de base de données à notre code.

### routes
Le dossier "routes" contient un fichier permettant d'enregistrer toutes nos routes dans un seul routeur.

### services
Le dossier "services" contient tout le code nécessaire au fonctionnement de notre API. Notamment, le fichier "helper.js" qui regroupe les fonctions "métier" de l'API.



> [Retour à l'accueil](https://github.com/prevostclementDev/api.mybad.fr/wiki)