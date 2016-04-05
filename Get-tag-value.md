Get values of tag in specific metric

## RESTful API
* Method : POST
* URL : http://hostname:port/api/v1/tagvalues 
* Post key name : metric, tag  

## Response
* 200 if no error
* 400 for input error
* 500 for system error

## Description
    none

## JSON format response example

   {  
    "result":{  
        "host":[  
            "server0",
            "server1",
            "server2",
            "server3",
            "server4",
            "server5",
            "server6",
            "server7",
            "server8",
            "server9"
        ]
     }
    }