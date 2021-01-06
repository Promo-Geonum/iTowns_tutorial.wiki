## Placer les données sur le terrain

Pour réaliser le positionnement par rapport à la couche d'élévation, nous devrons ajouter un paramètre à la `convert` propriété:, `altitude` une méthode qui nous aidera.



         `  function setAltitude(properties) {
                console.log(properties);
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
                zoom: { min: 14 },`

![](https://user-images.githubusercontent.com/58255930/103769481-a60f5700-5024-11eb-991e-aeec4df8711f.jpeg)



Si nous examinons `console.log(properties);` ce que nous avons dans l' propertiesobjet, nous obtiendrons beaucoup de résultats. Nos données étant constituées de plusieurs bâtiments, nous obtenons une sortie pour chaque bâtiment. En regardant de plus près une sortie, voici ce que nous pouvons obtenir:


`geometry_name: "the_geom"
hauteur: 9
id: "bati_indifferencie.19138409"
origin_bat: "Cadastre"
prec_alti: 5
prec_plani: 2.5
z_max: 83.7
z_min: 83.7`





En lisant la documentation de la base de données que nous interrogeons ( section 9.1, page 84 , en français), nous avons une explication sur chaque propriété. Pour nous aider à placer correctement les données, utilisons la `hauteur` propriété:


`function setAltitude(properties) {
    return properties.hauteur;
}`





Et maintenant les bâtiments sont visibles! Mais si nous regardons autour de vous en déplaçant la souris, nous verrons que les bâtiments sont trop hauts. Cela est dû au fait que le `hauteur` ne correspond pas exactement à l'altitude du bâtiment. Pour résoudre ce problème, abaissons l'altitude avec la hauteur du bâtiment:



`function setAltitude(properties) {
    return properties.z_min - properties.hauteur;
}`






Mais maintenant, nous ne pouvons plus voir complètement nos bâtiments. Que pouvons-nous faire à ce sujet ? Donnons-leur du volume!