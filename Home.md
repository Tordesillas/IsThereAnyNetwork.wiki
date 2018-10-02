## Description

L’application aura pour objectif l’affichage de la couverture réseau dans une zone. Ainsi, l’utilisateur pourra voir s’il est correctement couvert par son opérateur et comparer la couverture proposée par les autres opérateurs selon la zone et la plage horaire. Les données sont récupérées par les utilisateurs. Ceux-ci enverront régulièrement des statistiques du réseau disponible sur leur téléphone.

## Scénario

* Un usager souhaite vérifier si une zone dans laquelle il se rend, possède une couverture réseau élevée pour son opérateur.
* Un usager souhaite changer d’opérateur tout en restant au même endroit. Il veut pouvoir choisir l’opérateur avec la meilleure couverture réseau.

## Usagers

Les personnes possédant des dispositifs / appareils sous Android pouvant se connecter aux réseaux téléphoniques. Il est intéressant pour ce type d’usager de prendre connaissance de la qualité du réseau dans leur environnement.

## Description architecture

Le téléphone récupère à la demande (dans une première version) puis en tout temps (par la suite), les données du réseau. Une fois stockées sur le téléphone, elles sont envoyées au serveur si le réseau le permet.
Le serveur permettra de trier les données par opérateur, par zone et, à l’avenir, par plage horaire.
Le retour vers l’utilisateur se ferait idéalement par une carte indiquant la couverture réseau par zone et par opérateur. Pour une première version, on peut d’abord imaginer un comparatif simple entre les réseaux des différents opérateurs.

## Choix techniques

Application cliente : Application native sous Android
Justification : possibilité d’accéder aux informations de réception, ce qui n’est pas le cas sous iOS (API privée sur iOS 9 et 10, incompatible avec 11+).

Backend : node.js avec base de données MongoDB
Justification : facile à déployer

Déploiement : Docker
Justification : technologie connue par tous les membres du groupe, fiable et légère

Faisabilité : La vision finale du produit qui serait d’établir une carte avec la couverture du réseau et la qualité du signal par opérateur est non réalisable à notre échelle et avec le temps accordé. Nous estimons que la réalisation du prototype 3 défini dans la partie suivante est à notre portée.

## Projection approche Agile

Nous avons découpé la réalisation du projet en quatre étapes qui correspondent à quatre itérations dans la méthode Agile.

### Prototype 1 :
Mise en place des outils de travail et de l’environnement
Implémentation de la réception du signal (appui sur un bouton pour lancer le scan)
Choix des données à sélectionner

### Prototype 2 :
Définition et implémentation des services apportés par l’API.
Établir la connexion entre le client et le serveur.

### Prototype 3 :
Fonctionnement minimal du projet :
Être capable de capturer des données et de les envoyer.
Stocker les données sur le serveur et en retirer des informations sur une zone précise.
Envoyer un comparatif du réseau de plusieurs opérateurs dans une zone.

### Prototype 4 :
Lancement automatique en arrière plan du scan.
Affichage de zones de couleur sur une carte afin de représenter le réseau à différents endroits.