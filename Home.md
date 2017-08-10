# wiki maPosition 

Pour l'instant ce wiki recense uniquement les idées d'évolution (non classées) du projet. Pour les bugs, merci de créer un ticket (onglet "Issues") ou alors de proposer une "pull requests" avec votre branche.

## Liste des idées d'évolution - page web de la carte (mode desktop)

*liste non ordonnée*

* icones WM suivant le type d'icone ([exemple](http://www.waymarking.com/dyn_img/bubble.aspx?path=doorway))
* se renseigner sur le compte munzee utilisé (par le projet munzee lab): aspect juridique
* tester et éventuellement 'brider' le zoom accessible suivant le type de POI (éviter de flooder les endpoints utilisés)
* voir et tester des possibles mises en cache des requêtes de POI par zone ?
* récupérer les caches de geocaching.com ; voir techniquement: l'API semble réservées aux partenaires..
* récupérer les caches d'opencaching.fr/de
* ajouter un autre fond de carte (ex. vue satellite)
* ajouter une popin "paramètres", pour choisir certaines options.
* autres POI possibles en vrac: [falling fruit](https://fallingfruit.org/?locale=frhttps://fallingfruit.org/?locale=fr), ingress/pokemon, [...](http://wiki.openstreetmap.org/wiki/RU:List_of_OSM-based_services)

## Liste des idées d'évolution - page web autre
* page "mobilité", cf paragraphe dédié

### page "mobilité"
Si une carte semble bien répondre au besoin de visualisation des éléments géolocalisés sur une région, en situation de mobilité la page web est difficilement lisible.

L'idée de la page mobilité serait de fournir une page de web liste (texte) des éléments les plus intéressants à proximité (moins de 5 km). La page suivrait la position de l'utilisateur et se mettrait à jour à chaque déplacement significatif (ex. palier de 500m).

Par "intéressant" on peut par exemple avoir:
* munzee non capturés,
* géocaches non trouvées et/ou très récentes
* géokrets, voire uniquement les géokrets récemment bougés s'il y en a trop.
* ...

On peut également imaginer une section en haut de page avec des "alarmes": ex. géocaches très très récentes.
