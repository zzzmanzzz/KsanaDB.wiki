Query data 

## RESTful API
Method : POST
URL : http:<hostname>:<port>/api/v1/query   

## Response
* 200 if no error
* 400 for input error
* 500 for system error

## Description
* ***name*** means the metric name, the value should unique and can't not content <tab>, value could be int or float.
* ***timestamp*** is UTC timestamp in millisecond
* ***tags*** the key and value should not contain <tab>, all <tab> character will be trimmed. 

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