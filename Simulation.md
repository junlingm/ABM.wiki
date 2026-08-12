# Simulation Class

`Simulation` is an R6 class that inherits from [Population](Population), which
in turn inherits from [Agent](Agent). A simulation therefore owns agents and
contacts, can have its own state and events, and additionally manages
transition rules and output loggers.

## Constructor

```r
Simulation$new(simulation = 0, initializer = NULL)
```

`simulation` may be:

- an integer population size;
- a list containing one initial state per agent; or
- an external pointer returned by `newSimulation()`.

When a size is supplied, `initializer(i)` returns the state of agent `i`, with
indexes starting at 1. A returned scalar is treated like a one-element list.

```r
sim1 <- Simulation$new(3, function(i) list(index = i, stage = "S"))

sim2 <- Simulation$new(list(
  list(stage = "I", age = 30),
  list(stage = "S", age = 20),
  list(stage = "S", age = 10)
))
```

## Simulation state and loggers

The simulation's own state is the preferred place for numeric values reported
over time. Initialize the values, then register each desired output column:

```r
sim$state <- list(S = 2, I = 1, R = 0)
sim$addLogger("S")
sim$addLogger("I")
sim$addLogger("R", name = "recovered")
```

The optional `name` changes the output column name. Explicit
`newStateLogger()` objects and `newCounter()` are deprecated.

## Add a transition

```r
sim$addTransition(
  rule,
  waiting.time = NULL,
  to_change_callback = NULL,
  changed_callback = NULL,
  logging = NULL
)
```

### Spontaneous transitions

A spontaneous rule has the form `from -> to` and requires a waiting time. A
numeric waiting time is interpreted as an exponential rate. It may also be a
function returning a delay, or a waiting-time object such as one returned by
`newGammaWaitingTime()`.

```r
sim$addTransition(
  "I" -> "R",
  waiting.time = 0.2,
  logging = list(dec("I"), inc("R"))
)
```

For a spontaneous transition, callbacks receive `time` and `agent`.

### Contact transitions

A contact rule describes both the initiating and contacted agents:

```r
initiator.from + contact.from -> initiator.to + contact.to ~ "contact-type"
```

The contact pattern, rather than the transition, owns the event rate:

```r
sim$addContact(newRandomMixing(rate = 0.4, type = "random"))
sim$addTransition(
  "I" + "S" -> "I" + "I" ~ "random",
  logging = list(dec("S"), inc("I"))
)
```

When the simulation has exactly one contact type, the `~ "contact-type"`
portion may be omitted. Naming the type is recommended when a model may gain
additional contact patterns.

Passing a `Contact` object after `~`, or supplying `waiting.time` to a contact
transition, is supported temporarily with a deprecation warning. A contact
type must identify exactly one applicable contact pattern.

Contact-transition callbacks receive `time`, `agent`, and `contact`.

### Callbacks and event logging

`to_change_callback` runs before a proposed change and must return `TRUE` or
`FALSE`. `changed_callback` runs after a successful state change. The event
loggers in `logging` also run only after success:

```r
logging = list(
  dec("S"),
  inc("I"),
  inc("adult_infections", filter = function(state) state$age >= 18)
)
```

The optional filter receives the final state of the initiating agent.

## Run and resume

```r
result <- sim$run(time)
result <- sim$resume(time)
```

`time` is a vector of reporting times. Both methods return a data frame whose
first column is time and whose remaining columns are registered loggers.
`run()` initializes and starts the simulation; `resume()` continues it.
