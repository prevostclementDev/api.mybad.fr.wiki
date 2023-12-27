# Conception de l'API

Le système de réservation est conçu à l'aide de créneaux de réservation. Ces créneaux sont calculés en fonction du nombre d'heures d'ouverture dans la journée et de la durée d'une session.

Dans notre cas, avec des heures d'ouverture de 10h à 22h, cela équivaut à 720 minutes d'ouverture pour des séances de 45 minutes. Ainsi, nous disposons de 16 séances réservables par jour.

> [Retour à l'accueil](https://github.com/prevostclementDev/api.mybad.fr/wiki)

## Sommaire :
<hr>

- [Structure du projet avec express.js](#structure-du-projet-avec-expressjs)
- [Dictionnaire des données](#dictionnaire-des-données)
- [Endpoint & information supplémentaire]()
- [Modèle conceptuel des données MCD]()

## Structure du projet avec express.js
<hr>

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

## Dictionnaire des données
<hr>

### Terrain de badminton : 
[tableName="badminton_courts"]
- id [ TINYINT ]
- name [ varchar(1) ]

### Reservation : 
[tableName="badminton_reservations"]
- id [MEDIUMINT]
- id_court [ TINYINT ] 
- slots [ TINYINT ]
- date [ TIMESTAMP ]
- id_user [MEDIUMINT]
- created_at [ TIMESTAMP ]
- deleted_at [ TIMESTAMP ]

### Terrain badminton indisponibilite : 
[tableName="badminton_court_unavailability"]
- id [MEDIUMINT]
- id_court [ TINYINT ]
- start_date_unavailability [ TIMESTAMP ]
- end_date_unavailability [ TIMESTAMP ]
- created_at [ TIMESTAMP ]
- deleted_at [ TIMESTAMP ]

### Horaire : 
[tableName="badminton_hourly"]
- id  [MEDIUMINT]
- day [ TIMESTAMP ] 
- openTime [ ?time ]
- closeTime [ ?time ]

### Options : 
[tableName="badminton_options"]
- id  [MEDIUMINT]
- opt_key : [varchar(255)]
- opt_value : [ TEXT ]

### User : 
[tableName="badminton_users"]
- id [ MEDIUMINT ]
- pseudo [varchar(255)]
- mdp [varchar(500)]
- type [ IN('user','admin') ]
- created_at [ TIMESTAMP ]
- deleted_at [ TIMESTAMP ]


> [Retour à l'accueil](https://github.com/prevostclementDev/api.mybad.fr/wiki)