# ABM: Agent-Based Model Simulation Framework

ABM is a continuous-time, event-driven framework for agent-based models in R.
Agent states are R lists, interactions are supplied by contact patterns, and
state transitions schedule and handle events in chronological order.

## Core objects

- An [Agent](Agent) owns a state and a calendar of events.
- A [Population](Population) owns agents and contact patterns. Populations may
  be nested.
- A [Contact](Contact) supplies the possible contacts of an agent and owns the
  waiting-time distribution for those contact events.
- A [Simulation](Simulation) is a population with a simulation engine,
  transition rules, simulation-level state, and output loggers.

## Current modeling workflow

1. Create a `Simulation`, either from a population size and initializer or
   from a list containing one initial state per agent.
2. Initialize numeric simulation-state variables used for output.
3. Add output columns with `sim$addLogger("state")`.
4. Add contact patterns with their rates and type names.
5. Add spontaneous and contact transition rules. Use `inc()` and `dec()` in a
   rule's `logging` argument to update simulation-state variables when the
   transition succeeds.
6. Run the simulation at the desired reporting times.

```r
library(ABM)

n <- 10000
I0 <- 10
beta <- 0.4
gamma <- 0.2

sim <- Simulation$new(n, function(i) if (i <= I0) "I" else "S")
sim$state <- list(S = n - I0, I = I0, R = 0)
sim$addLogger("S")
sim$addLogger("I")
sim$addLogger("R")

sim$addContact(newRandomMixing(rate = beta, type = "random"))
sim$addTransition(
  "I" + "S" -> "I" + "I" ~ "random",
  logging = list(dec("S"), inc("I"))
)
sim$addTransition(
  "I" -> "R",
  gamma,
  logging = list(dec("I"), inc("R"))
)

result <- sim$run(0:100)
```

Before version 0.5, examples commonly used `newCounter()`, explicit
`newStateLogger()` objects, contact objects in transition formulas, and rates
on contact transitions. These forms remain temporarily available with
deprecation warnings. New code should use the interface above.

## Examples

1. [An SIR model using the Gillespie method](Gillespie-SIR)
2. [An agent-based SEIR model](Agent-SEIR)
3. [A multi-group SEIR model](Agent-Multigroup)
4. [A contact-network SIR model](Agent-Network-SIR)
5. [Contact tracing in an SIR model](Contact-Tracing-SIR)
6. [A household SEIR model](Household-SEIR)
7. [An SIR model with births and deaths](SIR-Births-Deaths)

## Releases

- [Version 0.6](https://github.com/junlingm/ABM/tree/0.6)
- [Version 0.5.1](https://github.com/junlingm/ABM/releases/tag/v0.5.1)
- [Version 0.5.0](https://github.com/junlingm/ABM/releases/tag/v0.5.0)
- [Version 0.4.4](https://github.com/junlingm/ABM/releases/tag/v0.4.4)
