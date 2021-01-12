

Pour réaliser le positionnement par rapport à la couche d'élévation, nous allons devoir ajouter un paramètre `altitude` à la `convert` propriété afin d’obtenir cette convention. 
'
function setAltitude(properties){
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
'

view.addLayer(geometryLayer);"

![](https://user-images.githubusercontent.com/58255930/103769481-a60f5700-5024-11eb-991e-aeec4df8711f.jpeg)


Si nous examinons ce code dans la console en utilisant `console.log(properties); `. Nous constatons alors dans les ‘properties’ que les données sont constituées de multiples buildings. 
Voici un exemple extrait de la console : s. Nos données étant constituées de plusieurs bâtiments, nous obtenons une sortie pour chaque bâtiment. 


![](https://user-images.githubusercontent.com/58255930/104380456-513f7500-552b-11eb-8b28-06db37ae5007.jpeg)


Si on fait un zoom sur cette partie du code nous obtenons les informations ci-dessous, extraient dans la console.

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

![](https://user-images.githubusercontent.com/58255930/103769481-a60f5700-5024-11eb-991e-aeec4df8711f.jpeg)