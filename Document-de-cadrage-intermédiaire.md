Ce document à été réalisé à la suite de la séance banalisée pour le projet à la date du 14/12/20 après avoir pris connaissance du peer-review et du retour de l'enseignant, Aurélien Tabard.

# Quel est le problème abordé, à quel besoin répondez vous ?

Nous gardons comme objectif de notre data visualisation de répondre à notre problématique principale qui est : **“Comment pourrait-on montrer les différents facteurs humains responsables de la déforestation ?”**.
<br>Dans un premier temps, le but est de pouvoir montrer les différents facteurs humain pouvant causer de la déforestation. Ensuite, l'objectif sera de pouvoir voir l’impact actuel de ces facteurs sur notre planète. L'intérêt serait de visualiser l’ampleur de ces dégâts depuis ces dernières années, pour mesurer l’impact de l’être humain sur nos forêts.

# A qui s’adresse la visualisation, quelles tâches seront effectuées au travers de votre projet ?

Notre projet s’adresse à tout type de personne, de tout âge. En effet, nous ne visons aucun public en particulier, nous partons du principe que la déforestation de nos  forêts concerne absolument tout le monde. Ainsi nous pourrons sensibiliser un maximum de personnes. Nous devrons donc prendre en compte cela lors de la réalisation des visualisations afin que toute personne puisse les comprendre.

A travers notre projet, nous pourrons :
* Alerter de l’augmentation de la déforestation sur une période donnée.
* Identifier les zones de déforestation partout autour du monde.
* Indiquer la part des responsabilités humaines sur la déforestation.

