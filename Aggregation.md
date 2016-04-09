# Aggregate

## Time range

## Sampling
   In the output, the aggregated value will be assigned at the sampling start time.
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

In these functions, the sampling field is required
   * sum 
   * max
   * min
   * first
   * last
   * count
   * avg
   * std
      * return < 0 if no std value(i.e only single value input)

### Non time range aggression

In these functions, the sampling field is ignored
   * raw
      * return raw data only