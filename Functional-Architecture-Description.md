# Description de l'architecture fonctionnelle

Le téléphone récupère à la demande (dans une première version) puis en tout temps (par la suite), les données du réseau. Une fois stockées sur le téléphone, elles sont envoyées au serveur si le réseau le permet.
Le serveur permettra de trier les données par opérateur, par zone et, à l’avenir, par plage horaire.
Le retour vers l’utilisateur se ferait idéalement par une carte indiquant la couverture réseau par zone et par opérateur. Pour une première version, on peut d’abord imaginer un comparatif simple entre les réseaux des différents opérateurs.




→ Extraction d'une fenêtre glissante (ex. 1 jour)
→ Discrétisation des coordonnées GPS (arrondi à un certain ordre de grandeur?)
→ Filtre (image) gaussien avec un noyau de dimension significative.
Ajustement des poids en fonction de la quantité de données?
Les intervalles sans données ne sont pas pris en compte, et le coefficient de normalisation est ajusté pour normaliser seulement les données présentes.
→ Seuillage en fonction du coefficient de normalisation
→ Seuillage pour éliminer les valeurs trop faibles/trop fortes.
→ Discrétisation et normalisation des niveau en fonction de n intervalles
→ Filtre sur la durée?