                                               AGGREGATION

                                                COLLECTION
                                                    |
                                                    |
                                                 {$match}    ==> equivalant to find
                                                    |
            Every stage receives ------------>   {$sort}
            the output from                         |
            previous stage                       {$group}
                                                    |
                                                 {$project}
                                                    |
                                                    |
                                                  OUTPUT

**Just like find method aggregate returns a cursor object**

_db.persons.aggregate([ {$match: {gender: "female"}}]) // match works same as find_

# GROUP STAGE
```js
db.persons.aggregate([{
        $match: {
            gender: "female"
        }
    },
    {
        $group: {
            _id: { //_id is a mandatory key
                state: "$location.state"
            },
            totalperson: {
                $sum: 1
            }
        }
    } 
]);


db.persons.aggregate([{
        $match: {
            gender: "female"
        }
    },
    {
        $group: {
            _id: {
                state: "$location.state"
            },
            totalperson: {
                $sum: 1
            }
        }
    },
    {
        $sort: {
            totalperson: -1
        }
    } // it will sort the grouped data
]);

```
# PROJECT STAGE
```js
db.persons.aggregate([{
    $project: {
        _id: 0,
        gender: 1,
        fullName: {
            $concat: ["$name.first", " ", "$name.last"]
        }
    }
}]); 

db.persons.aggregate([{
    $project: {
        _id: 0,
        gender: 1,
        fullName: {
            $concat: [{
                $toUpper: "$name.first"
            }, " ", {
                $toUpper: "$name.last"
            }]
        }
    }
}]); //  it will convert names to uppercase

Query: db.persons.aggregate([{
    $project: {
        _id: 0,
        gender: 1,
        fullName: {
            $concat: [{
                    $toUpper: {
                        $substrCP: ["$name.first", 0, 1]
                    }
                },
                {
                    $substrCP: ["$name.first", 1, {
                        $subtract: [{
                            $strLenCP: "$name.first"
                        }, 1]
                    }]
                },
                " ",
                {
                    $toUpper: {
                        $substrCP: ["$name.last", 0, 1]
                    }
                },
                {
                    $substrCP: ["$name.last", 1, {
                        $subtract: [{
                            $strLenCP: "$name.last"
                        }, 1]
                    }]
                }
            ]
        },
    }
}]); // it will convert the first character of name to uppercase
```

# TURNING THE LOCATION INTO GEOJSON OBJECT
```js
// we can use a single stage multiple times ( $project is used multiple times)
db.persons.aggregate([{
        $project: {
            _id: 0,
            gender: 1,
            name: 1,
            email: 1,
            birthdate: {
                $toDate: "$dob.date"
            },
            age: "$dob.age",
            location: {
                type: 'Point',
                coordinates: [{
                        $convert: {
                            input: "$location.coordinates.longitude",
                            to: "double",
                            onError: 0.0,
                            onNull: 0.0
                        }
                    },
                    {
                        $convert: {
                            input: "$location.coordinates.latitude",
                            to: "double",
                            onError: 0.0,
                            onNull: 0.0
                        }
                    }
                ]
            }
        }
    },
    {
        $project: {
            gender: 1,
            email: 1,
            location: 1,
            birthDate: 1,
            age: 1,
            fullName: {
                $concat: [{
                        $toUpper: {
                            $substrCP: ["$name.first", 0, 1]
                        }
                    },
                    {
                        $substrCP: ["$name.first", 1, {
                            $subtract: [{
                                $strLenCP: "$name.first"
                            }, 1]
                        }]
                    },
                    " ",
                    {
                        $toUpper: {
                            $substrCP: ["$name.last", 0, 1]
                        }
                    },
                    {
                        $substrCP: ["$name.last", 1, {
                            $subtract: [{
                                $strLenCP: "$name.last"
                            }, 1]
                        }]
                    }
                ]
            }
        }
    }
]).pretty();

//Each of the stage, that is, $match, $group or $project can be used one after other.
db.persons.aggregate([{
        $project: {
            _id: 0,
            gender: 1,
            name: 1,
            email: 1,
            birthdate: {
                $toDate: "$dob.date"
            },
            age: "$dob.age",
            location: {
                type: 'Point',
                coordinates: [{
                        $convert: {
                            input: "$location.coordinates.longitude",
                            to: "double",
                            onError: 0.0,
                            onNull: 0.0
                        }
                    },
                    {
                        $convert: {
                            input: "$location.coordinates.latitude",
                            to: "double",
                            onError: 0.0,
                            onNull: 0.0
                        }
                    }
                ]
            }
        }
    },
    {
        $project: {
            gender: 1,
            email: 1,
            location: 1,
            birthdate: 1,
            age: 1,
            fullName: {
                $concat: [{
                        $toUpper: {
                            $substrCP: ["$name.first", 0, 1]
                        }
                    },
                    {
                        $substrCP: ["$name.first", 1, {
                            $subtract: [{
                                $strLenCP: "$name.first"
                            }, 1]
                        }]
                    },
                    " ",
                    {
                        $toUpper: {
                            $substrCP: ["$name.last", 0, 1]
                        }
                    },
                    {
                        $substrCP: ["$name.last", 1, {
                            $subtract: [{
                                $strLenCP: "$name.last"
                            }, 1]
                        }]
                    }
                ]
            }
        }
    },
    {
        $group: {
            _id: {
                birthYear: {
                    $isoWeekYear: "$birthdate"
                }
            },
            numPersons: {
                $sum: 1
            }
        }
    },
    {
        $sort: {
            _id: -1
        }
    }
]).pretty();


```

