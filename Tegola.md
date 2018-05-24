# Tegola

:link: https://github.com/go-spatial/tegola


## Docker

https://hub.docker.com/r/gospatial/tegola/

    docker pull gospatial/tegola

Check if working:

    docker run --rm gospatial/tegola /opt/tegola -h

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
