# Description de l'architecture fonctionnelle

Le téléphone récupère à la demande ou à intervalles réguliers (selon les paramètres utilisateurs) les données du réseau. Une fois stockées sur le téléphone, elles sont envoyées au serveur dès que le réseau le permet.
Le serveur trie les données par opérateur, par zone et par plage horaire.
Le retour vers l’utilisateur se fait par une carte indiquant la couverture réseau par zone et par opérateur.




1. Extraction d'une fenêtre glissante (ex. 1 heure)
1. Discrétisation des coordonnées GPS
1. Filtre (image) gaussien avec un noyau de dimension significative.
Ajustement des poids en fonction de la quantité de données
Les intervalles sans données ne sont pas pris en compte, et le coefficient de normalisation est ajusté pour normaliser seulement les données présentes.
1. Seuillage en fonction du coefficient de normalisation
1. Seuillage pour éliminer les valeurs trop faibles/trop fortes
1. Discrétisation et normalisation des niveau en fonction de n intervalles
1. Filtre sur la durée

## Diagramme de flux de données

![Diagramme de flux de données](https://raw.githubusercontent.com/Tordesillas/IsThereAnyNetwork/master/doc/DataFlowDiagram.svg?sanitize=true)