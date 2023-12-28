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

```json
{
  "_links": {
    "self": {
      "href": "/badminton-court",
      "templated": false,
      "deprecation": false
    },
    "get-one-court": {
      "href": "/badminton-court/{id_court}?start_date_slot=2023-12-30&?end_date_slot=2023-12-31",
      "templated": true,
      "deprecation": false
    }
  },
  "_embedded": {
    "badmintonCourts": [
      {
        "name": "A",
        "id": 1
      }, etc ...
    ]
  },
  "count": 4
}
```

<br>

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

```json
{
  "_links": {
    "self": {
      "href": "/badminton-court/{id_court}?start_date_slot=2023-12-30&?end_date_slot=2023-12-31",
      "templated": true,
      "deprecation": false
    },
    "create-reservation": {
      "href": "/badminton-court/{id_court}/reservations",
      "templated": true,
      "deprecation": false
    },
    "get-auth-token": {
      "href": "/auth/login",
      "templated": false,
      "deprecation": false
    }
  },
  "_embedded": {
    "court": {
      "name": "B",
      "id": 2
    },
    "slots": [
      {
        "slotDay": "2023-12-28T21:00:00.278Z",
        "slots": [
          null,
          {
            "slot_id": 2,
            "timeStart": "28/12/2023 10:45:00",
            "timeEnd": "28/12/2023 11:30:00"
          },
          null, etc...
        ]
      }, etc...
    ]
  }
}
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

```json
{
  "_links": {
    "self": {
      "href": "/badminton-court/reservations",
      "templated": false,
      "deprecation": false
    },
    "get-all-reservations-by-court": {
      "href": "/badminton-court/{id_court}/reservations",
      "templated": true,
      "deprecation": false
    },
    "get-one-court": {
      "href": "/badminton-court/{id_court}?start_date_slot=2023-12-30&?end_date_slot=2023-12-31",
      "templated": true,
      "deprecation": false
    }
  },
  "_embedded": {
    "reservations": [
      {
        "id": 21,
        "id_court": 3,
        "slot": 4,
        "date": "2023-12-27",
        "id_user": 7,
        "created_at": "2023-12-24T10:01:12.000Z",
        "deleted_at": null
      }, etc...
    ]
  },
  "count": 1
}
```

<br>

#### Toutes les reservations par terrains
> Information privé authentification obligatoire

```http request
curl --request GET \
--url http://localhost:5001/badminton-court/{id_court}/reservations \
--header 'Authorization: Bearer {token}' \
--header 'content-type: application/x-www-form-urlencoded' \
--data =
```

```json
{
  "_links": {
    "self": {
      "href": "/badminton-court/reservations",
      "templated": false,
      "deprecation": false
    },
    "get-all-reservations-by-court": {
      "href": "/badminton-court/{id_court}/reservations",
      "templated": true,
      "deprecation": false
    },
    "get-one-court": {
      "href": "/badminton-court/{id_court}?start_date_slot=2023-12-30&?end_date_slot=2023-12-31",
      "templated": true,
      "deprecation": false
    }
  },
  "_embedded": {
    "reservations": [
      {
        "id": 21,
        "id_court": 3,
        "slot": 4,
        "date": "2023-12-27",
        "id_user": 7,
        "created_at": "2023-12-24T10:01:12.000Z",
        "deleted_at": null
      }, etc...
    ]
  },
  "count": 1
}
```

<br>

#### Information d'une reservation
> Information privé authentification obligatoire

```http request
curl --request GET \
--url http://localhost:5001/badminton-court/{id_court}/reservations/{id_reservation} \
--header 'Authorization: Bearer {token}' \
--header 'content-type: application/x-www-form-urlencoded' \
--data =
```

```json
{
  "_links": {
    "self": {
      "href": "/badminton-court/{id_court}/reservations/{id}",
      "templated": true,
      "deprecation": false
    },
    "cancel-reservation": {
      "href": "/badminton-court/{id_court}/reservations/{id}",
      "templated": true,
      "deprecation": false
    },
    "create-reservation": {
      "href": "/badminton-court/{id_court}/reservations",
      "templated": true,
      "deprecation": false
    }
  },
  "_embedded": {
    "reservation": {
      "id": 20,
      "id_court": 3,
      "slot": 4,
      "date": "2023-12-29",
      "id_user": 7,
      "created_at": "2023-12-24T10:00:25.000Z",
      "deleted_at": null,
      "aboutSlot": {
        "slot_id": 4,
        "timeStart": "29/12/2023 12:15:00",
        "timeEnd": "29/12/2023 13:00:00"
      }
    }
  }
}
```

<br>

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

```json
{
  "_links": {
    "self": {
      "href": "/badminton-court/{id_court}/reservations",
      "templated": true,
      "deprecation": false
    },
    "cancel-reservation": {
      "href": "/badminton-court/{id_court}/reservations/{id}",
      "templated": true,
      "deprecation": false
    },
    "get-reservation-details": {
      "href": "/badminton-court/{id_court}/reservations/{id}",
      "templated": true,
      "deprecation": false
    }
  },
  "_embedded": {
    "reservation": {
      "id": 22,
      "id_court": "2",
      "slot": "4",
      "date": "2023-12-31T00:00:00.000Z",
      "id_user": 7,
      "created_at": "2023-12-28T15:38:26.106Z"
    }
  }
}
```

<br>

#### Annuler une reservation

> Information privé authentification obligatoire

```http request
curl --request DELETE \
--url http://localhost:5001/badminton-court/{id_court}/reservations/{id_reservation} \
--header 'Authorization: Bearer {token}' \
--header 'content-type: application/x-www-form-urlencoded' \
--data =
```

```json
{
  "_links": {
    "self": {
      "href": "/badminton-court/{id_court}/reservations/{id}",
      "templated": true,
      "deprecation": false
    },
    "get-all-reservations": {
      "href": "/badminton-court/reservations",
      "templated": false,
      "deprecation": false
    },
    "get-reservation-details": {
      "href": "/badminton-court/{id_court}/reservations/{id}",
      "templated": true,
      "deprecation": false
    }
  },
  "_embedded": {
    "status": true,
    "message": "La reservation n°22 à était annulé"
  }
}
```

<br>

### badminton court unavailability
***
<br>


> Uniquement pour les administrateurs

<br>

#### Toutes les indisponibilités

```http request
curl --request GET \
--url http://localhost:5001/badminton-court/unavailability \
--header 'Authorization: Bearer {token}' \
--header 'content-type: application/x-www-form-urlencoded' \
--data =
```

```json
{
  "_links": {
    "self": {
      "href": "/badminton-court/{id_court}/unavailability",
      "templated": true,
      "deprecation": false
    },
    "add-unavailability": {
      "href": "/badminton-court/{id_court}/unavailability",
      "templated": true,
      "deprecation": false
    },
    "get-all-unavailability": {
      "href": "/badminton-court/unavailability",
      "templated": false,
      "deprecation": false
    }
  },
  "_embedded": {
    "unavailability": [
      {
        "id": 6,
        "id_court": 2,
        "start_date_unavailability": "2023-12-25",
        "end_date_unavailability": "2023-12-27",
        "created_at": "2023-12-24T09:05:19.000Z",
        "deleted_at": null
      }, etc...
    ]
  }
}
```

<br>

#### Toutes les indisponibilités par terrain

```http request
curl --request GET \
--url http://localhost:5001/badminton-court/{id_court}/unavailability \
--header 'Authorization: Bearer {token}' \
--header 'content-type: application/x-www-form-urlencoded' \
--data =
```

```json
{
  "_links": {
    "self": {
      "href": "/badminton-court/{id_court}/unavailability",
      "templated": true,
      "deprecation": false
    },
    "add-unavailability": {
      "href": "/badminton-court/{id_court}/unavailability",
      "templated": true,
      "deprecation": false
    },
    "get-all-unavailability": {
      "href": "/badminton-court/unavailability",
      "templated": false,
      "deprecation": false
    }
  },
  "_embedded": {
    "unavailability": [
      {
        "id": 6,
        "id_court": 2,
        "start_date_unavailability": "2023-12-25",
        "end_date_unavailability": "2023-12-27",
        "created_at": "2023-12-24T09:05:19.000Z",
        "deleted_at": null
      }, etc...
    ]
  }
}
```

<br>

#### Ajouter une indisponibilité
```http request
curl --request POST \
--url http://localhost:5001/badminton-court/{id_court}/unavailability \
--header 'Authorization: Bearer {token}' \
--header 'content-type: application/x-www-form-urlencoded' \
--data start_date=2023-12-30 \
--data end_date=2023-12-30
```

```json
{
  "_links": {
    "self": {
      "href": "/badminton-court/{id_court}/unavailability",
      "templated": true,
      "deprecation": false
    },
    "remove-unavailability": {
      "href": "/badminton-court/{id_court}/unavailability/{id}",
      "templated": true,
      "deprecation": false
    },
    "get-all-unavailability": {
      "href": "/badminton-court/unavailability",
      "templated": false,
      "deprecation": false
    }
  },
  "_embedded": {
    "unavailability": {
      "id": 8,
      "id_court": "2",
      "start_date_unavailability": "2023-12-30T00:00:00.000Z",
      "end_date_unavailability": "2023-12-30T00:00:00.000Z",
      "created_at": "2023-12-28T15:41:39.296Z"
    }
  }
}
```

<br>

#### Supprimer une indisponibilité
```http request
    curl --request DELETE \
    --url http://localhost:5001/badminton-court/{id_court}/unavailability/{id_unavailability} \
    --header 'Authorization: Bearer {token}' \
    --header 'content-type: application/x-www-form-urlencoded' \
    --data =
