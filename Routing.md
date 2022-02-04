setCurrentLocation  
private void recalculateRouteDueToSettingsChange()


    public void recalculateRouteInBackground(final Location start, final LatLon end, final List<LatLon> intermediates,    
                                             final GPXRouteParamsBuilder gpxRoute, final RouteCalculationResult previousRoute,  
                                             boolean paramsChanged, boolean onlyStartPointChanged)
			final RouteCalculationParams params = new RouteCalculationParams();
			params.start = start;
			params.end = end;
			params.intermediates = intermediates;
			params.gpxRoute = gpxRoute == null ? null : gpxRoute.build(app);
			params.onlyStartPointChanged = onlyStartPointChanged;
 
[void startRouteCalculationThread(RouteCalculationParams params, boolean paramsChanged, boolean updateProgress)](https://github.com/osmandapp/OsmAnd/blob/946082be60b093f416e704dfab89fd91dd1d5a58/OsmAnd/src/net/osmand/plus/routing/RouteRecalculationHelper.java#L193)

    class RouteRecalculationTask implements Runnable {
    public void run() {
[RouteCalculationResult res = provider.calculateRouteImpl(params)](https://github.com/osmandapp/OsmAnd/blob/2aca0b218945179bd7e0cc01dead8f192fe56537/OsmAnd/src/net/osmand/plus/routing/RouteRecalculationHelper.java#L380)  
```
     }  
   }
```