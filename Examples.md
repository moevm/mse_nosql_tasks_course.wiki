### Create a 2dsphere Index ###

```
db.collection.createIndex( { <location field> : "2dsphere" } )
```

where the <location field> is a field whose value is either a GeoJSON object or a legacy coordinates pair.

Unlike a compound 2d index which can reference one location field and one other field, a compound 2dsphere index can reference multiple location and non-location fields.

For the following examples, consider a collection places with documents that store location data as GeoJSON Point in a field named loc:

```
db.places.insert(
   {
      loc : { type: "Point", coordinates: [ -73.97, 40.77 ] },
      name: "Central Park",
      category : "Parks"
   }
)

db.places.insert(
   {
      loc : { type: "Point", coordinates: [ -73.88, 40.78 ] },
      name: "La Guardia Airport",
      category : "Airport"
   }
)
```
The following operation creates a 2dsphere index on the location field loc:
```
db.places.createIndex( { loc : "2dsphere" } )
```

### $geoWithin ###
The following example selects all loc data that exist entirely within a GeoJSON Polygon. The area of the polygon is less than the area of a single hemisphere:
```
db.places.find(
   {
     loc: {
       $geoWithin: {
          $geometry: {
             type : "Polygon" ,
             coordinates: [ [ [ 0, 0 ], [ 3, 6 ], [ 6, 1 ], [ 0, 0 ] ] ]
          }
       }
     }
   }
)
```
### $nearSphere ###
The following example returns whose location is at least 1000 meters from and at most 5000 meters from the specified point, ordered from nearest to farthest:
```
db.places.find(
   {
     location: {
        $nearSphere: {
           $geometry: {
              type : "Point",
              coordinates : [ -73.9667, 40.78 ]
           },
           $minDistance: 1000,
           $maxDistance: 5000
        }
     }
   }
)
```
### Insert a document with geographical coordinates ###
The following examples present how to insert one document with geographical coordinates.

A document containing a Point:
```
db.collection.insertOne(
   {
     "type": "Feature",
     "properties": {
          "name": "Island"
           },
     "geometry": {
          "type": "Point",
          "coordinates": [30.315, 59.95]
     }
   }
)
```
A document containing a LineString:
```
db.collection.insertOne(
   {
      "type": "Feature",
      "properties": {
		"name": "My way"
	},
      "geometry": {
        "type": "LineString",
        "coordinates": [
          [30.322,59.938],
          [30.327,59.770],
          [30.138,59.578]
        ]
      }
    }
)
```
A document containing a Polygon
```
db.collection.insertOne(
   {
      "type": "Feature",
      "properties": {
		"name": "Park"	
},
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
            [30.148,60.035],
            [30.143,60.018],
            [30.167,60.007],
            [30.184,60.006],
            [30.197,60.015],
            [30.183,60.033],
            [30.148,60.035]
          ]
        ]
      }
    }
)
```