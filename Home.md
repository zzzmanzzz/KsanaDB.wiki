# Welcome to the KsanaDB wiki!
KsanaDB is a time series database powered by redis and Go language.

##Install
Make sure you had installed redis >= 3.0
and started

    go get github.com/zzzmanzzz/KsanaDB
    cp gopath/src/github.com/zzzmanzzz/KsanaDB/KsanaDB.conf gopath/bin/ 
    cd gopath/bin/
    ./KsanaDB

## Config
open KsanaDB.conf

    RedisServer: 127.0.0.1 # redis server
    RedisPort: 6379        # redis port
    KsanaDBPort: 13000     # KsanaDB web service port

#Documentation
## RESTful API
* [Add data points](https://github.com/zzzmanzzz/KsanaDB/wiki/Add-Datapoint)
* [Query metric](https://github.com/zzzmanzzz/KsanaDB/wiki/Query-Metric)
   * [Aggregation](https://github.com/zzzmanzzz/KsanaDB/wiki/Aggregation)
* [Get metric](https://github.com/zzzmanzzz/KsanaDB/wiki/Get-metric)
* [Delete metric](https://github.com/zzzmanzzz/KsanaDB/wiki/Delete-Metric)
* [Get tag value](https://github.com/zzzmanzzz/KsanaDB/wiki/Get-tag-value)
* [Get metric tags](https://github.com/zzzmanzzz/KsanaDB/wiki/Get-Metric-Tags)