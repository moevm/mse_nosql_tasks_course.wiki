```python
from pymongo import MongoClient, GEO2D
client = MongoClient()
db = client.sw_db
db.places.create_index([('loc', GEO2D)])

db.places.insert({'name' : 'def', 'loc': [1.0,1.0]})

print(list(db.places.find({'loc':
                                {'$geoWithin':
                                    {'$polygon' : [[0,0],[0,2],[2,2],[2,0],[0,0]] }
                                }
                            }
                     )))


client.drop_database('sw_db')
```