# $group vs $project
               $group            $project
               n:1                1:1
            sum, count,         include/exclude Fields,
            Average             Transform Fields (within a single document)


# PUSHING ELEMENTS INTO NEWLY CREATED ARRAYS
```js
db.friends.aggregate([{
    $unwind: "$hobbies"
} {
    $group: {
        _id: {
            age: "$age"
        },
        allHobbies: {
            $push: "$hobbies"
        }
    }
}]).pretty();


db.friends.aggregate([{
        $unwind: "$hobbies"
    },
    {
        $group: {
            _id: {
                age: "$age"
            },
            allHobbies: {
                $addToSet: "$hobbies"
            }
        }
    }
]).pretty();

//$push vs $addToSet => $addToSet eliminate the duplicate values.

db.friends.aggregate([{
    $project: {
        _id: 0,
        examScore: {
            $slice: ["$examScores", 1]
        }
    }
}]);  // this will take the first element from the examScores array

db.friends.aggregate([{
    $project: {
        _id: 0,
        examScore: {
            $slice: ["$examScores", 2, 1]
        }
    }
}]); // started from 2 give 1 element

```

# LENGTH OF ARRAY
```js
db.friends.aggregate([{
    $project: {
        _id: 0,
        numScores: {
            $size: "$examScores"
        }
    }
}]);
```

# FILTER ELEMENTS OF ARRAY
```js
db.friends.aggregate([{
    $project: {
        _id: 0,
        scores: {
            $filter: {
                input: '$examScores',
                as: 'sc',
                cond: {
                    $gt: ["$$sc.score", 60]
                }
            }
        }
    }
}]); // $ refers to a field, so we need $$ to refer to "sc"


db.friends.aggregate([{
        $unwind: "$examScores"
    },
    {
        $project: {
            _id: 1,
            name: 1,
            age: 1,
            score: "$examScores.score"
        }
    },
    {
        $sort: {
            score: -1
        }
    },
    {
        $group: {
            _id: "$_id",
            name: {
                $first: "$name"
            },
            maxScore: {
                $max: "$score"
            }
        }
    },
    {
        $sort: {
            maxScore: -1
        }
    }
]).pretty();
```

# BUCKET
```js
 db.persons.aggregate([
   {
      $bucket:{
         groupBy: "$dob.age",
         boundaries: [0, 18, 30, 50, 80, 120],
         output: {
            numPersons: {$sum:1},
            averageAge: {$avg: "$dob.age"}
         }
      }
   }
]).pretty();

db.persons.aggregate([
   {
      $bucketAuto:{
         groupBy: "$dob.age",
         buckets: 5,
         output: {
            numPersons: {$sum:1},
            averageAge: {$avg: "$dob.age"}
         }
      }
   }
]).pretty();
```

# ADDITIONAL STAGES
```js
db.persons.aggregate([{
        $project: {
            _id: 0,
            name: {
                $concat: ["$name.first", " ", "$name.last"]
            },
            birthdate: {
                $toDate: "$dob.date"
            }
        }
    },
    {
        $sort: {
            birthdate: 1
        }
    },
    {
        $skip: 10
    },
    {
        $limit: 10
    }
]).pretty();
```

# TO ADD TO A NEW COLLECTION
> use {$out: "transformedPersons"} as a stage and this will store data coming from the previous stage to the "transformedPersons" collection


# MongoDB's $in clause guarantee order
```js
const order = [ "David", "Charlie", "Tess" ];
const query = [
             {$match: {name: {$in: order}}},
             {$addFields: {"__order": {$indexOfArray: [order, "$name" ]}}},
             {$sort: {"__order": 1}}
            ];

var result = db.users.aggregate(query);

