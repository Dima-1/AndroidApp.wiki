```    
class   ObfMapObjectsProvider(
        const std::shared_ptr<const IObfsCollection>& obfsCollection,
        const Mode mode = Mode::BinaryMapObjectsAndRoads);

bool OsmAnd::ObfMapObjectsProvider_P::obtainData(
    const IMapDataProvider::Request& request,
    std::shared_ptr<IMapDataProvider::Data>& **outData**,
    std::shared_ptr<Metric>* const pOutMetric)
|
V 
 bool OsmAnd::ObfMapObjectsProvider_P::obtainTiledObfMapObjects(
    const ObfMapObjectsProvider::Request& request,
    std::shared_ptr<ObfMapObjectsProvider::Data>& **outMapObjects**,
    ObfMapObjectsProvider_Metrics::Metric_obtainData* const metric_)
```

MapObjectsProvider_P::obtainData() from tile