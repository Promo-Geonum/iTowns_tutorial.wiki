### Création de notre application de visualisation de données 3D

Une fois le code HTML aménagé, il est désormais temps de commencer la rédaction du code Javascript pour afficher nos données et configurer la data vizualisation, sous la dernière balise `<script>`. 

* Définition de la visualisation du globe 

Avec iTowns, il est possible de travailler sur deux surfaces différentes, celle d'un globe et celle d'un plan. Dans ce cas on va préserver celui fournit dans l'exemple, soit le globe terrestre. 

Pour visualiser correctement ce globe, il est nécessaire d'orienter notre vue en conséquence, centré sur notre zone d'étude. Dès la première observation sur l'application, l'utilisateur percevra donc le relief et le volume des bâtiments. 



            `var viewerDiv = document.getElementById('viewerDiv');
             var placement = {
                 coord: new itowns.Coordinates('EPSG:4326', 4.8589231, 45.7621631),
                 range: 1E3,
                 tilt: 22,
                 heading: 180
             };
             var view = new itowns.GlobeView(viewerDiv, placement); `


Après avoir configurer notre vue et le globe comme support, il s'agit donc d'habiller celui-ci avec une première couche d'informations. On utilisera alors une photographie satelitte ou Orthophotographie de l'IGN. C'est possible grâce à une API et des flux wmts proposés par Géoportail. 


         `  var colorSource = new itowns.WMTSSource({
                url: 'http://wxs.ign.fr/3ht7xcw6f7nciopo16etuqp2/geoportail/wmts',
                crs: 'EPSG:3857',
                name: 'ORTHOIMAGERY.ORTHOPHOTOS',
                tileMatrixSet: 'PM',
                format: 'image/jpeg'
            });
            
            var colorLayer = new itowns.ColorLayer('Ortho', {
                source: colorSource,
            });
            
            view.addLayer(colorLayer);` 


On peut alors visualiser les premiers résultats de notre programme : la page web affiche en grand écran le quartier de la Part-Dieu à Lyon, avec une vu oblique orienté vers le sud. C'est un bon début.

 
* Création d'une représentation du relief en 3D

Pour que note représentation 3D de la ville de Lyon soit la plus fidèle possible, il est nécessaire de de visualiser également le relief de la ville. Pour se faire, il s'agit de récupérer le MNT de la ville de Lyon (API de l'IGN une fois de plus). Bien que l'approche soit relativement similaire à l'intégration du fond de plan à l'étape précédente, le MNT est une image particulière, contenant pour chacun de ces pixels des valeurs d'haltitudes, stockés sous forme d'une matrice. On vous conseille de laisser les valeurs par défauts qui correspondent à celle du MNT de l'IGN.


            `var elevationSource = new itowns.WMTSSource({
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
`

          


