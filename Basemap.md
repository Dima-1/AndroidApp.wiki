There are two types of basemap: World_basemap[1-11] and World_basemap_mini[1-8]  
1.[Maps_ExtractBasemapSource](https://tile.osmand.net:8080/job/Maps_ExtractBasemapSource/) (job on tile server)  
Get new data from postgres database which updated by [Update_OSM_Database](https://tile.osmand.net:8080/job/Update_OSM_Database/) to the builder:/mnt/home-hdd/basemap/mapnik-db ( cites,point,polygon,line) with [python tools](https://github.com/osmandapp/OsmAnd-tools/tree/master/obf-generation/basemap)  
2.[Basemap_SplitRoadsIntoTiles](https://builder.osmand.net:8080/view/Generate%20Maps/job/Basemap_SplitRoadsIntoTiles/)  
    Split data into tiles something like quadtree
``` bash   
for f in $(ls line_${FILTER}.osm.gz); do   
BASEFILE=${f::-7}  
FILENAME=$FOLDER/simplify-roads/split/temp/${BASEFILE}_${z}_${i}_${j}.osm  
osmconvert $PARENT --drop-broken-refs --complete-ways -b=${x_s},${y_s},${x_e},${y_e} --out-osm -o=$FILENAME || true  

#300 MB
if (( z == DEPTH || FILESIZE < 300000000 )); then
mv $FILENAME.gz $FOLDER/simplify-roads/split/${BASEFILE}/ 
fi
```  
3.[Basemap_SimplifyRoads](https://builder.osmand.net:8080/view/Generate%20Maps/job/Basemap_SimplifyRoads/)  
 Simplify roads   
`utilities.sh fix-basemap-roads` put them to proc_ files RES=proc_${2::-7}_out.osm  
parameter for `mini` 50-20/*   
parameter for `full` 20-5/*   
parameter for `mini + full` *  
4.[Basemap_GenerateMap](https://builder.osmand.net:8080/view/Generate%20Maps/job/Basemap_GenerateMap/)  
Generate map `mini` - for mini, `full` - for std 
***
```
Binary index World_basemap_mini.obf version = 2 edition = Wed Jun 10 13:09:01 EEST 2020  
1 Map data basemap - 34310807 bytes
	1.1 Map level minZoom = 9, maxZoom = 22, size = 10846496 bytes
		Bounds (left top - right bottom) : -180, 85.0511 NE - 180, -85.0511 NE
	1.2 Map level minZoom = 6, maxZoom = 8, size = 18618558 bytes
		Bounds (left top - right bottom) : -180, 85.0511 NE - 180, -85.0511 NE
	1.3 Map level minZoom = 4, maxZoom = 5, size = 3783419 bytes
		Bounds (left top - right bottom) : -180, 85.0511 NE - 180, -85.0511 NE
	1.4 Map level minZoom = 3, maxZoom = 3, size = 820398 bytes
		Bounds (left top - right bottom) : -180, 85.0511 NE - 180, -85.0511 NE
	1.5 Map level minZoom = 1, maxZoom = 2, size = 235076 bytes
		Bounds (left top - right bottom) : -180, 85.0511 NE - 180, -85.0511 NE
2 Poi data basemap - 6072500 bytes
``` 
``` 
Binary index World_basemap.obf version = 2 edition = Sun Dec 05 07:48:22 EET 2021
1 Map data basemap - 328574220 bytes
        1.1 Map level minZoom = 12, maxZoom = 22, size = 25414004 bytes
                Bounds (left top - right bottom) : -180, 85.0511 NE - 180, -85.0511 NE
        1.2 Map level minZoom = 10, maxZoom = 11, size = 178689787 bytes
                Bounds (left top - right bottom) : -180, 85.0511 NE - 180, -85.0511 NE
        1.3 Map level minZoom = 8, maxZoom = 9, size = 89304052 bytes
                Bounds (left top - right bottom) : -180, 85.0511 NE - 180, -85.0511 NE
        1.4 Map level minZoom = 6, maxZoom = 7, size = 29454798 bytes
                Bounds (left top - right bottom) : -180, 85.0511 NE - 180, -85.0511 NE
        1.5 Map level minZoom = 4, maxZoom = 5, size = 4389787 bytes
                Bounds (left top - right bottom) : -180, 85.0511 NE - 180, -85.0511 NE
        1.6 Map level minZoom = 3, maxZoom = 3, size = 887257 bytes
                Bounds (left top - right bottom) : -180, 85.0511 NE - 180, -85.0511 NE
        1.7 Map level minZoom = 1, maxZoom = 2, size = 260172 bytes
                Bounds (left top - right bottom) : -180, 85.0511 NE - 180, -85.0511 NE
``` 