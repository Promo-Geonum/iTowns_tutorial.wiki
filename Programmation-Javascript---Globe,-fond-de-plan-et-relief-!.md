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


Après avoir configurer notre vue et le globe comme support, il s'agit donc d'habiller celui-ci avec une première couche d'informations. On utilisera alors une photographie satelitte ou Orthophotographie de l'IGN. C'est possible grâce aux flux wmts proposés par Géoportail. 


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






