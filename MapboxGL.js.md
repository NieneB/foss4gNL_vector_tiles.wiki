# Making a map with HTML and JavaScript

We will start with the most basic form of using MapboxGL.js using their already provided styles. In order to use the default styles and data we need a Mapbox token. Later on we will use MapboxGL.js without this token, because we will use our own data and styles! 

:arrow_right: If you are not that comfortable with HTML, CSS and JavaScript yet, this **[[Making a web page ]]** tutorial will help you along!

:arrow_right: If you already know some HTML, CSS and JavaScript, you can start immediately with this tutorial and read through the HTML explanations. 

:arrow_right: Feel real confident? Just skip [[Setting up the basics]] and go to [[Setting up mapboxGL.js]]

## Setting up the basics 

### HTML 

:arrow_forward: Open your text editor.

:arrow_forward: Create an empty file to make your basic HTML page. Copy the following into your file:

``` html
<!DOCTYPE html>
  <html>
    <head>
      <title> My title </title>
    </head>
  <body>
    <H1>Example</H1>
  </body>
</html>
```

:arrow_forward: Save the file in `yourDirectory` and call the file `index.html`.

:arrow_forward: Change the title to “My first MapoxGL map".

:arrow_forward: Place a `<div>` in the `<body>` 


``` html
<div id="map"></div>
```

The `<div>` is a kind of frame where our map will come! This frame does not contain anything yet. We will have to give it some dimensions in order to show content. We will specify the width and height with CSS, so the `<div>` can be seen. Later, we will give content to the `<div>` with JavaScript. To be able to do that, we will need its **id** to be able to reference it.

### CSS 

:arrow_forward: Open a new file and save this as `main.css` in `yourDirectory`.

With CSS we will style our `<div>` object. In the `main.css` we will reference to the `<div>` with a "#map" selector which indicates a object with the `id="map"` in the HTML. Now set the rule height(and optional width). 

:arrow_forward: Copy this into your CSS file:

``` css
#map { 
  height: 500px; 
  width:100%;
} 
```

:arrow_forward: Change the amount of pixels and/or percentage to the map size you prefer.

To link our CSS file with our HTML objects we will have to put a link in our HTML file. 

:arrow_forward: Go back to your index.html file and put the link to your CSS file in the `<head>`.


``` html
<link rel="stylesheet" href="main.css"/>
```

### JavaScript Libraries

Now we will add the JavaScrip Library MapboxGL.js.

:arrow_forward: Go to https://www.mapbox.com/mapbox-gl-js/api/.

:arrow_forward: Scroll down and copy the link of the newest MapboxGL library release:


``` html
<script src='https://api.tiles.mapbox.com/mapbox-gl-js/v0.45.0/mapbox-gl.js'></script>
<link href='https://api.tiles.mapbox.com/mapbox-gl-js/v0.45.0/mapbox-gl.css' rel='stylesheet' />
```

:arrow_forward: Include the JavaScript and CSS files in the `<head>` of your HTML file.

### JavaScript 

The last thing we need is add is a JavaScript file for our own custom JavaScript. 

:arrow_forward: Make a new file and save the file in `yourDirectory` and call the file `main.js`.

:arrow_forward: Now include the `<script>` in the `<body>` of your HTML file. 

Your HTML file should look like this:

``` html
<!doctype html>
<html>
  <head>
    <title>My first MapboxGL map</title>  
    <script src='https://api.tiles.mapbox.com/mapbox-gl-js/v0.45.0/mapbox-gl.js'></script>
    <link href='https://api.tiles.mapbox.com/mapbox-gl-js/v0.45.0/mapbox-gl.css' rel='stylesheet'/>
    <link rel="stylesheet" href="main.css"/>
  </head>
  <body>
    <H1>example</H1>
    <div id="map"></div>
    <script src="main.js"></script>
  </body>
</html>
```

:arrow_forward: Now open the HTML file in your browser.

You will only see a title. This is correct. We still have to set up our map. 

## Setting up MapboxGL.js

In the JavaScript file we need to define our map. 

```js
mapboxgl.accessToken = '<YourAccess token>';

var map = new mapboxgl.Map({
    container: 'map',
    style: 'mapbox://styles/mapbox/streets-v9',
    hash: true,
    zoom: 11,
    pitch: 60,
    bearing: 62.4,
    center: [ 4.8, 52.4]
});
```

