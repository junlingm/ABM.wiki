# Simulation Class

```Simulation``` is an R6 class Create and represent a C++ Simulation object. It inherits the [Population](Population) class. So a simulation manages agents and their contact. Thus, the class also inherits the  [Agent](Angent) class. So a simulation can have its own state, and events attached  (scheduled) to it. 

In addition, it also manages all the transitions, using its ```addTransition``` method. ASt last, it maintains loggers, which record (or count) the state changes, and report their values at specified times. 

## Constructor

### Usage

```
    initialize = function(simulation = NULL, size=0)
```

### Arguments
 * simulation: an external pointer pointing to a simulation object. If not NULL, it wraps an external pointer. If it is NULL, it will
create an object then wraps it. If it is a numeric value, then it is equivalent to size=simulation and simulation=NULL 
 * size: the population size, a nonnegative integer

## Run the simulation

### Usage

```
    run = function(time)
```

### Argument
 * time: the time points to return the logger values.

### Return value
a list of numeric vectors, with time and values reported by all logger.

### Details
The returned list can be coerced into a data.frame object
which first column is time, and other columns are logger results, 
each row corresponds to a time point. 

The Simulation object first collect and log the states from all 
agents in the simulation, then set the current time to the time of 
the first event, then call the resume method to actually run it.

## Resume a simulation

Continue running the simulation after a call to ```$run``` or ```$resume``` method.

### Usage

```
    resume = function(time)
```

The parameters and the return value are the same as the ```$run``` method above. See also the details sections above.

