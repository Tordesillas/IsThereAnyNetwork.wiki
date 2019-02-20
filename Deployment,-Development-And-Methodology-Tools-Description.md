# Description des outils méthodologiques et de développement / déploiement

## Outils méthodologiques

## GANTT

[**Voir ici**](http://www.example.com)

## Outils de développement

**Application cliente** : Application native sous Android  
Android nous donne la possibilité d’accéder aux informations de réception, ce qui n’est pas le cas sous iOS (API privée sur iOS 9 et 10, incompatible avec 11+).

**Serveur** : node.js/ExpressJS

**Base de données** : MongoDB
Un serveur node.js est facile à déployer et bien intégré avec une base de données MongoDB en utilisant Mongoose.

## Outils de déploiement

**Docker** : technologie connue par tous les membres du groupe, fiable et légère

**docker-compose** : orchestration des conteneurs Docker de la base de données et du service web

**Gitlab CI** : intégration continue — construction et déploiement automatisée des images Docker [Pipeline](https://iroha.miaounyan.eu/piernov/IsThereAnyNetwork/pipelines)

## Déploiement
Voir [server/README.md](https://github.com/Tordesillas/IsThereAnyNetwork/blob/master/server/README.md)