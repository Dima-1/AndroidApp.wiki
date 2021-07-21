Welcome to the wiki!

Basemap

There are two type of basemap World_basemap and World_basemap_mini
1. Get new data from database (job on tile server) to the /mnt/home-hdd/basemap/mapnik-db ( cites,point,polygon,line) with python tools https://tile.osmand.net:8080/job/Maps_ExtractBasemapSource/
2. Split data into tiles something like quadtree https://builder.osmand.net:8080/view/Generate%20Maps/job/Basemap_SplitRoadsIntoTiles/
3. Simplify roads https://builder.osmand.net:8080/view/Generate%20Maps/job/Basemap_SimplifyRoads/  
`utilities.sh fix-basemap-roads` put them to proc_ files RES=proc_${2::-7}_out.osm  
parameter for `mini` 50-20/*   
parameter for `full` 20-5/*   
parameter for `mini + full` *  
4. Generate map `mini` - for mini, `full` - for std (World_basemap)  https://builder.osmand.net:8080/view/Generate%20Maps/job/Basemap_GenerateMap/
