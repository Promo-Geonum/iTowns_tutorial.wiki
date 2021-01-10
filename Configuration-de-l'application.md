# Création de l'application 

Maintenant que nous possèdons notre framework et notre serveur locale actif, que nous pouvons visualiser le globe terrestre en guise d'exemple, nous pouvons désormais débuter la création de notre application de visualisation de données 3D pour la ville de Lyon. 

## Lancement de la phase de développement : le code !

nous allons donc configurer notre application sur le HTML source de l'exemple fournie : celui du globe terrestre que nous allons réutiliser. Pour rappel, ce document HTML se trouve à la racine du répertoire itowns-master, et se nomme [index.html](https://github.com/Promo-Geonum/iTowns_tutorial/blob/main/index.html). (version finale disponible sur le repo du Git-Hub)

### Création de la page web

Le HTML est un langage central pour la création de site web et permet de configurer l'organisation visuelle de sa page web. [Ce petit tutoriel](https://youtu.be/KsCUcBK9q14) vous montre les bases du langage HTML si vous souhaitez customiser votre page web. Beaucoup d'autres ressources et tutoriels sont également disponible, si vous souhaitez approfondir le sujet.

A noter que le langage HTML ne permet que d'organiser la page web. Pour les aspects esthétiques il faut utiliser le langage CSS, et de la même manière pour les fonctions applicatives de la page web, JavaScript est le langage le plus utilisé.

Nous allons donc travailler sur notre **index.html** à l'aide de notre éditeur de texte (VScode ou sublimtext recommandé). Initialement, le code se compose de différentes parties appelées balises, ou se situent les fonctions de la formation de la page web : 
* `<title>Titre</title>` contient le titre de la page web, situé sur l'onglet de votre navigateur. 
* `<style></style>` Contient le style de la page web et de ses composants, est écrit au langage CSS. 
* ` <link rel="stylesheet" type="text/css" href="examples/css/example.css">` Liens vers le code CSS du framework itowns-master permettant au HTML d'utiliser les configurations esthétiques d'itowns pour la carte. 
* `<script src="https://cdnjs.cloudflare.com/ajax/libs/dat-gui/0.7.6/dat.gui.min.js"></script>` Liens vers une partie du code Javascript du framework itowns-master permettant au HTML d'utiliser les fonctions applicatives d'itowns pour la carte. 

L'ensemble de ces balises sont présentent dans l'expemple de base, il s'agira de conserver l'ensemble de la balise `<Head></head>`

Le `<body></body>`contient l'ensemble des informations relatives au corps de la page web et donc à notre application cartographique.
* Le ` <div id="viewerDiv" class="viewer"></div>` qui est un cadre dans la page web. Il contiendra la carte, et est défini par pus précisemment par du CSS. 
* Il contient entre autre d'autres scripts du framework nécessaire au fonctionnement de l'application cartographique. 
`<script src="examples/js/GUI/GuiTools.js"></script>`
`<script src="dist/itowns.js"></script>`
`<script src="dist/debug.js"></script>`
`<script type="text/javascript">`

Ces éléments du `<body></body>` doivent être conservés. Pour le reste du contenu, qui est un script Javascript, nous allons le reformuler, vous pouvez donc le supprimer. 

### Création de notre application de visualisation de données 3D

Une fois le code HTML aménagé, il est désormais temps de commencer la rédaction du code Javascript pour afficher nos données et configurer la data vizualisation, sous la dernière balise `<script>`. 

* Définition de la visualisation du globe 

Nous allons travailler à partir du globe présent dans l'exemple fournit par itowns 







