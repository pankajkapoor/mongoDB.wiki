# GeoJSON object
```js
{
    type: "<any supported type>",
    coordinates: [<longitude>, <latitude>]
}

// Geospatial data is always stored in the GeoJSON object.
```

# Querying GEOSPATIAL DATA
```js
//The below query is used to find a nearby location:

db.places.find({
    location: {
        $near: {
            $geometry: {
                type: "Point",
                coordinates: [77.215579, 28.6350643]
            },
            $maxDistance: 100,
            $minDistance: 10
        }
    }
});
// To run this query we need a Geospatial index because we are using $near. Not all Geospatial query needs an index.

db.places.createIndex({location: "2dsphere"});  // here we cannot use 1, -1 or "text"

```

# PLACE INSIDE A CERTAIN AREA
```js
// p1, p2, p3, p4 are the four points of the Polygon.

// p1 = [<longitude>, <latitude>], p2 ... , all the four points are arrays of longitude & latitude.

db.places.find({
    location: {
        $geoWithin: {
            $geometry: {
                type: "Polygon",
                coordinates: [
                    [p1, p2, p3, p4, p1]
                ]
            }
        }
    }
});

```

# USER INSIDE A CERTAIN AREA
```js
db.areas.find({
    area: {
        $geoIntersects: {
            $geometry: {
                type: "Point",
                coordinates: [77.215579, 28.6350643]
            }
        }
    }
});
// areas is collection which stores the coordinates of a polygon
```

# PLACE WITHIN A CERTAIN RADIUS
```js
db.places.find({
            location: {
                $centerSphere: [
                    [ < longitude > , < latitude > ], 1 / 6378.1
                ]
            });

// (6378.1 is for conversion of KM to radians)
```