**1. Alerter de l’augmentation de la déforestation sur une période donnée**  
Cette tâche nous permet d’alerter et de sensibiliser notre public sur l’état de la déforestation avec des chiffres. Nous sommes partit sur différents types de chiffres :
Nous parlerons tout d’abord de l’étendu de nos forêts actuelles, pour les comparer, ensuite, aux récents chiffres d’[une étude de 2019](https://www.wri.org/blog/2020/06/global-tree-cover-loss-data-2019) sur l’ampleur de la déforestation actuelle.

**2. Identification des zones de déforestation partout autour du monde**  
Cette tâche nous permet tout d’abord de donner un aperçu de l’ampleur de la déforestation actuelle dans le monde à notre public. Pour cette tâche nous souhaitons effectuer un aperçu en fonction du temps. Ainsi, le public pourra voir l’état de nos forêts, il y a X nombres d’années, et les comparer avec nos forêts d’aujourd’hui. Nous pensons que  pour l’utilisateur, il est important de visualiser nos forêts au fil des années, pour mesurer l’impact de la déforestation aujourd’hui.

**3. Indiquer la part des responsabilités humaines sur la déforestation**  
Le but de notre projet se base sur le fait de montrer l’ampleur des causes humaines sur la déforestation. Il est donc important que l'utilisateur puisse bien visualiser cela.

# Sources de données choisies
La source de données utilisées dans ce projet a été modifiée depuis le premier document de cadrage.
Lors du premier document de cadrage nous avions présentés quatre bases de données : données [Tree Cover loss de Global Forest Watch](https://data.globalforestwatch.org/datasets/tree-cover-loss-hansen-umd-google-usgs-nasa-1), données [Earthenv ](https://www.earthenv.org/landcover.html), données de la [NASA](https://earthdata.nasa.gov/earth-observation-data/near-real-time/firms/c6-mcd14dl) et données [Délimitation des pays](https://geojson-maps.ash.ms/).

Finalement, nous avons découvert que Global Forest Watch met à disposition ([ici](https://www.globalforestwatch.org/dashboards/global/?category=summary&dashboardPrompts=eyJzaG93UHJvbXB0cyI6dHJ1ZSwicHJvbXB0c1ZpZXdlZCI6WyJkYXNoYm9hcmRBbmFseXNlcyJdLCJzZXR0aW5ncyI6eyJzaG93UHJvbXB0cyI6dHJ1ZSwicHJvbXB0c1ZpZXdlZCI6WyJkYXNoYm9hcmRBbmFseXNlcyJdLCJzZXR0aW5ncyI6eyJzaG93UHJvbXB0cyI6dHJ1ZSwicHJvbXB0c1ZpZXdlZCI6W10sInNldHRpbmdzIjp7InNob3dQcm9tcHRzIjp0cnVlLCJwcm9tcHRzVmlld2VkIjpbInNoYXJlV2lkZ2V0IiwiZG93bmxvYWREYXNoYm9hcmRTdGF0cyJdLCJzZXR0aW5ncyI6eyJzaG93UHJvbXB0cyI6dHJ1ZSwicHJvbXB0c1ZpZXdlZCI6WyJzaGFyZVdpZGdldCJdLCJzZXR0aW5ncyI6eyJzaG93UHJvbXB0cyI6dHJ1ZSwicHJvbXB0c1ZpZXdlZCI6W10sInNldHRpbmdzIjp7Im9wZW4iOmZhbHNlLCJzdGVwSW5kZXgiOjAsInN0ZXBzS2V5IjoiIn0sIm9wZW4iOnRydWUsInN0ZXBJbmRleCI6MCwic3RlcHNLZXkiOiJzaGFyZVdpZGdldCJ9LCJvcGVuIjp0cnVlLCJzdGVwSW5kZXgiOjAsInN0ZXBzS2V5IjoiZG93bmxvYWREYXNoYm9hcmRTdGF0cyJ9LCJvcGVuIjp0cnVlLCJzdGVwc0tleSI6IndpZGdldFNldHRpbmdzIn0sIm9wZW4iOnRydWUsInN0ZXBJbmRleCI6MCwic3RlcHNLZXkiOiJkYXNoYm9hcmRBbmFseXNlcyJ9LCJzdGVwc0tleSI6ImRhc2hib2FyZEFuYWx5c2VzIiwic3RlcEluZGV4IjotMSwiZm9yY2UiOnRydWV9LCJvcGVuIjp0cnVlLCJzdGVwc0tleSI6ImRvd25sb2FkRGFzaGJvYXJkU3RhdHMifQ%3D%3D&location=WyJnbG9iYWwiXQ%3D%3D&map=eyJkYXRhc2V0cyI6W3siZGF0YXNldCI6InBvbGl0aWNhbC1ib3VuZGFyaWVzIiwibGF5ZXJzIjpbImRpc3B1dGVkLXBvbGl0aWNhbC1ib3VuZGFyaWVzIiwicG9saXRpY2FsLWJvdW5kYXJpZXMiXSwiYm91bmRhcnkiOnRydWUsIm9wYWNpdHkiOjEsInZpc2liaWxpdHkiOnRydWV9LHsiZGF0YXNldCI6InRyZWUtY292ZXItbG9zcyIsImxheWVycyI6WyJ0cmVlLWNvdmVyLWxvc3MiXSwib3BhY2l0eSI6MSwidmlzaWJpbGl0eSI6dHJ1ZSwicGFyYW1zIjp7InRocmVzaCI6MzAsInZpc2liaWxpdHkiOnRydWV9fV19&treeLossPct=eyJoaWdobGlnaHRlZCI6ZmFsc2V9)) des fichiers csv regroupant des données des quatre bases de données ci-dessus déjà traitées. Nous allons donc utiliser ces fichiers csv en effectuant un traitement par dessus afin d'obtenir les informations que nous souhaitons.

L'objectif sera d'obtenir 4 fichiers csv :
- Un fichier contenant les données de la perte de couverture forestière mondiale de 2001 à 2019.
- Un fichier regroupant les données de la déforestation mondiale causée par chacune des causes humaines de 2001 à 2019.
- Un fichier contenant les données de la perte de couverture forestière pour chaque pays de 2001 à 2019.
- Un fichier correspondant aux données de la déforestation par pays causée par chacune des causes humaines de 2001 à 2019.

# Travaux important liés au projet
Dans cette partie, nous allons présenter 3 projets important liés à notre projet. Cependant, dans ces projets se trouvent des cartes du mon pour représenter la déforestation. Nous avons finalement changé d'avis et préféré ne pas faire de représentation en carte du monde afin de faire des visualisations plus précises qui montreraient plus l'impact des hommes sur la déforestation.

Voici 3 projets liés au notre :

**1. [Carte représentant l’évolution de la déforestation de 2001 à 2019](https://www.globalforestwatch.org/map/?map=eyJkYXRhc2V0cyI6W3siZGF0YXNldCI6InBvbGl0aWNhbC1ib3VuZGFyaWVzIiwibGF5ZXJzIjpbImRpc3B1dGVkLXBvbGl0aWNhbC1ib3VuZGFyaWVzIiwicG9saXRpY2FsLWJvdW5kYXJpZXMiXSwib3BhY2l0eSI6MSwidmlzaWJpbGl0eSI6dHJ1ZX0seyJkYXRhc2V0IjoidHJlZS1jb3Zlci1sb3NzIiwibGF5ZXJzIjpbInRyZWUtY292ZXItbG9zcyJdLCJvcGFjaXR5IjoxLCJ2aXNpYmlsaXR5Ijp0cnVlLCJ0aW1lbGluZVBhcmFtcyI6eyJzdGFydERhdGUiOiIyMDAxLTAxLTAxIiwiZW5kRGF0ZSI6IjIwMTktMTItMzEiLCJ0cmltRW5kRGF0ZSI6IjIwMTktMTItMzEifX0seyJkYXRhc2V0IjoidHJlZS1jb3ZlciIsImxheWVycyI6WyJ0cmVlLWNvdmVyLTIwMTAiXSwib3BhY2l0eSI6MSwidmlzaWJpbGl0eSI6dHJ1ZX1dfQ%3D%3D&mapMenu=eyJtZW51U2VjdGlvbiI6ImRhdGFzZXRzIiwiZGF0YXNldENhdGVnb3J5IjoiZm9yZXN0Q2hhbmdlIn0%3D&mapPrompts=eyJvcGVuIjp0cnVlLCJzdGVwc0tleSI6InN1YnNjcmliZVRvQXJlYSJ9&menu=eyJkYXRhc2V0Q2F0ZWdvcnkiOiJmb3Jlc3RDaGFuZ2UiLCJtZW51U2VjdGlvbiI6ImRhdGFzZXRzIn0%3D)**   
Sur cette carte nous pouvons voir la couverture arboré du monde en 2010, et par dessus sont affichés les données de la déforestation de 2001 à 2019. Le choix de l’encodage visuel est une carte du monde, ce qui est intéressant pour nous puisque nous voulons en créer une un peu similaire. Une animation peut être lancée pour montrer l’évolution de la déforestation de 2001 à 2019. En plus de l’animation, nous pouvons cliquer sur n’importe quel pays, cela nous indique la surface de forêt perdu dans ce pays.   

Cette visualisation nous intéresse car nous pourrions nous en inspirer pour afficher la carte du monde, nous y rajouterons les causes humaines. Nous pouvons aussi nous inspirer du fait de pouvoir afficher pour un pays sélectionné la surface de forêt perdue.   

Ce qui pourrait être amélioré dans cette visualisation aurait été d’afficher le chiffre de la perte de surface forestière mondiale pour chaque année ainsi que la surface arborée de 2010, qui est la surface de référence sur la visualisation.

**2. [Carte représentant l’évolution et les causes de la déforestation de 2001 à 2019](https://www.globalforestwatch.org/map/?map=eyJjZW50ZXIiOnsibGF0IjoyNi42ODYzMjAzODQ0NTY4NzQsImxuZyI6MzcuNDg4MjgxMjUwMDAyNjR9LCJkYXRhc2V0cyI6W3siZGF0YXNldCI6InRyZWUtY292ZXItbG9zcy1ieS1kb21pbmFudC1kcml2ZXIiLCJvcGFjaXR5IjoxLCJ2aXNpYmlsaXR5Ijp0cnVlLCJsYXllcnMiOlsidHJlZS1jb3Zlci1sb3NzLWJ5LWRvbWluYW50LWRyaXZlciJdLCJ0aW1lbGluZVBhcmFtcyI6eyJzdGFydERhdGUiOiIyMDAxLTAxLTAxIiwiZW5kRGF0ZSI6IjIwMTktMTItMzEiLCJ0cmltRW5kRGF0ZSI6IjIwMTktMTItMzEifX0seyJkYXRhc2V0IjoicG9saXRpY2FsLWJvdW5kYXJpZXMiLCJsYXllcnMiOlsiZGlzcHV0ZWQtcG9saXRpY2FsLWJvdW5kYXJpZXMiLCJwb2xpdGljYWwtYm91bmRhcmllcyJdLCJvcGFjaXR5IjoxLCJ2aXNpYmlsaXR5Ijp0cnVlfV19&mapPrompts=eyJzdGVwc0tleSI6InJlY2VudEltYWdlcnkiLCJzdGVwc0luZGV4IjowLCJmb3JjZSI6dHJ1ZX0%3D&menu=eyJkYXRhc2V0Q2F0ZWdvcnkiOiJmb3Jlc3RDaGFuZ2UiLCJtZW51U2VjdGlvbiI6ImRhdGFzZXRzIn0%3D)**   
Sur cette représentation, nous pouvons visualiser toute l’ampleur de la déforestation depuis les années 2001 à 2018 en fonction des différentes causes humaines possibles de déforestation. Le choix de l’encodage visuel est une carte du monde, ce qui est intéressant pour nous puisque nous voulons en créer une un peu similaire. Une animation peut être lancée pour montrer l’évolution de la déforestation de 2001 à 2019. En plus de l’animation qu’il est possible de lancer, nous pouvons cliquer sur n’importe quel pays, cela nous indique la surface de forêt perdu dans ce pays. 
  
Cette visualisation sera sûrement une de nos plus grandes inspirations pour la tâche numéro deux de notre projet.  En effet, elle possède une grande partie des informations que l’on souhaite : les causes humaines de la déforestation dont on peut voir l’ampleur sur notre planète. Le système de sélection d’un pays sera aussi quelque chose dont on s'inspirera.   

Ce qui pourrait être amélioré dans cette visualisation aurait été d’afficher le chiffre de la perte de surface forestière mondiale pour chaque année. De plus, cette visualisation ne commence qu’à partir de 2001, mais en se renseignant nous avons trouvé des sources expliquant que la déforestation de nos forêts est bien plus ancienne que ça. Notamment dans les années 1990, cela prenait déjà de l’ampleur mais à cette époque on se souciait moins de “l’écologie”. Il serait donc intéressant d'envisager une carte avec qui remonte plus loin dans le temps.


**3. [Data Visualisation qui représente le taux de changement par pays de 2005 à 2010](https://public.tableau.com/views/TrendsinGlobalDeforestation/Dashboard1?:embed=y&:showVizHome=no&:display_count=y&:display_static_image=y&:bootstrapWhenNotified=true)**   
Sur cette représentation, nous pouvons visualiser le taux de changement annuel des années 2005 à 2010. Certains pays sont en rouge, c’est à dire que leur taux est négatif, d’autres sont en vert, c'est-à-dire que leur taux est positif. On parle beaucoup de déforestation, mais il existe aussi de la reforestation et grâce à cette visualisation nous pouvons visualiser qu’il y a des pays qui sont vert. Ensuite, cette visualisation se focalise sur le changement de la superficie de la forêt par région. Ce qui est fort intéressant, c’est que lorsque l'on regarde la première carte on ne se rend pas compte que les proportions de vert et de rouge n’ont littéralement rien avoir. Cette deuxième partie de visualisation permet de clarifier et compléter la première.   

Cette visualisation nous intéresse, notamment pour sa deuxième partie, celle qui traite par région. En effet, nous envisageons de pouvoir créer un graphe qui montrera en détail les causes de la déforestation dans la région choisie. Plutôt que de région, nous envisageons de faire ça par pays.
   
Le principal défaut de cette visualisation est qu’elle est assez ancienne. En effet, elle date de 2010. Dix années se sont écoulées depuis. Ce ne sont plus les mêmes taux de changement, ni les mêmes pays qui ont les taux les plus négatifs. Comme dit dans le précédent paragraphe, il aurait pu être aussi possible de faire un graphe avec les différents pays dont on a des valeurs positives ou  négatives plutôt que de faire par région.

# Organisation

Afin de réaliser ce projet, nous avons mis en place plusieurs moyens de communications. Dans un premier temps nous avons créé un dépôt GitHub afin de pouvoir y regrouper les codes que nous réaliserons. Nous avons créé un serveur Discord afin de pouvoir communiquer sur projet et son avancement. Nous avons également un dossier drive pour partager des fichiers et compléter des documents tous ensemble, notamment ce document.

Nous nous répartissons les tâches et travaillons à l’aide de sous groupe: certains se concentreront plus sur les données et d’autres sur l’interface web. Ce qui permettra d'avancer plus rapidement. Chaque sous-groupe doit tenir un calendrier des tâches et de l’avancée de ces tâches. Ainsi nous pourrons avancer dans notre projet tout en se tenant au courant de l’avancée de chaque tâche.

Rôles :
* JASSIGNEUX Marie : Design - Développement D3 - Suivi
* CHUPIN Pierre-Henri : Traitement de données - Développement D3
* TREGER Pauline : Traitement de données - Développement D3 - Suivi
* SOLOMON Maria : Traitement de données - Développement D3   

Ces rôles ne sont qu’à titre indicatif et ne sont pas encore définitif, il y a de forte chance que cela change encore, cela dépendra de la quantité de travail que nous aurons à réaliser pour le traitement des données.

# Scan des esquisses finales

Tout d’abord, nous envisageons une introduction qui aura pour but de sensibiliser et alerter le public à propos de la déforestation. Elle correspond à la tâche 1. vu précédemment. Voici la première esquisse concernant cette partie :

![](https://cdn.discordapp.com/attachments/779741243877621783/785891479281074226/unknown.png)   

Puis une deuxième esquisse composé des [chiffres de 2019 ](https://www.wri.org/blog/2020/06/global-tree-cover-loss-data-2019):

![](https://media.discordapp.net/attachments/779741243877621783/786278139374207056/unknown.png?width=1440&height=420)
(Définition [Forêt Primaire](https://blog.globalforestwatch.org/data-and-research/primary-forests-definition-and-protection/)) 

La prochaine esquisse permettra de montrer le niveau de déforestation et leurs causes pour les pays sélectionnés. Pour ce qui concerne la sélection, cela dépendra du temps qu’on a, mais nous pourrions envisager que ce soit l’utilisateur qui sélectionne les pays ou alors que ce soit prédéfini par nous. Cette visualisation permettra de comparer le niveau de déforestation par cause entre les pays. 

![](https://media.discordapp.net/attachments/779741243877621783/783790773216477235/unknown.png?width=950&height=676)

Cette dernière visualisation permet de représenter la part de chacune des causes de déforestation. Cette esquisse n’est là qu’à titre indicatif, les pourcentages ne sont absolument pas les bons.

![](https://cdn.discordapp.com/attachments/779741243877621783/783792226530623488/unknown.png)

# Modifications apportées
Nous avions dans un premier temps prévu de faire une carte qui nous permettrait d’identifier les différentes zones de déforestation et leurs causes. Cette carte serait aussi composée d’une timeline qui reste à définir. Mais suite à la discussion avec l'enseignant nous avons finalement décidé de modifier cette visualisation et de la remplacer par deux visualisations complémentaires. Une première visualisation permettrait de réaliser un classement des pays selon leur déforestation, afin de pouvoir constater d'un coup d’œil quels sont les pays qui causent le plus de déforestation dans le plus. Nous combinerons cette visualisation par une visualisation montrant la courbe de déforestation par cause pour un pays sélectionné.

![](https://media.discordapp.net/attachments/779741243877621783/785804570424377364/unknown.png) 