```

```json
{
  "_links": {
    "self": {
      "href": "/badminton-court/{id_court}/unavailability/{id}",
      "templated": true,
      "deprecation": false
    },
    "add-unavailability": {
      "href": "/badminton-court/{id_court}/unavailability",
      "templated": true,
      "deprecation": false
    },
    "get-all-unavailability": {
      "href": "/badminton-court/unavailability",
      "templated": false,
      "deprecation": false
    }
  },
  "_embedded": {
    "status": true,
    "message": "L'invalidité du terrain n°2 à était annulé"
  }
}
```

<br>
<br>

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

```json
{
  "_links": {
    "self": {
      "href": "/auth/login",
      "templated": false,
      "deprecation": false
    },
    "get-all-reservations": {
      "href": "/badminton-court/reservations",
      "templated": false,
      "deprecation": false
    }
  },
  "_embedded": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJkYXRhIjp7ImlkIjo3LCJwc2V1ZG8iOiJhZG15YmFkIiwidHlwZSI6ImFkbWluIn0sImlhdCI6MTcwMzc3NzM3NiwiZXhwIjoxNzAzNzgwOTc2fQ.hJSRdBzODm3jmM5pmCFajZBJagARuy0FnsB0rp0Kaug",
    "expiresIn": 3600,
    "expiresInUnit": "seconds"
  }
}
```

#### Créer un compte
```http request
curl --request POST \
--url http://localhost:5001/auth/create-account \
--header 'content-type: application/x-www-form-urlencoded' \
--data userName={user_name} \
--data userPassword={password}
```

```json
{
  "_links": {
    "self": {
      "href": "/auth/login",
      "templated": false,
      "deprecation": false
    },
    "get-all-reservations": {
      "href": "/badminton-court/reservations",
      "templated": false,
      "deprecation": false
    }
  },
  "_embedded": {
    "user": {
      "id": 8,
      "pseudo": "clementPrevost",
      "mdp": "$2b$10$APhArbP8TPlzC47.x97v7uGnquEc.hpnbqcQofO0s3n0oVibpY9Xi",
      "type": "admin",
      "created_at": "2023-12-28T15:29:01.566Z"
    }
  }
}
```

<br>

#### En cas d'erreur 
> Vous allez recevoir une réponse au format suivant -->
```json
{
  "_links": {
    "home": {
      "href": "/",
      "templated": false,
      "deprecation": false
    },
    "self": {
      "href": "/badminton-court/{id_court}/unavailability/{id}",
      "templated": true,
      "deprecation": false
    },
    "add-unavailability": {
      "href": "/badminton-court/{id_court}/unavailability",
      "templated": true,
      "deprecation": false
    },
    "get-all-unavailability": {
      "href": "/badminton-court/unavailability",
      "templated": false,
      "deprecation": false
    }
  },
  "_embedded": {
    "details": "Nous n'avons pas d'information supplémentaire pour cette erreur"
  },
  "code": "404",
  "message": "Ressource non trouvée. La page ou l'objet que vous recherchez n'existe pas.",
  "error": true
}
```

<br>
<br>

### Modèle conceptuel des données MCD

***

![Voir l'url sur https://clementprevost.fr/uploads/img/mcd.png ](https://clementprevost.fr/uploads/img/mcd.png)

<br>


> [Retour à l'accueil](https://github.com/prevostclementDev/api.mybad.fr/wiki)