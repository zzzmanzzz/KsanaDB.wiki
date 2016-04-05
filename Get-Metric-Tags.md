Get tags in specific metric

## RESTful API
* Method : POST
* URL : http://hostname:port/api/v1/tagnames 
* Post key name : metric  

## Response
* 200 if no error
* 400 for input error
* 500 for system error

## Description
    none

## JSON format response example

    {  
        "result":{  
            "tag":[  
                "host",
                "speed",
                "type"
            ]
        }
    }