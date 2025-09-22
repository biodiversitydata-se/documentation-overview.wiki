## Lantmäteriet
Source: https://www.lantmateriet.se/sv/geodata/vara-produkter/produktlista/kommun-lan-och-rike-nedladdning  
Download requires an account on [Geotorget](https://geotorget.lantmateriet.se/)
### Kommuner
Layer: [kommuner](https://spatial.biodiversitydata.se/ws/layers/view/more/kommuner)
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 $PWD/kommuner.shp $PWD/kommun-lan-rike_aktuell.gpkg kommun
zip kommuner.zip kommuner.*
```
### Län
Layer: [lan](https://spatial.biodiversitydata.se/ws/layers/view/more/lan)
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 $PWD/lan.shp $PWD/kommun-lan-rike_aktuell.gpkg lan
zip lan.zip lan.*
```
### Sweden-Country Boundary
Layer: [sweden-boundary](https://spatial.biodiversitydata.se/ws/layers/view/more/sweden-boundary)
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 -sql "SELECT *, 'Sweden' AS name FROM rike" $PWD/sweden-boundary.shp $PWD/kommun-lan-rike_aktuell.gpkg rike
zip sweden-boundary.zip sweden-boundary.*
```

## GADM
Source: https://gadm.org/, https://geodata.ucdavis.edu/gadm/gadm4.1/gadm_410-levels.zip
### World Country Boundaries
Layer: [world-countries](https://spatial.biodiversitydata.se/ws/layers/view/more/world-countries)
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 $PWD/world-countries.shp $PWD/gadm_410-levels.gpkg ADM_0
zip world-countries.zip world-countries.*
```

## Naturvårdsverket
Source: https://skyddadnatur.naturvardsverket.se/