:arrow_forward: Copy this code into your `main.js` file and save it. 

:arrow_forward: Use your own Mapbox Access token. You can find this when you log in to your own Mapbox account. 

:information_source: `new mapboxgl.Map({...});` creates a mapbox GL map! 

:information_source: `container: "map"` places the map in our `<div id="map">` object from the HTML file. 

:information_source: `style: 'mapbox://styles/mapbox/streets-v9'` is the mapbox url for the tiles, style, fonts and Glyphs! . 


A default Mapbox style contains all the elements we need for a map:

- Vector Tiles
- Styling information
- Fonts, Sprites and Glyphs

![](img/tiles_styles_sprites_glyphs.png)

:information_source: `hash: true` puts the #location in the URL of our map. With `/zoom/lat/long/angle`. See what happens to the URL of your map when you pan around. 

:information_source: `zoom`,`pitch` , `bearing` and `center` set the starting position of our map when opening it the first time. Now pointing to Amsterdam. 


:arrow_forward: Refresh the file in your browser and you will see your map!

Something like this:

![](img/1_mapboxgl_basic_style.png)

## Use your Mapbox studio hosted style!

In step 1 [[Mapbox Studio]] we created our own styled map. We can also use this instead of the standard supplied Mapbox styles. 

:arrow_forward: Replace the style url with your own style url. 

You can find this url on your Mapbox account under `Share, develop & use` . 

![](img/share.png)

```js
 mapboxgl.accessToken = '<YourAccess token>';
    var map = new mapboxgl.Map({
        container: 'map-container',
        style: 'mapbox://styles/nieneb/cjg3h8yp80oi82rldxukpu0oi',
        hash: true,
        zoom: 11,
        pitch: 60,
        bearing: 62.4,
        center: [ 4.8, 52.4]
    });
```

:arrow_forward: Refresh je browser en zie je eigen kaart! 


### Problems?

Use the Web Console. 

:arrow_forward: In your browser when you opened your HTML page click with your right mouse button, choose : Inspect Element 

:arrow_forward: Or Press F12

The `web inspector` shows you the content of your page and the current state of the DOM. DOM stands for Document Object Model and refers to the hierarchical structure of HTML. Web browsers parse the DOM in order to make sense of a page’s content.

:arrow_forward: Go to the `Inspector`, Do you see the same content as we just made in our text editor?

:arrow_forward: Just have a look around. Nothing can happen!

The `Console` logs any errors or comments! 

:arrow_forward: Go to the tab `Web Console` to see if it reports anything useful for you.

Fix your problems! 

<!-- :no_entry_sign: [Solution](extra/02_eigen_kaart.html) -->


## Making our own `style.json`

De stijl link `style: 'mapbox://styles/nieneb/cjg3h8yp80oi82rldxukpu0oi',` bevat alles wat nodig is om vector tiles te laten zien:

- Een link naar de Vector Tile set
- De stijl infromatie (welke laag krijgt welke kleur)
- Links naar Fonts en Glyphs

Als we dit alles door Mapbox laten hosten moeten we een access token gebruiken. 
Maar .. We kunnen dit alles ook zelf maken! 

Kijk eens naar [mijn_stijl.json](mijn_stijl.json) in je tekst editor. Dit is een stijl bestand met extensie `.json`. 

