## Create a 2dsphere Index ##
`db.collection.createIndex( { <location field> : "2dsphere" } )`
where the <location field> is a field whose value is either a GeoJSON object or a legacy coordinates pair.