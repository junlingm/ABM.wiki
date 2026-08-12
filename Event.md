# Event Class

An event has an absolute event time and a handler. It can be created as an R6
`Event` or, with less overhead inside callbacks, by `newEvent()`.

```
Event$new(time, handler)
newEvent(time, handler)
```

The handler receives three arguments:

- `time`: the current simulation time;
- `sim`: a borrowed external pointer to the simulation;
- `agent`: a borrowed external pointer to the agent that owns the event.

The return value is ignored. Borrowed pointers should not be retained after
the callback returns.

## Schedule and unschedule

```
schedule(agent, event)
unschedule(event)
clearEvents(agent)
```

R6 agents also provide `$schedule()` and `$clearEvents()` methods.

## Example

This recurring event increments a numeric state variable on the simulation:

```r
library(ABM)

handler <- function(time, sim, agent) {
  state <- getState(sim)
  state$counter <- state$counter + 1
  setState(sim, state)
  schedule(agent, newEvent(time + 0.1, handler))
}

sim <- Simulation$new()
sim$state <- list(counter = 0)
sim$addLogger("counter")
sim$schedule(Event$new(0, handler))

result <- sim$run(0:10)
print(result)
```

Reporting at a time point occurs before an event at that exact time. Floating
point representation may also place repeated `0.1` increments just before or
after an integer reporting time.
