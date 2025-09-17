## Lantmäteriet
Source: https://www.lantmateriet.se/sv/geodata/vara-produkter/produktlista/kommun-lan-och-rike-nedladdning  
Download requires an account on [Geotorget](https://geotorget.lantmateriet.se/)

### Län
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 $PWD/lan.shp $PWD/kommun-lan-rike_aktuell.gpkg lan
zip lan.zip lan.*
```

### Kommun
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 $PWD/kommuner.shp $PWD/kommun-lan-rike_aktuell.gpkg kommun
zip kommuner.zip kommuner.*
```

## Naturvårdsverket
Source: https://skyddadnatur.naturvardsverket.se/
