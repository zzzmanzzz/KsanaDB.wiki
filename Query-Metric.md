Query data 

## RESTful API
* Method : POST
* URL : http://hostname:port/api/v1/query
* Post key name : data   

## Response
* 200 if no error
* 400 for input error
* 500 for system error

## Description
* ***startabsolute***, ***endabsolute*** (required field) are the query time range, in UTC, millisecond.
* ***name*** (required field) Metric name 
* ***groupby*** Grouping by the values combination under the tags 
* ***aggregator*** (required field) Aggregating data in specific time range and function, count, max, min and sum are supported, so far. Please see [aggregation](https://github.com/zzzmanzzz/KsanaDB/wiki/Aggregation) for detail.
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

## Response JSON format example

    {  
    "Name":"wyatt_test",
    "Start":1389024000000,
    "End":1389038410500,
    "Filter":[  
        "speed":"11",
        "type":"tp0"
    ],
    "AggregateFunction":"sum",
    "TimeRange":1,
    "TimeUnit":"h",
    "GroupBy":[  
        "host",
        "type",
        "speed"
    ],
    "Group":[  
        {  
            "Tags":{  
                "host":"server4",
                "speed":"11",
                "type":"tp0"
            },
            "Values":[  
                [  
                    1389024000000,
                    28
                ],
                [  
                    1389027600000,
                    28
                ],
                [  
                    1389031200000,
                    28
                ]
            ]
        },
        {  
            "Tags":{  
                "host":"server7",
                "speed":"11",
                "type":"tp0"
            },
            "Values":[  
                [  
                    1389024000000,
                    63
                ],
                [  
                    1389027600000,
                    56
                ],
                [  
                    1389031200000,
                    70
                ]
            ]
        },
        {  
            "Tags":{  
                "host":"server3",
                "speed":"11",
                "type":"tp0"
            },
            "Values":[  
                [  
                    1389024000000,
                    18
                ],
                [  
                    1389027600000,
                    12
                ],
                [  
                    1389031200000,
                    18
                ]
            ]
          }
      ]
    }