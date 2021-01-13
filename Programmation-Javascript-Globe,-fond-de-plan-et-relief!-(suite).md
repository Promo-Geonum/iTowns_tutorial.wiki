* ## Placer les données sur le terrain

Pour réaliser le positionnement par rapport à la couche d'élévation, nous allons devoir ajouter un paramètre `altitude` à la `convert` propriété afin d’obtenir cette convention. 
`code1`
`function setAltitude(properties){
    console.log(properties);
}

var geometrySource = new itowns.WFSSource({
    url: 'http://wxs.ign.fr/3ht7xcw6f7nciopo16etuqp2/geoportail/wfs?',
    typeName: 'BDTOPO_BDD_WLD_WGS84G:bati_indifferencie',
    crs: 'EPSG:4326',
});

var geometryLayer = new itowns.GeometryLayer('Buildings', new itowns.THREE.Group(), {
    source: geometrySource,
    update: itowns.FeatureProcessing.update,
    convert: itowns.Feature2Mesh.convert({
        altitude: setAltitude
    }),
    zoom: { min: 14 },
})
view.addLayer(geometryLayer);`





Si nous examinons ce code dans la console en utilisant `console.log(properties); `. Nous constatons alors dans les ‘properties’ que les données sont constituées de multiples buildings. 
Nos données étant constituées de plusieurs bâtiments, nous obtenons une sortie pour chaque bâtiment.

Si nous faisons un zoom sur cette partie du code, nous obtenons les informations ci-dessous, extraient dans la console.

`geometry_name: "the_geom"
hauteur: 9
id: "bati_indifferencie.19138409"
origin_bat: "Cadastre"
prec_alti: 5
prec_plani: 2.5
z_max: 83.7
z_min: 83.7`

En lisant la documentation de la base de données que nous interrogeons ( section 9.1, page 84 , en français), nous avons une explication sur chaque propriété. Pour nous aider à placer correctement les données, utilisons le parametre `hauteur` dans propriété:


`function setAltitude(properties) {
    return properties.hauteur;
}`

Et maintenant les bâtiments sont visibles! Mais si vous regardez autour de vous en déplaçant la souris, vous verrez que les bâtiments sont trop hauts. Cela est dû au fait que le `hauteur` ne correspond pas exactement à l'altitude du bâtiment. Pour résoudre ce problème, abaissons l'altitude avec la hauteur du bâtiment.

`function setAltitude(properties) {
    return properties.z_min - properties.hauteur;
}`

* ## Extruder les données

Maintenant, comme pour l’altitude, nous pouvons modifier le volume d’un bâtiment dans le but d’obtenir une observation correcte.
Cette modification se fait à l'aide de la fonction ‘extrude’ du paramètre de la ‘convert’ de la ‘propriété’.

`function setExtrusion(properties) {
    return properties.hauteur;
}

Modifions ensuite le code du GeometryLayer pour lui ajouter cette extrusion.

var geometryLayer = new itowns.GeometryLayer('Buildings', new itowns.THREE.Group(), {
    update: itowns.FeatureProcessing.update,
    convert: itowns.Feature2Mesh.convert({
        altitude: setAltitude,
        extrude: setExtrusion
    }),
    source: {
        protocol: 'wfs',
        url: 'http://wxs.ign.fr/3ht7xcw6f7nciopo16etuqp2/geoportail/wfs?',
        typeName: 'BDTOPO_BDD_WLD_WGS84G:bati_indifferencie',
        projection: 'EPSG:4326',
        zoom: { min: 14, max: 14 },
    }
});
view.addLayer(geometryLayer);`

Le paramètre de la méthode ‘setExtrusion’ fonctionne de la même manière que celui de ‘setAltitude’.
Nous pouvons donc utiliser la propriété hauteur pour régler la hauteur du bâtiment. Se déplacer avec cela donne une belle vue sur nos bâtiments.




* ## Coloration des données


Nous n’avons toujours pas touché à la couleur des bâtiments, ces couleurs sont donc affectées de manière aléatoire. Pour résoudre ce problème, comme nous l'avons fait auparavant, nous pouvons ajouter un paramètre ‘color’ à la ‘convertpropriété’.

`function setColor(properties) {
    return new itowns.THREE.Color(0xaaaaaa);
}

Voici le code avec ces nouveaux paramètres :
function setColor(properties) {
    return new itowns.THREE.Color(0xaaaaaa);
}

var geometrySource = new itowns.WFSSource({
    url: 'http://wxs.ign.fr/3ht7xcw6f7nciopo16etuqp2/geoportail/wfs?',
    typeName: 'BDTOPO_BDD_WLD_WGS84G:bati_indifferencie',
    crs: 'EPSG:4326',
});

var geometryLayer = new itowns.GeometryLayer('Buildings', new itowns.THREE.Group(), {
    source: geometrySource,
    update: itowns.FeatureProcessing.update,
    convert: itowns.Feature2Mesh.convert({
        altitude: setAltitude,
        extrude: setExtrusion,
        color: setColor
    }),
    zoom: { min: 14 },
});

view.addLayer(geometryLayer);
`

