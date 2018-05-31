# Mapbox studio

[Mapbox Studio](https://www.mapbox.com/mapbox-studio/) is a good place to start making beautiful cartographic visualisations! 
You can start using Mapbox Studio for free. But Mapbox Studio is not open source. When hosting a lot of your data on their services or using their service for commercial goals Mapbox has a pricing plan. 

:link: A open source alternative to Mapbox Studio is [Maputnik](https://maputnik.github.io/).

Let's start with Mapbox Studio. Just for 10 minutes.

:arrow_forward: Go to  [https://www.mapbox.com/studio/](https://www.mapbox.com/studio/) and make yourself a Mapbox account.

Need help? :link: [https://www.mapbox.com/help/studio-manual/](https://www.mapbox.com/help/studio-manual/)

Now you have yourself a Mapbox Access Token. 

## Datasets & Tilesets
We will start with uploading our own data.

:arrow_forward:Go to `Tilesets` and add the `gemeenten2017.geojson` and `aardbevingen.geojson` data from the workshop materials. You will have to go through the steps twice. 

Mapbox Studio will now create your vector tile set from the GeoJSON. This can take a few minutes. It will show a pop-up when it is done. 

![](img/notification.png)

:arrow_forward: When loaded, click on the `gemeenten` set.  

You will see a overview of the dataset we just created:

![](img/details.png)

The details show the layers and attributes available in your tileset. 

![](img/layer_details.png)


> #### Datasets vs. tilesets
> Datasets and tilesets are two different types of files that you can create when uploading data to your Mapbox account.
> Datasets provide access to feature geometries (points, lines, and polygons) and properties (attributes), both of which can be edited in the Mapbox Studio dataset editor or through the Mapbox Datasets API.
> Tilesets are lightweight collections of vector data that are optimized for rendering and are not editable but can be styled in the Mapbox Studio style editor.

## Style

Let's style our data. 

:arrow_forward: Go to `Styles` and create a new style. Start with a blank one or a already existing one. 

Mapbox Studio provides you with a few ready to go styles to get you started. The data behind this is Open Street Map data.  


I choose an empty style:

![](img/new_style.png)

:arrow_forward: Add your layers to the map. 1 for the municipalities and 1 for the earthquakes. 

Let op, de geometrien van de gemeenten zijn polygonen, de aardbevingen zijn punten. Geef ze een kleurtjes. 

:arrow_forward: Zet je positie op Nederland! Anders zien we niks!

![](img/map_position.png)

:arrow_forward: Maak nu je eigen mooie stijl. (5 min)

Voeg wat meer OSM lagen toe. 
Voeg labels toe. 

Speel even met de opties in Mapbox Studio maar we gaan hier niet te veel mee doen.

## Publish! Share Develop use

Als je de stijl af hebt kun je er vanalles mee doen! 
Het makkelijkste is om de stijl te publiceren. 

:arrow_forward: Ga nu naar `Styles` en dan naar het `Menu` van de stijl die je wilt gebruiken. klik op > `Share, develop & use` . 

![](img/share.png)

Mapbox geeft je hier verschillende opties om je stijl verder te gebruiken. Zo krijg je bij `Share` een werkende Url zodat je jouw kaart met iedereen kan delen!

:arrow_forward: Kopieeer en plak deze Url in je browser. 

Mijn url:

    https://api.mapbox.com/styles/v1/nieneb/cjg3h8yp80oi82rldxukpu0oi.html?fresh=true&title=true&access_token=<AccesToken>#7.5/52.885332/6.282427/2


Bij `Develop with this style` krijg je lijnen code die we ook gaan gebruiken met Mapbox-GL.js library.  

In de volgende stap gaan we een basis web pagina met kaart maken. Laten we dus beginnen met onze eigen applicatie te bouwen!
 
![](img/mapboxgljs.png)

:arrow_right: We gaan naar stap 2 [[MapboxGL.js]]! 
