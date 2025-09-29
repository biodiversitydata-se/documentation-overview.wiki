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

Layer: [tilltradesforbud](https://spatial.biodiversitydata.se/ws/layers/view/more/tilltradesforbud)  
Source: https://geodatakatalogen.naturvardsverket.se/geonetwork/srv/swe/catalog.search#/metadata/F2554ED6-3A9B-4955-B4AC-D61B35026C88  
Updated: 2025-09-23
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 $PWD/tilltradesforbud.shp $PWD/Tilltradesforbud.shp
zip tilltradesforbud.zip tilltradesforbud.*
```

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

Layer: [naturvardsomraden](https://spatial.biodiversitydata.se/ws/layers/view/more/naturvardsomraden)  
Source: https://geodatakatalogen.naturvardsverket.se/geonetwork/srv/swe/catalog.search#/metadata/dd8371a0-f692-44e3-bd0b-25de8dee8906  
Updated: 2025-09-23
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 $PWD/NVO/naturvardsomraden.shp $PWD/NVO/NVO_polygon.shp
zip naturvardsomraden.zip naturvardsomraden.*
```

Layer: [dvo_polygon](https://spatial.biodiversitydata.se/ws/layers/view/more/dvo_polygon)  
Source: https://geodatakatalogen.naturvardsverket.se/geonetwork/srv/swe/catalog.search#/metadata/b4bb8837-8980-4093-be7e-c09f650df996  
Updated: 2025-09-23
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 $PWD/DVO/dvo_polygon.shp $PWD/DVO/DVO_polygon.shp
zip dvo_polygon.zip dvo_polygon.*
```

Layer: [kulturreservat](https://spatial.biodiversitydata.se/ws/layers/view/more/kulturreservat)  
Source: https://geodatakatalogen.naturvardsverket.se/geonetwork/srv/swe/catalog.search#/metadata/55d17118-f977-46c9-8691-20baf657796e  
Updated: 2025-09-23
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 $PWD/KR/kulturreservat.shp $PWD/KR/KR_polygon.shp
zip kulturreservat.zip kulturreservat.*
```

Layer: [vso_polygon](https://spatial.biodiversitydata.se/ws/layers/view/more/vso_polygon)  
Source: https://geodatakatalogen.naturvardsverket.se/geonetwork/srv/swe/catalog.search#/metadata/ae8d79d2-a799-4e1b-b500-05747a428816  
Updated: 2025-09-23
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 $PWD/VSO/vso_polygon.shp $PWD/VSO/VSO_polygon.shp
zip vso_polygon.zip vso_polygon.*
```

Layer: [obo_polygon](https://spatial.biodiversitydata.se/ws/layers/view/more/obo_polygon)  
Source: https://geodatakatalogen.naturvardsverket.se/geonetwork/srv/swe/catalog.search#/metadata/c3dd73b1-1c82-4db5-aac3-c8c6f240fa25  
Updated: 2025-09-23
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 $PWD/OBO/obo_polygon.shp $PWD/OBO/OBO_polygon.shp
zip obo_polygon.zip obo_polygon.*
```

Layer: [skyddade_ramsar](https://spatial.biodiversitydata.se/ws/layers/view/more/skyddade_ramsar)  
Source: https://geodatakatalogen.naturvardsverket.se/geonetwork/srv/swe/catalog.search#/metadata/f2d8691f-8b75-4a62-8d94-7cb1982cceea  
Updated: 2025-09-24
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 $PWD/skyddade_ramsar.shp $PWD/RAMSAR.shp
zip skyddade_ramsar.zip skyddade_ramsar.*
```

Layer: [skyddade_marina](https://spatial.biodiversitydata.se/ws/layers/view/more/skyddade_marina)  
Source: https://geodatakatalogen.naturvardsverket.se/geonetwork/srv/swe/catalog.search#/metadata/39948786-a278-4cdb-8b95-2ce99f941f65  
Updated: 2025-09-24
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 $PWD/PS_OSPAR/skyddade_marina.shp $PWD/PS_OSPAR/PS_OSPAR.shp
zip skyddade_marina.zip skyddade_marina.*
```

Layer: [varldsarv](https://spatial.biodiversitydata.se/ws/layers/view/more/varldsarv)  
Source: https://geodatakatalogen.naturvardsverket.se/geonetwork/srv/swe/catalog.search#/metadata/f57de73f-0ce0-4be0-a638-5778bec38cde  
Updated: 2025-09-24
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 $PWD/varldsarv.shp $PWD/VARLDSARV.shp
zip varldsarv.zip varldsarv.*
```

Layer: [biosfarsomraden](https://spatial.biodiversitydata.se/ws/layers/view/more/biosfarsomraden)  
Source: https://geodatakatalogen.naturvardsverket.se/geonetwork/srv/swe/catalog.search#/metadata/bc2ce857-fa87-42f6-8870-fbdc3a9b113e  
Updated: 2025-09-24
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 $PWD/biosfarsomraden.shp $PWD/BIOSFARSOMRADEN.shp
zip biosfarsomraden.zip biosfarsomraden.*
```

Layer: [riksintresse_naturvard](https://spatial.biodiversitydata.se/ws/layers/view/more/riksintresse_naturvard)  
Source: https://geodatakatalogen.naturvardsverket.se/geonetwork/srv/swe/catalog.search#/metadata/fb9ff32f-b6f8-4d8e-ac5c-20ebb0986908  
Updated: 2025-09-24
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 $PWD/riksintresse_naturvard.shp $PWD/RIKSINTRESSE_NATURVARD.shp
zip riksintresse_naturvard.zip riksintresse_naturvard.*
```

Layer: [riksintresse_friluftsliv](https://spatial.biodiversitydata.se/ws/layers/view/more/riksintresse_friluftsliv)  
Source: https://geodatakatalogen.naturvardsverket.se/geonetwork/srv/swe/catalog.search#/metadata/22afb5cb-cdb0-4f3a-8b0f-a34344285864  
Updated: 2025-09-24
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 $PWD/riksintresse_friluftsliv.shp $PWD/RIKSINTRESSE_FRILUFTSLIV.shp
zip riksintresse_friluftsliv.zip riksintresse_friluftsliv.*
```

Layer: [statliga_skogar](https://spatial.biodiversitydata.se/ws/layers/view/more/statliga_skogar)  
Source: https://geodatakatalogen.naturvardsverket.se/geonetwork/srv/swe/catalog.search#/metadata/3919E66E-2E09-440D-9171-B5074DF0C0ED  
Updated: 2025-09-24
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 $PWD/statliga_skogar.shp $PWD/SNUS.shp
zip statliga_skogar.zip statliga_skogar.*
```

Layer: [naturgeografiska_regioner](https://spatial.biodiversitydata.se/ws/layers/view/more/naturgeografiska_regioner)  
Source: https://geodatakatalogen.naturvardsverket.se/geonetwork/srv/swe/catalog.search#/metadata/014dd8f9-bf3f-4682-8f40-aaf2ea18a97b  
Updated: 2025-09-24
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 $PWD/naturgeografiska_regioner.shp $PWD/SE_BR_NaturgeografiskaRegioner.gml Bio-geographicalRegion
zip naturgeografiska_regioner.zip naturgeografiska_regioner.*
```

Layer: [bio_region_arthab](https://spatial.biodiversitydata.se/ws/layers/view/more/bio_region_arthab)  
Updated: 2019-11-02  
Sep 2025: Download from https://geodatakatalogen.naturvardsverket.se/geonetwork/srv/swe/catalog.search#/metadata/014dd8f9-bf3f-4682-8f40-aaf2ea18a97b gives 404  

Layer: [myrtyper](https://spatial.biodiversitydata.se/ws/layers/view/more/myrtyper)  
Updated: 2019-11-02  
Sep 2025: Download from https://geodatakatalogen.naturvardsverket.se/geonetwork/srv/swe/catalog.search#/metadata/014dd8f9-bf3f-4682-8f40-aaf2ea18a97b gives weird data in the Arabian Sea

## Baltic Sea Bathymetry Database
Source: https://www.bshc.pro/data/

Layer: [bathymetry-baltic](https://spatial.biodiversitydata.se/ws/layers/view/more/bathymetry-baltic)  
Updated: 2025-09-26  
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest gdal raster reproject --dst-crs=EPSG:4326 $PWD/bsbd-0.9.3_3035_clip.tif $PWD/bsbd-0.9.3_4326_clip.tif --overwrite
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest gdal_translate $PWD/bsbd-0.9.3_4326_clip.tif $PWD/bathymetry-baltic.bil
zip bathymetry-baltic.zip bathymetry-baltic.*
```
(You may, for some reason, need to run `gdal_translate` twice to create the *.prj file)

## Skogsstyrelsen
Source: https://www.skogsstyrelsen.se/e-tjanster-och-kartor/karttjanster/geodatatjanster/ladda-ner-geodata/

Layer: [contortatall](https://spatial.biodiversitydata.se/ws/layers/view/more/contortatall)  
Source: https://www.dataportal.se/datasets/778_28e8e3fcd0d2b17b845306d90f9d656f  
Updated: 2025-09-29
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 $PWD/contortatall.shp $PWD/sksContortatallgrans.gpkg ContortatallgransYta
zip contortatall.zip contortatall.*
```

Layer: [skssumpskogar](https://spatial.biodiversitydata.se/ws/layers/view/more/skssumpskogar)  
Source: https://www.dataportal.se/datasets/778_a85cfc0919bb0c420a0d1c8083a44b49  
Updated: 2025-09-29
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 $PWD/skssumpskogar.shp $PWD/sksSumpskogar.gpkg SumpskogYta
zip skssumpskogar.zip skssumpskogar.*
```

Layer: [nyckelbiotoper_storskogsbruket](https://spatial.biodiversitydata.se/ws/layers/view/more/nyckelbiotoper_storskogsbruket)  
Updated: 2025-09-29
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 $PWD/nyckelbiotoper_storskogsbruket.shp $PWD/sksStorskogsbrNyckelb.gpkg StorskogsbuketsNyckelbiotop
zip nyckelbiotoper_storskogsbruket.zip nyckelbiotoper_storskogsbruket.*
```

Layer: [nyckelbiotoper](https://spatial.biodiversitydata.se/ws/layers/view/more/nyckelbiotoper)  
Source: https://www.dataportal.se/datasets/778_963be1092abca9b89b4f3d8dd272f516  
Updated: 2025-09-29
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 $PWD/nyckelbiotoper.shp $PWD/sksNyckelbiotoper.gpkg NyckelbiotopYta
zip nyckelbiotoper.zip nyckelbiotoper.*
```

## Länsstyrelserna (VISS)

Layer: [sjoar](https://spatial.biodiversitydata.se/ws/layers/view/more/sjoar)  
Source: https://ext-geodatakatalog.lansstyrelsen.se/GeodataKatalogen/srv/api/records/GetMetaDataById?id=fb666475-62fe-4c7f-9b51-27f446d7d8c5  
Updated: 2025-09-29
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 $PWD/sjoar.shp $PWD/vm.VISS_LW_MKN_C3.shp
zip sjoar.zip sjoar.*
```

Layer: [kustvatten](https://spatial.biodiversitydata.se/ws/layers/view/more/kustvatten)  
Source: https://ext-geodatakatalog.lansstyrelsen.se/GeodataKatalogen/srv/api/records/GetMetaDataById?id=2214bf59-649b-4008-bad0-2d6cfda261cc  
Updated: 2025-09-29
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 $PWD/kustvatten.shp $PWD/vm.VISS_CW_MKN_C3.shp
zip kustvatten.zip kustvatten.*
```

Layer: [grundvatten](https://spatial.biodiversitydata.se/ws/layers/view/more/grundvatten)  
Source: https://ext-geodatakatalog.lansstyrelsen.se/GeodataKatalogen/srv/api/records/GetMetaDataById?id=710be4b8-d3ba-4224-942c-fc088bfac2f5  
Updated: 2025-09-29
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 $PWD/grundvatten.shp $PWD/vm.VISS_GW_MKN_C3.shp
zip grundvatten.zip grundvatten.*
```

## Havs- och vattenmyndigheten

Layer: [fisk_och_musselvatten](https://spatial.biodiversitydata.se/ws/layers/view/more/fisk_och_musselvatten)  
Source: https://www.havochvatten.se/data-kartor-och-rapporter/data-och-statistik/havskatten/visa-datamangd.html?esc_entry=10&esc_context=public  
Updated: 2025-09-29
```
docker run --rm -v /home:/home ghcr.io/osgeo/gdal:ubuntu-small-latest ogr2ogr -t_srs EPSG:4326 -lco ENCODING=ISO8859-1 $PWD/fisk_och_musselvatten.shp $PWD/geopackage/fisk-och-musselvatten.gpkg fisk-och-musselvatten
zip fisk_och_musselvatten.zip fisk_och_musselvatten.*
```

