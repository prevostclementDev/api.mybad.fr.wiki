# Système de réservation de terrains de badminton

Ceci est un project scolaire, dans le cadre d'un cours de conception API.

## Sommaire : 
<hr>

 - [Sujet](#sujet)
 - [Comment lancer le projet](https://github.com/prevostclementDev/api.mybad.fr/wiki/Comment-lancer-le-projet)
 - [Détails de la conception de l'API](https://github.com/prevostclementDev/api.mybad.fr/wiki/Conception)
    - [Structure du projet avec express.js](https://github.com/prevostclementDev/api.mybad.fr/wiki/Conception#structure-du-projet-avec-expressjs)
    - [Dictionnaire des données](https://github.com/prevostclementDev/api.mybad.fr/wiki/Conception#dictionnaire-des-données)
    - [Endpoint & information supplémentaire](https://github.com/prevostclementDev/api.mybad.fr/wiki/Conception#api-endpoints)
    - [Modèle conceptuel des données MCD](https://github.com/prevostclementDev/api.mybad.fr/wiki/Conception#mod%C3%A8le-conceptuel-des-donn%C3%A9es-mcd)
 - [Remarques](#remarques)
 - [Références](#références)

## Sujet 
<hr>
 Une association de badistes souhaite créer un site web mybad.fr permettant de réserver des
terrains de badminton pour ses adhérents·es. La municipalité a mis à disposition de l’association
une salle de 4 terrains (A, B, C et D). La salle est ouverte du lundi au samedi de 10h à 22h.
Il est possible de réserver des créneaux de 45 minutes. Pour effectuer une réservation, il faut être
identifié par le système (par un simple pseudo).
Par soucis de simplification, il ne sera possible d’effectuer des réservations que sur
la semaine en cours.
 
La toiture du stade souffre de quelques problèmes d’étanchéité. Lors de fortes pluies le terrain B
est souvent impraticable les deux jours suivants. En attendant que des travaux soient effectués,
l’association aimerait pouvoir rendre un terrain au choix indisponible de manière temporaire.
Un terrain indisponible ne peut accueillir de nouvelles réservations.
Bonus : Seul un·e administrateur·ice du système peut rendre indisponible un terrain. Cette
ressource doit donc être protégée par authentification. Pour cela, le système doit exposer une
ressource pour authentifier l’ administrateur·ice identifié·e par le pseudo réservé admybad et le
mot de passe admybad.

## Remarques
<hr>

J'ai travaillé pour la première fois un peu plus en profondeur avec les dates en JavaScript. C'était assez compliqué, j'ai dû relire plusieurs fois les documentations pour comprendre leur fonctionnement. Je pense que l'utilisation des dates pourrait être largement améliorée.

D'un point de vue global, sans avoir une grande habitude de travailler avec JavaScript notamment avec expressJS, il devrait y avoir de nombreux axes d'amélioration sur l'implémentation.

Il y a énormément d'axes d'amélioration. Le plus difficile, selon moi, dans ce projet, était de se limiter pour ne pas en faire trop. Le sujet offre de nombreuses possibilités d'amélioration si l'on souhaite obtenir un système de réservation parfait. Par exemple, en ce qui concerne les indisponibilités des terrains, nous aurions pu les rendre indisponibles par rapport à des heures spécifiques. Cependant, cela aurait compliqué la tâche, donc j'ai décidé de me limiter à bloquer un terrain pour des journées entières. C'est un exemple parmi tant d'autres qui montre que l'on pourrait perfectionner le système au maximum. Il est probable qu'il y ait certains petits "problèmes" de fonctionnement, mais dans l'ensemble, le projet remplit toutes les exigences du sujet et de la demande du "client". Même s'il peut être perfectionné, il répond aux attentes globales.

## Références
<hr>

https://developer.mozilla.org/fr/ <br>
https://stackoverflow.com/ <br>
https://expressjs.com/ <br>