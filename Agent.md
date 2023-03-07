# Agent Class

This is an R6 class that represent an agent. The key task of an agent is to maintain events, and handle them in the chronological order. Agents also maintain their states, which is a list of values. The events, when handled, operate on the state of the agent (or other
agents).

During the simulation the agent with the earliest event in the simulation is picked out, unscheduled, then its earliest event is handled, which potentially causes the state change of the agent (or another agent in the simulation). The state change is then logged by loggers that recognize the state change.

An agent itself cannot handle the event. Instead, it has to be added to a simulation (or a population that itself is added to a simulation).

## Constructor 

### Usage
```
    initialize = function(agent=NULL)
```

### Arguments
 * agent: either an external pointer to an agent such as one returned by newAgent, or a list representing the initial state for creating a new agent, or NULL (an empty state)

## Schedule an event

### Usage
```
    schedule = function(event)
```

### Argument
 * event: an object of the R6 class Event, or an external pointer  returned by newEvent

### Return value
The agent itself to chain actions.

## Unschedule an event

### Usage
```
    unschedule = function(event)
```

### Argument
 * event: an object of the R6 class Event, or an external pointer  returned by newEvent

### Return value
The agent itself to chain actions.


## Unschedule all events

### Usage
```
    clearEvents = function()
```

### Return value
The agent itself to chain actions.

## Active Fields

### State
The field ```$state``` can access or change the state of an agent

### ID
The field ```$id``` retrieves the ID of an agent. Each agent in a population gets a unique ID in the population.

### The C++ Pointer
The field ```$get``` retrieves the C++ pointer to the C++ Agent object.
