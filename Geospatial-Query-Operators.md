### Query Selectors ###

|Name|Description|
|---|---|
|[$geoIntersects](https://docs.mongodb.com/manual/reference/operator/query/geoIntersects/#op._S_geoIntersects)|Selects geometries that intersect with a GeoJSON geometry. The 2dsphere index supports $geoIntersects.|
|[$geoWithin](https://docs.mongodb.com/manual/reference/operator/query/geoWithin/#op._S_geoWithin)|Selects geometries within a bounding GeoJSON geometry. The 2dsphere and 2d indexes support $geoWithin.|
|[$near](https://docs.mongodb.com/manual/reference/operator/query/near/#op._S_near)|Returns geospatial objects in proximity to a point. Requires a geospatial index. The 2dsphere and 2d indexes support $near.|
|[$nearSphere](https://docs.mongodb.com/manual/reference/operator/query/nearSphere/#op._S_nearSphere)|Returns geospatial objects in proximity to a point on a sphere. Requires a geospatial index. The 2dsphere and 2d indexes support $nearSphere.|

### Geometry Specifiers ###

|Name|Description|
|---|---|
|[$box](https://docs.mongodb.com/manual/reference/operator/query/box/#op._S_box)|Specifies a rectangular box using legacy coordinate pairs for $geoWithin queries. The 2d index supports $box.|
|[$center](https://docs.mongodb.com/manual/reference/operator/query/center/#op._S_center)|Specifies a circle using legacy coordinate pairs to $geoWithin queries when using planar geometry. The 2d index supports $center.|
|[$centerSphere](https://docs.mongodb.com/manual/reference/operator/query/centerSphere/#op._S_centerSphere)|Specifies a circle using either legacy coordinate pairs or GeoJSON format for $geoWithin queries when using spherical geometry. The 2dsphere and 2d indexes support $centerSphere.|
|[$geometry](https://docs.mongodb.com/manual/reference/operator/query/geometry/#op._S_geometry)|Specifies a geometry in GeoJSON format to geospatial query operators.|
|[$maxDistance](https://docs.mongodb.com/manual/reference/operator/query/maxDistance/#op._S_maxDistance)|Specifies a maximum distance to limit the results of $near and $nearSphere queries. The 2dsphere and 2d indexes support $maxDistance.|
|[$minDistance](https://docs.mongodb.com/manual/reference/operator/query/minDistance/#op._S_minDistance)|Specifies a minimum distance to limit the results of $near and $nearSphere queries. For use with 2dsphere index only.|
|[$polygon](https://docs.mongodb.com/manual/reference/operator/query/polygon/#op._S_polygon)|Specifies a polygon to using legacy coordinate pairs for $geoWithin queries. The 2d index supports $center.|
|[$uniqueDocs](https://docs.mongodb.com/manual/reference/operator/query/uniqueDocs/#op._S_uniqueDocs)|Deprecated. Modifies a $geoWithin and $near queries to ensure that even if a document matches the query multiple times, the query returns the document once|