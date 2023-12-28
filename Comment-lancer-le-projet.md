# Comment lancer le projet
***

> [Retour à l'accueil](https://github.com/prevostclementDev/api.mybad.fr/wiki)



## 1. Récupération et initialisation de la base de données

Vous trouverez à la racine du projet le dossier "/init/" qui contient "init.sql". Il vous suffit d'utiliser n'importe quelle base de données MySQL et de lancer le script "init.sql" dans Adminer, phpMyAdmin, etc.

Ensuite, pour lier cette base de données à l'API, rendez-vous à la racine du projet, puis dans le dossier "api/". À la racine de ce dossier (api), vous devrez créer un fichier `.env` avec les variables suivantes :

```dotenv
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=
DB_NAME=badminton # Ne devrait pas changer, le script SQL permet la création avec le nom badminton.

PORT=5001 # port de l'API en local

API_SECRET=}?`>u,+v{MLv84Grw9{Q:Dys@f2rn@eB/kX)U9-ty|Q=+5a[^NC1xRTC~iZ5-o4 # obligatoire
```

<br>

## 2. Lancement de l'API.

Pour lancer l'api vous devais tout d'abord installer les dépendances

```chell
cd api
npm install
```

Ensuite, vous pouvez lancer l'API de deux manières différente

### Développement

```chell
cd api
npm run dev // autoreload après une mise a jour d'un fichier JS
```

### Production

```chell
cd api
npm run start
```

> [Retour à l'accueil](https://github.com/prevostclementDev/api.mybad.fr/wiki)
