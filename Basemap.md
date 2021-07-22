There are two type of basemap World_basemap and World_basemap_mini
1. Get new data from database (job on tile server) to the builder:/mnt/home-hdd/basemap/mapnik-db ( cites,point,polygon,line) with python tools https://tile.osmand.net:8080/job/Maps_ExtractBasemapSource/
2. Split data into tiles something like quadtree https://builder.osmand.net:8080/view/Generate%20Maps/job/Basemap_SplitRoadsIntoTiles/   
for f in $(ls line_${FILTER}.osm.gz); do   
BASEFILE=${f::-7}  
FILENAME=$FOLDER/simplify-roads/split/temp/${BASEFILE}_${z}_${i}_${j}.osm  
osmconvert $PARENT --drop-broken-refs --complete-ways -b=${x_s},${y_s},${x_e},${y_e} --out-osm -o=$FILENAME || true
`# 300 MB`  
`if (( z == DEPTH || FILESIZE < 300000000 )); then`  
`mv $FILENAME.gz $FOLDER/simplify-roads/split/${BASEFILE}/`  
`fi`  
3. Simplify roads https://builder.osmand.net:8080/view/Generate%20Maps/job/Basemap_SimplifyRoads/  
`utilities.sh fix-basemap-roads` put them to proc_ files RES=proc_${2::-7}_out.osm  
parameter for `mini` 50-20/*   
parameter for `full` 20-5/*   
parameter for `mini + full` *  
4. Generate map `mini` - for mini, `full` - for std (World_basemap)  https://builder.osmand.net:8080/view/Generate%20Maps/job/Basemap_GenerateMap/
