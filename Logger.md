# Logging simulation output

A simulation reports registered numeric state variables at the requested run
times. Since version 0.5, the preferred approach separates two operations:

1. `inc()` and `dec()` update simulation state after successful transitions.
2. `Simulation$addLogger()` selects simulation-state variables for output.

## Initialize and report state variables

```r
sim$state <- list(S = 990, I = 10, R = 0)
sim$addLogger("S")
sim$addLogger("I")
sim$addLogger("R", name = "recovered")
```

The optional `name` controls the returned data-frame column. The underlying
state variable must be a numeric scalar.

## Update values after transitions

Pass event loggers through a transition's `logging` argument:

```r
sim$addTransition(
  "I" -> "R",
  0.2,
  logging = list(dec("I"), inc("R"))
)
```

Each action runs once after the transition succeeds. An optional filter can
make an action conditional on the final state of the initiating agent:

```r
inc("adult_infections", filter = function(state) state$age >= 18)
```

For a contact transition, both agents have been updated before the logging
actions run, but the filter receives only the initiating agent's state.

## Custom events

`inc()` and `dec()` are transition actions; they are not general-purpose R
functions for directly changing a value. A custom event can update simulation
state through the simulation pointer:

```r
handler <- function(time, sim, agent) {
  state <- getState(sim)
  state$births <- state$births + 1
  setState(sim, state)
}
```

## Deprecated interfaces

- `newCounter()` is retained for compatibility but is deprecated. Initialize a
  simulation-state counter and update it with transition actions instead.
- Passing an explicit `newStateLogger()` object to `sim$addLogger()` is
  deprecated. Pass the state name directly, such as `sim$addLogger("I")`.
