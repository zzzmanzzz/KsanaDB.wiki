Get current metric names

## RESTful API
* Method : POST
* URL : http://hostname:port/api/v1/metricnames   

## Response
* 200 if no error
* 400 for input error
* 500 for system error

## Description
    none

## JSON format example

    {  
        "result":[  
            "wyatt_new",
            "wyatt_test"
        ] 
    }