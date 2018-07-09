# Tegola


* Native geometry processing (simplification, clipping, make valid, intersection, contains, scaling, translation)
* Mapbox Vector Tile v2 specification compliant.
* Embedded viewer with auto generated style for quick data visualization and inspection.
* Support for PostGIS as a data provider. Extensible to support additional data providers.
* Local filesystem caching. Extensible design to support additional cache backends.
* Cache seeding to fill the cache prior to web requests.
* Parallelized tile serving and geometry processing.
* Support for Web Mercator (3857) and WGS84 (4326) projections.


:link: https://github.com/go-spatial/tegola

Documentation on  https://hub.docker.com/r/gospatial/tegola/ or tegola.io


## Run with Docker

    docker pull gospatial/tegola

Run command line tool help to test if tegola is working:

    docker run --rm gospatial/tegola:latest /opt/tegola -h

:information_source: `--rm` removes the Docker container on exit. 
:information_source: `-h` runs the help command of Tegola. 

Make the following directories.

/config
/tiles


## Configuration file

We need to create a config.toml file.

See our config file example at... 

## Serve


	docker run --rm -d -v `pwd`/config:/config -v `pwd`/tiles:/tiles  -p 9797:9797 --name tegolaserver gospatial/tegola /opt/tegola serve --config /config/config.toml

:information_source: `-d` runs the server on the background.

To view server logs and follow `-f`:

    docker logs -f tegolaserver


## Cache

To fill the cache:

	docker run --rm -d -v `pwd`/config:/config -v `pwd`/tiles:/tiles  -p 9797:9797 --name tegolacahce  gospatial/tegola /opt/tegola cache seed --bounds "5.109074,52.002952,5.233923,52.046929" --maxzoom 20 --minzoom 6 --overwrite --map stb  --config /config/config.toml
