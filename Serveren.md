

## Het serveren van vectortiles

### Voorgegenereerde bestanden

#### Tileserver GL (MBTiles)
Met [Tileserver GL](http://tileserver.org/) kunnen zowel applicaties die alleen rastertiles kunnen tonen, als applicaties die vectortiles kunnen verwerken op basis van dezelfde brondata worden voorzien van dezelfde informatie.

#### mbtileserver (MBTiles)
Een implementatie van een [kleine webserver](https://github.com/consbio/mbtileserver) in de programmeertaal Go welke direct kan worden ingezet om kaartmateriaal in MBTiles te serveren.

#### Een standaard webserver (PBF)
Op het moment dat pbf bestanden worden gegenereerd kan met een standaard webserver de mappenstructuur worden geserveerd.

### Vanuit een database
Vanuit een PostgreSQL database met PostGIS extensies kunnen we rechtstreeks een vector tile server draaien, hiervoor zijn verschillende producten beschikbaar met elk voor en nadelen.

#### Tegola
[Tegola](http://tegola.io/) is een server geschreven in de programmeertaal Go, welke op basis van een handgeschreven configuratie werkt.
Wanneer de configuratie wordt opgeslagen als config.toml, kan de applicatie worden gestart met `tegola_linux_amd64 serve`.

```toml
[webserver]
port = ":8111"                            # de poort waar de webserver op draait

[cache]
type="file"                               # cache type
basepath="/var/tmp/brk/cache"             # cache specific config

[[providers]]
name = "postgresql"                    # provider naam wordt uit de maplagen aangeroepen
type = "postgis"                       # op dit moment is alleen de optie postgis beschikbaar
host = "localhost"                     # postgresql database host
port = 5432                            # postgresql database poort
database = "nlextract"                 # postgresql database naam
user = "vt"                            # postgresql database gebruiker
password = "kortwachtwoord"            # postgresql database wachtwoord
srid = 3857                            # The standaard srid voor deze this provider.

    [[providers.layers]]
    name = "pand"                      # wordt de laagnaam in de tiletile
    tablename = "vt.pand"              # tabelnaam
    id_fieldname = "gid"               # geom id veld. default is gid
    geometry_fieldname = "geom"        # geom veld. standaard is geom
    srid = 3857                        # de SRID van het geom veld, als het afwijkt
    fields = [ "bouwjaar" ]            # overige velden voor het select statement

    # Analoog aan bovenstaande zou zijn:
    # name = "pand"
    # id_fieldname = "gid"
    # geometry_fieldname = "geom"
    # srid = 3857
    # sql = "SELECT gid, ST_AsBinary(geom) AS geom, bouwjaar FROM vt.pand WHERE geom && !BBOX!"

    [[providers.layers]]
    name = "perceel"
    tablename = "vt.perceel"
    fields = [ "sectie", "perceelnummer", "waarde" ]

    [[providers.layers]]
    name = "adres"
    tablename = "vt.adres"
    fields = [ "openbareruimtenaam", "huisnummer", "huisletter", "huisnummertoevoeging", "postcode", "woonplaatsnaam", "gemeentenaam", "provincienaam" ]


# maps are made up of layers
[[maps]]
name = "nlextract"                     # wordt gebruikt in de URL naar deze kaart (/maps/:map_name)
    [[maps.layers]]
    provider_layer = "postgresql.pand" # moet verwijzen naar de data provider laag
    min_zoom = 14                      # minimum zoom niveau voor deze laag
    max_zoom = 18                      # maximale zoom niveau voor deze laagthis layer

    [[maps.layers]]
    provider_layer = "postgresql.perceel" 
    min_zoom = 14
    max_zoom = 18

    [[maps.layers]]
    provider_layer = "postgresql.adres"
    min_zoom = 13
    max_zoom = 18
```

#### T-rex
[T-rex](http://t-rex.tileserver.ch/) is een server geschreven in de programmeertaal rust, welke op basis van een nagenoeg automatisch gegenereerde configuratie kan werken, bij het schrijven van deze handleiding hebben we handmatig een configuratie moeten maken.

```sh
./t_rex genconfig --dbconn postgresql://vt@localhost/nlextract > t_rex.conf
```
```toml

[service.mvt]
viewer = true

[[datasource]]
name = "database"
dbconn = "postgresql://postgres@127.0.0.1/top10nl"


[grid]
# Predefined grids: web_mercator, wgs84
predefined = "web_mercator"

[[tileset]]
name = "percelen"

[[tileset.layer]]
name = "percelen"
table_name = "vt.perceel"
geometry_field = "geom"
geometry_type = "POLYGON"
fid_field = "gid"
tile_size = 4096
simplify = false
#buffer_size = 10

[[tileset.layer.query]]
minzoom = 0
maxzoom = 22
sql = "SELECT gid, waarde, geom FROM vt.perceel"

# [cache.file]
# base = "/tmp/mvtcache"
# baseurl = "http://example.com/tiles"

[webserver]
# Bind address. Use 0.0.0.0 om op alle netwerk adressen te luisteren.
bind = "0.0.0.0"
port = 6767
threads = 4
```

Het opstarten van de server:
```sh
./t_rex serve -c t_rex.conf
```