The style definition is most commonly supplied in a `JSON` format. Mapbox provides good documentation on the [style specifications](https://www.mapbox.com/mapbox-gl-js/style-spec/)

Alles wat we moeten doen in onze Javascript code waar we de kaart maken is het stijl bestand toevoegen! De acces token kunnen we nu weghalen. 

De code voor de kaart wordt nu:

```js
var map = new mapboxgl.Map({
        container: 'map',
        style: 'style.json',
        hash: true,
        zoom: 11,
        pitch: 60,
        bearing: 62.4,
        center: [ 4.8, 52.4]
    });
```

:arrow_forward: Verander de code in [basemap.html](basemap.html) zodat je het stijl bestand gebruikt ipv een stijl url, en verwijder de lijn met de access token. 

<!-- :no_entry_sign: [Solution](extra/03_eigen_stijl.html) -->

## Het Stijl bestand.

The map style itself is written as rules which define its visual appearance using the Mapbox GL Style Specification. It specifies:

* What data to draw
* What order to draw the data in
* How to style the data when drawing it

Don't worry you don't have to touch a line of code. Mapbox Studio's style editor provides the
user interface where you can define your map style. Behind the scenes, Studio creates this
file the style.json and hosts it on the Mapbox Styles API when published. This style is then accessible via endpoint to add to your mobile or web app.


Laten we eens goed kijken naar [mijn_stijl.json](mijn_stijl.json). Een stijl bestand bestaat uit de volgende bron gegevens: 

```js
{
    "version": 8,
    "name": "Mijn eigen Stijl",
    "sprite": "url",
    "glyphs": "url/{fontstack}/{range}.pbf",
    "sources": {...},
    "layers": [...]
}
```

The 2 most important for now are the `sources` and the `layers`. The sources tell us where our data is coming from. Vector Tiles or GeoJSON data for example. By setting `layers` we can style every separate layer available in the vector tiles and assigning it colours etc. 

## Sources

For now we start with 1 source, namely our vector tiles that are hosted by PDOK:

```
"sources": {
    "pdok":{
        "type": "vector",
        "tiles":  ["http://geodata.nationaalgeoregister.nl/beta/topotiles/{z}/{x}/{y}.pbf"]
    }
},
```

### Layers

Next we can create layers, accordingly on what layers are available in the vector data. The first layer is a background layer with the background fill color white. Then we call a `admin` layer which is available in the vector tiles. We apply a filter to the layer in order to get only the province boundaries. 

```
"layers":[ 
        { 
            "id":  "background",
            "type": "background",
            "paint": {
                "background-color":"#FFFFFF"
                }
        },
        {
            "id": "admin",
            "type": "fill",
            "source": "pdok",
            "source-layer": "admin",
            "maxzoom": 22,
            "minzoom": 0,
            "filter": ["==", "lod1", "province"],
            "paint": {
                "fill-color" :"#54D8CC",
                "fill-outline-color": "#ffffff"
            }
        }
    ]
```

:information_source: The `"id"` is a custom name you give to the layer. You can give it any name you like.

:information_source: The `"source"` is the name of the source provided in the beginning of the style object. We called it `"pdok"`.

:information_source: The `"source-layer"` is the name of the data layer in the vector tiles. This information is fixed. We provided all the names of the layers for you already. A bit further on we will explain how you can request the vector tile information. 

:information_source: `"type"` is the rendering type of the layer. It can be one of `fill`, `line`, `symbol`, `circle`, `fill-extrusion`, `raster` or `background`. 

:information_source: `"paint"` Default paint properties for this layer.

There are more options you can give to a layer. For example:

 - filter
 - minzoom
 - maxzoom


We can go on and on with adding layers. Have a look at http://geodata.nationaalgeoregister.nl/beta/topotiles-viewer/styles/achtergrond.json to see a complete styling JSON for getting a map of the Netherlands. 

Of kijk bij de documentatie over hoe de tegel set in elkaar zit.https://github.com/PDOK/vectortiles-bgt-brt 

## Gemeenten en aardbevingen als GeoJSON source

We can add multiple sources to our style spec. Let's add our points. 

```json
"aardbeving_points":{
    "type": "geojson",
    "data": "../cursusdata/aardbevingen_NL.geojson"
}
```
:arrow_forward: Voeg de bron toe aan `mijn_stijl.json` 

And define a point layer:

```
{
    "id": "aardbeving",
    "type": "circle",
    "source": "aardbeving_points",
    "maxzoom": 22,
    "minzoom": 0,
    "paint":{
        "circle-radius": 5,
        "circle-color":{
            "type": "categorical",
            "property": "TYPE",
            "stops":[
                ["ind", "#f3ec9c"],
                ["tec", "#F5CB5B"]
            ]
        }
    }
}
```
:arrow_forward: Voeg de data voor de punten en gemeenten toe aan `mijn_stijl.json` Als `source` en als `layer` !!

:no_entry_sign: [Solution](extra/03_mystyle.json)

## Gemeenten en aardbevingen als Vector tile set! 

Je merkt dat de geojson nog een beetje traag is.. 

Wij hebben voor jullie de gemeenten en aardbevingen klaar gezet als Vector Tiles.
Dit is de URL:

    https://vt1.maps.geocoders.nl/gmd/{z}/{x}/{y}.pbf

:arrow_forward: Kijk eens of je de geojson bron kan vervangen met de vector tile bron! Vergeet ook niet je `layer` aan te passen als dit nodig is!

De vector tile set bevat de volgende lagen:

* `gemeenten` (polygonen)
* `aardbevingen_point` (punten)
* `aardbevingen_buffer`  (polygonen)

:no_entry_sign: [ Solution](extra/04_mystyle.json)

# Fonts, Extrusions en interactie! 

Nu de gave dingen! 


## Fonts

In order to add labels we need a font. Fonts have also to be converted to `pbf`, in order to render them with WebGL. Mapbox provides some fonts but then you need the Mapbox token again.
We add the `glyphs` reference at the top of our style specification. 


```js
{
    "version": 8,
    "name": "Mijn eigen Stijl",
    "sprite": "url",
    "glyphs": "url/{fontstack}/{range}.pbf",
    "sources": {...},
    "layers": [...]
}
```

Using Mapbox fonts is possible by adding the glyphs to the style.json:

    "glyphs": "mapbox://fonts/openmaptiles/{fontstack}/{range}.pbf",

But you do need your mapbox access token again. 

If you do not want to depend on the Mapbox token we can use free providers or make our own. For example using fonts from openmaptiles:

    "glyphs": "http://fonts.openmaptiles.org/{fontstack}/{range}.pbf",

In the advanced tutorial [[Glyphs]] you can learn how to transform you own font to pbf range. 

Now we can add a label layer of type `symbol` :

```json
{
            "id": "high_prior_labels",
            "type": "symbol",
            "source": "pdok",
            "source-layer": "label",
            "maxzoom": 20,
            "minzoom": 5,
            "filter": ["==", "z_index", 1000000],
            "layout": {
                "visibility": "visible",
                "symbol-placement": "point",
                "symbol-avoid-edges" : false,
                "text-field":"{name}",
                "text-font": ["Open Sans Regular"],
                "text-size": 20,
                "text-max-width": 5,
                "text-anchor": "center",
                "text-line-height": 1,
                "text-justify": "center",
                "text-padding": 20,
                "text-allow-overlap": false
            },
            "paint":{
                "text-opacity": 1,
                "text-color": "#535353"
            }
        }
```

There are a lot of options to style your labels. Have a look at :https://www.mapbox.com/mapbox-gl-js/style-spec#layers-symbol 

The most important is `"text-field" : "{name}"`. This takes the `name` attirubute to assign the label text.

Then `"text-font":"["Open Sans Regular"]` gets the Open Sans font which is available at our glyphs link.

`"text-size"` and `"text-color"` are also very important! 

:arrow_forward: Voeg labels toe aan je kaart! We gebruiken de PDOK bron hiervoor. https://github.com/PDOK/vectortiles-bgt-brt kan je vinden in welke laag de labels zitten.

<!-- :no_entry_sign: [Solution](extra/05_mystyle.json) -->

##  Extrusion

A fill-extrusion is only possible on polygons! Therefore our points have to be pre-processed to make it into polygons. This is allready done for you with Qgis buffers. 

The type of layer is `fill-extrusion`:

```
   {
            "id": "aardbeving_extrusion",
            "type": "fill-extrusion",
            "source": "aardbeving_buffer",
            "maxzoom": 22,
            "minzoom": 11,
            "paint":{
                "fill-extrusion-height": [
                        "interpolate",["linear"],["zoom"],
                        11, ["*", 10, ["get", "DEPTH"]],
                        15, [ "*", 100 , ["get", "DEPTH"]]
                ],
                "fill-extrusion-color":{
                    "type": "categorical",
                    "property": "TYPE",
                    "stops":[
                        ["ind", "#f3ec9c"],
                        ["tec", "#F5CB5B"]
                    ]
                },
                "fill-extrusion-opacity": 0.9
            }
        },
```

:arrow_forward: Probeer 1 of meer lagen te in 3D te krijgen! (extrusion == 2,5D )

:no_entry_sign: [ Solution](extra/06_mystyle.json)

## Interactie
Het leuke van zelf een kaart ontwikkelen is dat we de hele applicatie kunnen uitbouwen met JavaScript. Dit geeft je heel veel vrijheid met de interactiviteit. Je kan ook andere libraries gebruiken zoals D3.js en deze samen combineren. Denk aan grafieken, pop-ups, interactieve side panels, scroll stories etc. 

Laten we een simpele muis actie toevoegen met Javascript

```js
 //Adding hover effect
     map.on("mousemove", "admin", function(e) {
        panel.innerHTML = e.features[0].properties.name;
        map.setFilter("admin-hover", ["==", "name", e.features[0].properties.name]);
    });

    // Reset the state-fills-hover layer's filter when the mouse leaves the layer.
    map.on("mouseleave", "admin", function() {
        map.setFilter("admin-hover", ["==", "name", ""]);
    });
```

:arrow_forward: Voeg dit toe in `basemap.html` tussen de ` <script> </script> ` tags, na het maken van het `map` object. 

<!-- :no_entry_sign: [Solution html](extra/07_interactie.html) -->

In Stijl bestand een laag toevoegen. De laag heeft een leeg filter. Dus het laat niets zien. totdat de javascript het filter aanpast op een muis beweging! 

```json
 {
    "id": "admin-hover",
    "type": "fill",
    "source": "pdok",
    "source-layer": "admin",
    "maxzoom": 22,
    "minzoom": 0,
    "filter": ["==", "name", ""],
    "paint": {
        "fill-color" :"#3fa39a"
    }
},
```

:arrow_forward: Voeg dit toe in `mijnstijl.json` 

:no_entry_sign: [Solution json](extra/07_mystyle.json)


## Some styling tips.

* The order of the layers in your `style.json` is the order of drawing. So first defined layer, "background", is drawn first, the next layer is drawn on top, etc. 
* The labels placing priority is also dependend on the layer order. Layers at the top have less drawing priority, layers at the bottom of the file have more drawing priority!  
* Is your map slow? Check out :link: [Improve the performance of your MapboxGL map](https://www.mapbox.com/help/mapbox-gl-js-performance/)
* Using a lot a fill-extrusions will also make your map slow. 


## Make a beautifull map visualisation

Verander de map settings zodat je een mooi beeld krijgt.
Werk aan de kleuren, de extrusion.

Kijk of je je eigen filters kan toe voegen. 

Gebruik de data van PDOK! Kijk voor inspiratie hier eens [inspiratie](extra/inspiratie.json)

En gebruik de Mapbox Style Spec!! 

https://www.mapbox.com/mapbox-gl-js/style-spec/ 

er staan ook veel voorbeelden. https://www.mapbox.com/mapbox-gl-js/example/simple-map/

Think about 

* Color
* Typography
* Icons
* Texture


But also about:

* Hierarchy
* Scale 
* Density
* Zoom levels


HAve a look at :link: https://www.mapbox.com/resources/guide-to-map-design-part-1.pdf

## sources to use 

### Tiles

[PDOK](https://github.com/PDOK/vectortiles-bgt-brt) BGT and BRT data

    http://geodata.nationaalgeoregister.nl/beta/topotiles/{z}/{x}/{y}.pbf

[Maptiler]()

    https://maps.tilehosting.com/data/v3.json?key=personalkey
    https://maps.tilehosting.com/data/v3/{z}/{x}/{y}.pbf?key=personalkey"

[Mapzen](https://mapzen.com/projects/vector-tiles/)

    http://tile.mapzen.com/mapzen/vector/v1/{layers}/{z}/{x}/{y}.{format}?api_key={api_key}


### Fonts (Glyphs)

[Mapbox Fonts]()

    "glyphs": "mapbox://fonts/openmaptiles/{fontstack}/{range}.pbf",

[Open map tiles Glyphs](https://github.com/openmaptiles/fonts)

    "glyphs": "http://fonts.openmaptiles.org/{fontstack}/{range}.pbf",

    "glyphs" : "https://free.tilehosting.com/fonts/{fontstack}/{range}.pbf?key={key}"

[Maptiler](https://cloud.maptiler.com/maps/basic/)

    "glyphs" : "https://maps.tilehosting.com/fonts/{fontstack}/{range}.pbf.pict?key=ownkey"

### Sprites

[Openmaptiles](https://github.com/openmaptiles/klokantech-basic-gl-style)

    "sprite": "https://openmaptiles.github.io/klokantech-basic-gl-style/sprite"

[Maptiler](https://cloud.maptiler.com/maps/basic/)

    "sprite": "https://maps.tilehosting.com/styles/basic/sprite"