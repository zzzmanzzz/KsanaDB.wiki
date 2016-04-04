Query data 

## RESTful API
Method : POST
URL : http:<hostname>:<port>/api/v1/query   

## Response
* 200 if no error
* 400 for input error
* 500 for system error

## Response JSON format example

    {  
    "Name":"wyatt_test",
    "Start":1389024000000,
    "End":1389096010500,
    "Filter":[  

    ],
    "AggregateFunction":"sum",
    "TimeRange":1,
    "TimeUnit":"h",
    "GroupBy": ,
    "Group":[  
        {  
            "Tags":{  

            },
            "Values":[  
                [  
                    1389081600000,
                    162000
                ],
                [  
                    1389085200000,
                    162000
                ],
                [  
                    1389088800000,
                    162000
                ],
                [  
                        1389092400000,
                        162000
                    ]
                ]
            }
        ]
    }




## Description
* ***startabsolute***, ***endabsolute*** are the query time range, in UTC, millisecond.
* ***name*** Metric name (required field)
* ***groupby*** Grouping by the values combination under the tags 
* ***aggregator*** Aggregating data in specific time range and function, count, max, min and sum are supported, so far.(required field)
* ***tags*** Filtering data with the specific tag and value pair

### Request JSON format example

    {
        "startabsolute":1389024000000,
        "endabsolute":1389096010500,
        "metric":{
            "groupby":[
                "host",
                "type",
                "speed"
            ],
            "aggregator":{
                "name":"sum",
                "sampling":{
                    "unit":"h",
                    "value":1
                }
            },
            "tags":{
                "type":"tp0",
                "speed":"11"
            },
            "name":"wyatt_test"
         }
    }