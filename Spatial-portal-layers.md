## Lantmäteriet
Source: https://www.lantmateriet.se/sv/geodata/vara-produkter/produktlista/kommun-lan-och-rike-nedladdning  
Download requires an account on [Geotorget](https://geotorget.lantmateriet.se/)

### Län
Name: [lan](https://spatial.biodiversitydata.se/ws/layers/view/more/lan)
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 $PWD/lan.shp $PWD/kommun-lan-rike_aktuell.gpkg lan
zip lan.zip lan.*
```

### Kommuner
Name: [kommuner](https://spatial.biodiversitydata.se/ws/layers/view/more/kommuner)
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 $PWD/kommuner.shp $PWD/kommun-lan-rike_aktuell.gpkg kommun
zip kommuner.zip kommuner.*
```

## Naturvårdsverket
Source: https://skyddadnatur.naturvardsverket.se/
