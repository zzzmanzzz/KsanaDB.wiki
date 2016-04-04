#Add datapoint
Insert data to database 

## RESTful API
Method : POST
URL : http:<hostname>:<port>/api/v1/datapoints    

## JSON format example
### Batch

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
     
### Single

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
