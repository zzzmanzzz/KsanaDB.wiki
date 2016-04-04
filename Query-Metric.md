Query data 

## RESTful API
Method : POST
URL : http:<hostname>:<port>/api/v1/query   

## Response
* 200 if no error
* 400 for input error
* 500 for system error

## JSON format example


## Description
* ***startabsolute***, ***endabsolute*** are the query time range, in UTC, millisecond.
* ***name*** Metric name (required field)
* ***groupby*** Grouping by the values combination under the tags 
* ***aggregator*** Aggregating data in specific time range and function, count, max, min and sum are supported, so far.(required field)
* ***tags*** Filtering data with the specific tag and value pair

## JSON format example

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