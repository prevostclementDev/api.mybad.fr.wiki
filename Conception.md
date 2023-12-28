# Conception de l'API

Le système de réservation est conçu à l'aide de créneaux de réservation. Ces créneaux sont calculés en fonction du nombre d'heures d'ouverture dans la journée et de la durée d'une session.

Dans notre cas, avec des heures d'ouverture de 10h à 22h, cela équivaut à 720 minutes d'ouverture pour des séances de 45 minutes. Ainsi, nous disposons de 16 séances réservables par jour.

Le système d'authentification est assez simple : on crée un compte via /auth/create-account, puis on se connecte via /auth/login, ce qui permet de récupérer un jeton utilisable pendant 1 heure.

<br>

> [Retour à l'accueil](https://github.com/prevostclementDev/api.mybad.fr/wiki)

<br>

## Sommaire
***

- [Structure du projet avec express.js](#structure-du-projet-avec-expressjs)
- [Dictionnaire des données](#dictionnaire-des-données)
- [Endpoint & information supplémentaire](#api-endpoints)
- [Modèle conceptuel des données MCD](#modèle-conceptuel-des-données-mcd)

<br>


## Structure du projet avec express.js
***

<br>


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

Nous avons comme services : 
 
- **db.js** : contient la connexion par default à la base de donnée
- **helper.js** : contient toutes les fonctions utiles au système de réservation
- **response/CustomError.js** : contient une class permettant de renvoyer des erreurs génériques au format HAL.
- **response/hal.js** : contient une class permettant de renvoyer des informations au format HAL.

<br>
<br>

## Dictionnaire des données
***
<br>

### Terrain de badminton :

Contient tous les terrains de badminton

> [tableName="badminton_courts"]
>> - id [ TINYINT ]
>> - name [ varchar(1) ]

### Reservation :

Contient toutes les réservations

> [tableName="badminton_reservations"]
>> - id [MEDIUMINT]
>> - id_court [ TINYINT ]
>> - slots [ TINYINT ]
>> - date [ TIMESTAMP ]
>> - id_user [MEDIUMINT]
>> - created_at [ TIMESTAMP ]
>> - deleted_at [ TIMESTAMP ]

### Terrain badminton indisponibilite :

Contient toutes les dates d'indisponibilité (les indisponibilités fonctionnent par jour et non pas par heure).

> [tableName="badminton_court_unavailability"]
>> - id [MEDIUMINT]
>> - id_court [ TINYINT ]
>> - start_date_unavailability [ TIMESTAMP ]
>> - end_date_unavailability [ TIMESTAMP ]
>> - created_at [ TIMESTAMP ]
>> - deleted_at [ TIMESTAMP ]

### Horaire :

Contient l'horaire d'ouverture et de fermeture de chaque jour.

> [tableName="badminton_hourly"]
>>- id  [MEDIUMINT]
>>- day [ TIMESTAMP ]
>>- openTime [ ?time ]
>>- closeTime [ ?time ]

### Options :

Contient toutes les options utiles pour le programme. Nous l'utilisons essentiellement pour la durée en minute d'une session

>[tableName="badminton_options"]
>>- id  [MEDIUMINT]
>>- opt_key : [varchar(255)]
>>- opt_value : [ TEXT ]

### User :

Contient tous les utilisateurs, administrateurs comme utilisateurs lambda

>[tableName="badminton_users"]
>>- id [ MEDIUMINT ]
>>- pseudo [varchar(255)]
>>- mdp [varchar(500)]
>>- type [ IN('user','admin') ]
>>- created_at [ TIMESTAMP ]
>>- deleted_at [ TIMESTAMP ]

## API endpoints
***
<br>


### badminton court
***
<br>


#### Tous les terrains de badminton
> Information publique, aucune authentification nécessaire. <br>


```http request
curl --request GET \
--url http://localhost:5001/badminton-court \
--header 'content-type: application/x-www-form-urlencoded' \
--data =
```

#### Information d'un terrain de badminton
> Information publique, aucune authentification nécessaire. <br>

Cette URL donne accès au créneau réservable pour le terrain choisi. On y retrouve l'heure de début et l'heure de fin, ou bien 'null/false' si le terrain n'est pas disponible à certains créneaux.

Par défaut, le système renvoie les créneaux à partir de la date actuelle jusqu'à +5 jours. On peut contrôler cela en utilisant les filtres (veillez à ne pas mettre des dates trop éloignées, car la requête risque d'être très lourde).

```http request
curl --request GET \
--url http://localhost:5001/badminton-court/{id_court} \
--header 'content-type: application/x-www-form-urlencoded' \
--data =
```

<br>

##### Filtre :
- ?start_date_slot=2023-12-30
- ?end_date_slot=2023-12-31

<br>

### badminton court reservation
***
<br>


#### Toutes les reservations

> Information privé authentification obligatoire

```http request
curl --request GET \
--url http://localhost:5001/badminton-court/reservations \
--header 'Authorization: Bearer {token}' \
--header 'content-type: application/x-www-form-urlencoded' \
--data =
```

#### Toutes les reservations par terrains
> Information privé authentification obligatoire

```http request
curl --request GET \
--url http://localhost:5001/badminton-court/{id_court}/reservations \
--header 'Authorization: Bearer {token}' \
--header 'content-type: application/x-www-form-urlencoded' \
--data =
```

#### Information d'une reservation
> Information privé authentification obligatoire

```http request
curl --request GET \
--url http://localhost:5001/badminton-court/{id_court}/reservations/{id_reservation} \
--header 'Authorization: Bearer {token}' \
--header 'content-type: application/x-www-form-urlencoded' \
--data =
```

#### Créer une reservation

> Information privé authentification obligatoire

```http request
curl --request POST \
--url http://localhost:5001/badminton-court/{id_court}/reservations \
--header 'Authorization: Bearer {token}' \
--header 'content-type: application/x-www-form-urlencoded' \
--data day=2023-12-27 \
--data slot=4
```

#### Annuler une reservation

> Information privé authentification obligatoire

```http request
curl --request DELETE \
--url http://localhost:5001/badminton-court/{id_court}/reservations/{id_reservation} \
--header 'Authorization: Bearer {token}' \
--header 'content-type: application/x-www-form-urlencoded' \
--data =
```


### badminton court unavailability
***
<br>


> Uniquement pour les administrateurs

#### Toutes les indisponibilités

```http request
curl --request GET \
--url http://localhost:5001/badminton-court/unavailability \
--header 'Authorization: Bearer {token}' \
--header 'content-type: application/x-www-form-urlencoded' \
--data =
```


#### Toutes les indisponibilités par terrain

```http request
curl --request GET \
--url http://localhost:5001/badminton-court/{id_court}/unavailability \
--header 'Authorization: Bearer {token}' \
--header 'content-type: application/x-www-form-urlencoded' \
--data =
```

#### Ajouter une indisponibilité
```http request
curl --request POST \
--url http://localhost:5001/badminton-court/{id_court}/unavailability \
--header 'Authorization: Bearer {token}' \
--header 'content-type: application/x-www-form-urlencoded' \
--data start_date=2023-12-30 \
--data end_date=2023-12-30
```

#### Supprimer une indisponibilité
```http request
    curl --request DELETE \
    --url http://localhost:5001/badminton-court/{id_court}/unavailability/{id_unavailability} \
    --header 'Authorization: Bearer {token}' \
    --header 'content-type: application/x-www-form-urlencoded' \
    --data =
```


### Authentification
<hr>
<br>


#### Se connecter (récupération de token)
```http request
curl --request POST \
--url http://localhost:5001/auth/login \
--header 'content-type: application/x-www-form-urlencoded' \
--data userName={user_name} \
--data userPassword={password}
```

#### Créer un compte
```http request
curl --request POST \
--url http://localhost:5001/auth/create-account \
--header 'content-type: application/x-www-form-urlencoded' \
--data userName={user_name} \
--data userPassword={password}
```

<br>
<br>



### Modèle conceptuel des données MCD

***

![Voir l'url sur https://clementprevost.fr/uploads/img/mcd.png ](https://clementprevost.fr/uploads/img/mcd.png)

<br>


> [Retour à l'accueil](https://github.com/prevostclementDev/api.mybad.fr/wiki)