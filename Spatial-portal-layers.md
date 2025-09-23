Procedure for replacing the shape file of an existing layers:
1. Make a note of all settings for the layer and the field you are replacing
1. Delete the existing layer
1. Upload the new shape file
1. Create new layer - be sure to specify the old id as **requestedId**
1. Create new field

Below is a listing of layers by source. For each layer the commands needed to pre-process the layer into the correct format is specified.

## Lantmäteriet
Source: https://www.lantmateriet.se/sv/geodata/vara-produkter/produktlista/kommun-lan-och-rike-nedladdning  
Download requires an account on [Geotorget](https://geotorget.lantmateriet.se/)

Layer: [kommuner](https://spatial.biodiversitydata.se/ws/layers/view/more/kommuner)  
Updated: 2025-09-17
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 $PWD/kommuner.shp $PWD/kommun-lan-rike_aktuell.gpkg kommun
zip kommuner.zip kommuner.*
```

Layer: [lan](https://spatial.biodiversitydata.se/ws/layers/view/more/lan)  
Updated: 2025-09-17
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 $PWD/lan.shp $PWD/kommun-lan-rike_aktuell.gpkg lan
zip lan.zip lan.*
```

Layer: [sweden-boundary](https://spatial.biodiversitydata.se/ws/layers/view/more/sweden-boundary)  
Updated: 2025-09-23
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 -sql "SELECT *, 'Sweden' AS name FROM rike" $PWD/sweden-boundary.shp $PWD/kommun-lan-rike_aktuell.gpkg rike
zip sweden-boundary.zip sweden-boundary.*
```

## GADM
Source: https://gadm.org/, https://geodata.ucdavis.edu/gadm/gadm4.1/gadm_410-levels.zip

Layer: [world-countries](https://spatial.biodiversitydata.se/ws/layers/view/more/world-countries)  
Updated: 2025-09-23
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 $PWD/world-countries.shp $PWD/gadm_410-levels.gpkg ADM_0
zip world-countries.zip world-countries.*
```

## Naturvårdsverket
Source: https://skyddadnatur.naturvardsverket.se/

Layer: [nationalparker](https://spatial.biodiversitydata.se/ws/layers/view/more/nationalparker)  
Source: https://geodatakatalogen.naturvardsverket.se/geonetwork/srv/swe/catalog.search#/metadata/bfc33845-ffb9-4835-8355-76af3773d4e0  
Updated: 2025-09-23
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 $PWD/NP/nationalparker.shp $PWD/NP/NP_polygon.shp
zip nationalparker.zip nationalparker.*
```

Layer: [naturreservat](https://spatial.biodiversitydata.se/ws/layers/view/more/naturreservat)  
Source: https://geodatakatalogen.naturvardsverket.se/geonetwork/srv/swe/catalog.search#/metadata/2921b01a-0baf-4702-a89f-9c5626c97844  
Updated: 2025-09-23
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 $PWD/NR/naturreservat.shp $PWD/NR/NR_polygon.shp
zip naturreservat.zip naturreservat.*
```
