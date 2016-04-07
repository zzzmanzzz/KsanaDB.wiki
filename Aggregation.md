# Aggregate

## Time range

## Sampling
   * time unit : time unit could be
      * ms : millisecond
      * s : second
      * m : minute
      * h : hour
      * d : day
      * w : week
      * M : month
      * y : year  

## Functions
### Time range aggreation

In these functions, the timeRange field is required
   * sum 
   * max
   * min
   * count
   * avg
   * std
      * return < 0 if no std value(i.e only single value input)

### Non time range aggression

In these functions, the timeRange field is ignored
   * raw
      * return raw data only