Pour chaque building, une nouvelle couleur est créée (en utilisant THREE.Color); tous les buildings sont maintenant représentés en gris.
Dans l'image ci-dessous, nous avons une aperçue des résultats de toutes les fonctions qu'on a dû utiliser sur ce tutoriel.


![](https://user-images.githubusercontent.com/58255930/104380456-513f7500-552b-11eb-8b28-06db37ae5007.jpeg)



## Résultat


Nous sommes arrivés à la fin de cet exemple, nous savons maintenant comment afficher une couche de géométrie simple sur un globe, et changer certaines caractéristiques sur cette couche. Voici le code final: 


`<!DOCTYPE html>
<!--
To change this license header, choose License Headers in Project Properties.
To change this template file, choose Tools | Templates
and open the template in the editor.
-->
<html>
    <head>
        <title>Globe</title>
        <style>
            html { height: 100%; }
            body { margin: 0; overflow: hidden; height: 100%; }
            #viewerDiv { margin: auto; height: 100%; width: 100%; padding: 0; }
            canvas { display: block }
        </style>
        <link rel="stylesheet" type="text/css" href="examples/css/example.css">
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <script src="https://cdnjs.cloudflare.com/ajax/libs/dat-gui/0.7.6/dat.gui.min.js"></script>
    </head>
    <body>
        <div id="viewerDiv" class="viewer"></div>
        <script src="examples/js/GUI/GuiTools.js"></script>
        <script src="dist/itowns.js"></script>
        <script src="dist/debug.js"></script>
        <script type="text/javascript">
            /* afficher Dalle Photo */
            var viewerDiv = document.getElementById('viewerDiv');
            var placement = {
                coord: new itowns.Coordinates('EPSG:4326', 4.8589231, 45.7621631),
                range: 1E3,
                tilt: 22,
                heading: 180
            };
            var view = new itowns.GlobeView(viewerDiv, placement);

            var colorSource = new itowns.WMTSSource({
                url: 'http://wxs.ign.fr/3ht7xcw6f7nciopo16etuqp2/geoportail/wmts',
                crs: 'EPSG:3857',
                name: 'ORTHOIMAGERY.ORTHOPHOTOS',
                tileMatrixSet: 'PM',
                format: 'image/jpeg'
            });

            var colorLayer = new itowns.ColorLayer('Ortho', {
                source: colorSource,
            });

            view.addLayer(colorLayer);

            var elevationSource = new itowns.WMTSSource({
                url: 'http://wxs.ign.fr/3ht7xcw6f7nciopo16etuqp2/geoportail/wmts',
                crs: 'EPSG:4326',
                name: 'ELEVATION.ELEVATIONGRIDCOVERAGE.HIGHRES',
                tileMatrixSet: 'WGS84G',
                format: 'image/x-bil;bits=32',
                tileMatrixSetLimits: {
                    11: {
                        minTileRow: 442,
                        maxTileRow: 1267,
                        minTileCol: 1344,
                        maxTileCol: 2683
                    },
                    12: {
                        minTileRow: 885,
                        maxTileRow: 2343,
                        minTileCol: 3978,
                        maxTileCol: 5126
                    },
                    13: {
                        minTileRow: 1770,
                        maxTileRow: 4687,
                        minTileCol: 7957,
                        maxTileCol: 10253
                    },
                    14: {
                        minTileRow: 3540,
                        maxTileRow: 9375,
                        minTileCol: 15914,
                        maxTileCol: 20507
                    }
                }
            });

            var elevationLayer = new itowns.ElevationLayer('MNT_WORLD', {
                source: elevationSource,
            });

            view.addLayer(elevationLayer);

            function setAltitude(properties) {
                return -properties.hauteur;
            }

            function setExtrusion(properties) {
                return properties.hauteur;
            }

            function setColor(properties) {
                return new itowns.THREE.Color(0xaaaaaa);
            }

            var geometrySource = new itowns.WFSSource({
                url: 'http://wxs.ign.fr/3ht7xcw6f7nciopo16etuqp2/geoportail/wfs?',
                typeName: 'BDTOPO_BDD_WLD_WGS84G:bati_indifferencie',
                crs: 'EPSG:4326',
            });

            var geometryLayer = new itowns.GeometryLayer('Buildings', new itowns.THREE.Group(), {
                source: geometrySource,
                update: itowns.FeatureProcessing.update,
                convert: itowns.Feature2Mesh.convert({
                    altitude: setAltitude,
                    extrude: setExtrusion,
                    color: setColor
                }),
                zoom: { min: 14 },
            });

            view.addLayer(geometryLayer);
        </script>
    </body>
</html>`
