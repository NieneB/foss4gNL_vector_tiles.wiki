# Serving vector and raster tiles with OpenMapTiles Server

https://openmaptiles.org/docs/host/tileserver-gl/

Main documentation https://tileserver.readthedocs.io/en/latest/ 

Assuming you have Docker installed:

## 1. Download a mbtiles file

https://openmaptiles.com/downloads/planet/

For example the neterlands:

https://openmaptiles.com/downloads/europe/netherlands/

Size: 910.34 MB / Format: MBTiles (PBF) 
    wget -c https://openmaptiles.os.zhdk.cloud.switch.ch/v3.6.1/extracts/europe/XY1umqRTonSPe1KelyZhz8b5Dh4QWULp/2017-07-03_europe_netherlands.mbtiles


## 2.  Install the server
    
    docker pull klokantech/tileserver-gl
    docker run -it -v $(pwd):/data -p 8080:80 klokantech/tileserver-gl

    docker run --rm -it -v $(pwd):/data -p 8080:80 klokantech/openmaptiles-server

https://tileserver.readthedocs.io/en/latest/installation.html#docker

## 3. Follow the step-by-step guide

Visit the web interface at http://localhost:8080/ or click in the Preview window and follow the web wizard. You will set your server in few steps. Supports adding your own data and styles.


## 4. Use the tiles in your own MapboxGL map

In your `style.json` 
