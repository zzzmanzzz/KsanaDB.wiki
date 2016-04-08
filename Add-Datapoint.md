
Insert data to database 

## RESTful API
* Method : POST
* URL : http://hostname:port/api/v1/datapoints
* Post key name : data    

## Response
* 200 if no error
* 400 for input error
* 500 for system error

## Description
### Single value input
* ***name*** means the metric name, the value should be unique and can't content tab.
* ***value*** the value could be int or float.
* ***timestamp*** is UTC timestamp in millisecond
* ***tags*** the key and value should not contain tab, all tab character will be trimmed. 

#### JSON format example

    [  
        {  
            "name":"wyatt_test",
            "timestamp":1459755652203,
            "value":1,
            "tags":{  
                "host":"server1",
                "speed":"10",
                "type":"tp3"
            }
        }
    ]

### Batch value input
* ***datapoints*** every datapoint in datapoints array contains two elements. The first one is timestamp and the second one is value. The data types are as the single value input.

#### JSON format example

    [  
     {  
      "name":"wyatt_new",
      "tags":{  
         "host":"server1",
         "speed":"10",
         "type":"tp2"
      },
      "datapoints":[  
         [  
            1459755652000,
            0
         ],
         [  
            1459755652001,
            1
         ],
         [  
            1459755652002,
            2
         ]
      ]
    },
    {  
      "name":"wyatt_new",
      "tags":{  
         "host":"server11",
         "speed":"11",
         "type":"tp1"
      },
      "datapoints":[  
         [  
            1459755652003,
                0
             ],
             [  
                1459755652103,
                1
             ],
             [  
                1459755652203,
                2
             ]
          ]
       }
    ]
     