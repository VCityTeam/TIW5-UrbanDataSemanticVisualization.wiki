Welcome to the TIW5-UrbanDataSemanticVisualization wiki!

# Cahier de charge
  ##  1. Contexte général du projet et problématique
  ###    A- Introduction
    * Dans le cadre de la formation M2 Technologie de l’information et web à l’université Claude Bernard Lyon1, nous sommes amenés étant des étudiants en formation initiale à réaliser un projet, c’est dans ce cadre s’inscrit l’UE projet TW5. Ce projet sera encadré par Diego et Corentin, deux doctorants chercheurs dans le cadre de ce projet,l’objectif du projet est la visualisation sémantique de la ville de Lyon avec différents scénarios et la représenter dans des moteurs de jeux en utilisant des données à notre disposition Open Source.
  ###    B- Contexte général
    De nos jours, la prise de décision est désormais un facteur important pour une évolution sociale, économique et politique, et ceci, grâce à la grande quantité de données générées d'une façon continue. Le domaine de la prise de décision basée sur les données a évolué, passant d'une focalisation sur une source de données (données d'évaluation standardisées) et une mesure de résultats à l'utilisation d'une variété de sources de données et d'un large éventail de mesures de résultats. Cependant, La grande quantité de données est un défi majeur, il doivent être bien utilisées et adaptées à un domaine donné, dans cette optique s’inscrit ce projet, l’objectif est de pouvoir mobiliser les données et de proposer une base 3D qui devait être utile pour le marketing territorial, l’analyse de l’impact des projet urbains, ainsi, comme outil d’aide à la décision pour la gestion du territoire et la communication, le projet proposera différentes modalités de visualisation selon le besoin et ceci en se basant sur une librairie existante appelé UD-Viz, cette librairie permet de visualiser, d'analyser et d'interagir avec les données urbaines, notre mission sera d’étendre les fonctionnalités de cette librairie.
 ###    C- Problématique
    Les véritables défis de notre vision résident dans les versions de chaque instance de la ville, en effet, toute instance de la ville visualisée a tendance à changer dans le temps, elles peuvent être améliorées ou dégradées, donc, la difficulté est comment garder le suivi de ces instances au fil du temps afin de pouvoir visualiser les différents scénarios selon les versions existantes et/ou imaginées. De plus, les données à notre disposition sont dans leur format brute, elles doivent être transformées pour être manipulées pour des fins géographiques. Aussi, l’affichage des données sémantiques pour chaque lieu peut être compliqué.
 ## 2. Méthodologie de travail
 ###    A- Gestion de projet
    La méthodologie de travail adoptée est une méthodologie agile, on va utiliser donc la méthode SCRUM pour la gestion du projet:
Sprints


 ### B- Outils de travail
    Les outils utilisés sont:
                             Discord pour les échanges 
                             Google Drive comme outil de collaboration de rédaction
                             Github pour la gestion de version et l’affectation des tâches:
![sprint backlog](https://github.com/VCityTeam/TIW5-UrbanDataSemanticVisualization/blob/master/documentation/screenshots/img_cahier_de_charge/backlog.png)
   Workflow adopté:
![git work flow](https://github.com/VCityTeam/TIW5-UrbanDataSemanticVisualization/blob/master/documentation/screenshots/img_cahier_de_charge/GitFlow-git-workflow-2.png)

 ## 3. Travail réalisé :
 ###    A- Les outils :
          * UD-Viz : est une librairie JavaScript qui permette d'analyser, de visualiser et d’interagir avec des données urbaines en 3D, elle est basée    sur iTowns(un Framework basé sur three.js , écrit en Javascript/WebGL et permet la visualisation de données géospatiales dans un environnement 3D). Par exemple on peut visualiser la ville de Lyon en 3D.Plus que cela, et dans notre cas on va utiliser Ud-Viz pour ajouter une dimension supplémentaire c’est l’affichage des données sémantiques. Avec cette fonctionnalité, on aura la possibilité D’observer les différentes représentations des données urbaines de Lyon dans un axe temporel par exemple on peut visualiser les données en 2021,2020,2019...

          * SPARQL : est un langage de requête qui permet de rechercher, d'ajouter, de modifier ou de supprimer des données RDF disponibles à travers Internet,de récupérer et manipuler ces données .Un cas d'utilisation de SPARQL dans notre projet,la récupération et la coloration d'un bâtiment.

          * D3.js : est une bibliothèque graphique JavaScript utile pour la visualisation de données. Elle permet de créer, sélectionner et modifier des éléments. Et donc ,pour Visualiser le graphe qui représente des nœuds dont chaque nœud correspond à un bâtiment on a opté pour cette bibliothèque.

 ###    B- Objectif:
 * Déployer une démo en local avec une interface qui affiche des données 3D et sémantiques des bâtiments avec UD-Viz, D3.js, 3DTiles-server et un base de données RDF (Strabon)

 ###    C- Tâches réalisées:

 * Intégrer les données 3DTiles et RDF dans UD-Viz et fournir une façon pour sélectionner un bâtiment à partir d'un identifiant

     On a affiché les données en provenance de Strabon dans Ud-Viz, en tapant une requête dans le champs dédié, on aura des résultats sous forme d'un graphe contenant des nœuds, chaque nœud représente un bâtiment. En cliquant sur l'un des nœuds, le bâtiment associé changera de couleur.

![](https://github.com/VCityTeam/TIW5-UrbanDataSemanticVisualization/blob/master/documentation/screenshots/img_cahier_de_charge/3DTilesData.PNG)

 * Fournir plusieurs façons pour visualiser les informations sémantiques relatives à un bâtiment:
 *  JSON

    Ici, on a fourni une façon pour visualiser les données sémantiques en format JSON. C'est un affichage du résultat JSON pliable qui permet à l'utilisateurs (développeur) une visualisation plus lisible du résultat son de la requête SPARQL. en utilisant la library [JsonRender](https://github.com/caldwell/renderjson).

![](https://github.com/VCityTeam/TIW5-UrbanDataSemanticVisualization/blob/master/documentation/screenshots/img_cahier_de_charge/json.PNG)

  * Tabulaire

     On a ajouté une visualisation tabulaire et ceci en affichant l'id et le namespace de chaque bâtiment dans une table, qui permet de trier les données affichée selon une colonne de la table. l'utilisateur a la possibilité de rechercher par un filtre (colonne) dans les résultats de la table.

![](https://github.com/VCityTeam/TIW5-UrbanDataSemanticVisualization/blob/master/documentation/screenshots/img_cahier_de_charge/table-ascending.PNG)
![](https://github.com/VCityTeam/TIW5-UrbanDataSemanticVisualization/blob/master/documentation/screenshots/img_cahier_de_charge/table_filter.PNG)
 * Graphe

    Dans cette partie, on a opté pour l'affichage en nœuds des données sémantiques des bâtiments, lorsqu'on clique sur un nœud qui représente un bâtiment, ses données s'affichent sous forme de nouveaux nœuds et chacun représente une information relative à ce bâtiment.

![](https://github.com/VCityTeam/TIW5-UrbanDataSemanticVisualization/blob/master/documentation/screenshots/img_cahier_de_charge/data-old.png)
Après, on devait intégrer les données sémantiques de chaque batîment dans le même graphe. Malheureusement, les titres étaient illisibles.
La solution est d'affecter les couleurs aux liens et on les distingue comme ci-dessous.


![](https://github.com/VCityTeam/TIW5-UrbanDataSemanticVisualization/blob/master/documentation/screenshots/img_cahier_de_charge/graph_updated.PNG)
 


 * Importation des nouvelles données du Gratte-Ciel et intégration du Timeline pour la visualisation des versions.

![](https://github.com/VCityTeam/TIW5-UrbanDataSemanticVisualization/blob/master/documentation/screenshots/img_cahier_de_charge/versioning.PNG)
Dans cette partie, on a pu intégrer des nouvelles données du Gratte-Ciel et le timeline pour la visualisation des versions dans notre application.
notre tache principale était la réalisation d'un système de versionning de la ville. On a bien compris notre tâche, on a discuté tous les points à faire et vue la contrainte de temps on n'a pas pu avoir un livrable.
Pour pouvoir réaliser cette tâche on doit comprendre tous les composants du module Temporal dans widgets.

Pour le graphe du versioning on doit se focaliser sur le ModelView et le View
## ViewModel
Dans le ViewModel, le [SparqlEndpointResponseProvider.js] adapte les données reçu de Strabon pour les afficher avec D3. Donc il nous faut une fonction qui crée un objet avec une structure exploitable par D3. 

notre requête SPARQL nous retourne des données en format triples :
subject,predicate,object 

Normalement, dans l'objet envoyé au D3 tous les sujets et les objets sont représentés par des nœuds et tous leurs relations décrites par les predicats sont représentés par des liens.

Pour les graphes de versionning c'est les triples des versionTransitions qui garde les liens entre les versions :
VersionTransition1_2 -> from -> Version1,
VersionTransition1_2 -> to -> Version2,
Dans ce cas, on peut faire la différence entre une version et une transition entre deux versions par des couleurs.

## View
Dans le View il y a au moins deux contributions :
- un button, nouvelle 'Results Format' pour choisir si on veut afficher le timeline ou le graphe de versionning.
- Ce button devra lancer une requête qui affiche le résultat.
