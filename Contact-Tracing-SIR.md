# Contact Tracing in an SIR Model

This model records contacts made by infectious agents, diagnoses infections,
and traces contacts of diagnosed cases. The contact rate and transmission
probability are separate: `beta` controls how often contacts occur, while
`susceptibility` controls whether a contact transmits infection.

## Parameters and initialization

```r
library(ABM)

N <- 10000
I0 <- 20
p <- 0.2
beta <- 0.8
susceptibility <- 0.5
gamma <- 0.1
tau <- 0.15
theta <- 1
quarantine_period <- 14

sim <- Simulation$new(N, function(i) {
  list(if (i <= I0) "I" else "S", contact_ids = integer())
})
sim$state <- list(
  S = N - I0, I = I0, T = 0, X = 0, Q = 0, R = 0
)
for (name in names(sim$state))
  sim$addLogger(name)

sim$addContact(newRandomMixing(rate = beta, type = "random"))
```

Contact callbacks receive borrowed external pointers. These pointers expire
when the callback returns, so the model stores stable agent IDs rather than R
external-pointer objects. This example has no migration or deaths, so initial
IDs can be resolved with `sim$agent(id)` later.

## Transitions and callbacks

```r
sim$addTransition(
  "Q" -> "S",
  function(time) quarantine_period,
  logging = list(dec("Q"), inc("S"))
)
sim$addTransition(
  "I" -> "R",
  gamma,
  logging = list(dec("I"), inc("R"))
)
sim$addTransition(
  "I" -> "T",
  tau,
  logging = list(dec("I"), inc("T"))
)

sim$addTransition(
  "I" + "S" -> "I" + "I" ~ "random",
  to_change_callback = function(time, agent, contact) {
    agent_state <- getState(agent)
    agent_state$contact_ids <- unique(c(
      agent_state$contact_ids,
      getID(contact)
    ))
    setState(agent, agent_state)

    contact_state <- getState(contact)
    contact_state$contact_ids <- unique(c(
      contact_state$contact_ids,
      getID(agent)
    ))
    setState(contact, contact_state)

    runif(1) < susceptibility
  },
  logging = list(dec("S"), inc("I"))
)
```

Tracing changes contacted agents directly rather than through a transition, so
the callback also adjusts the simulation counters explicitly:

```r
change_count <- function(from, to) {
  counts <- sim$state
  counts[[from]] <- counts[[from]] - 1
  counts[[to]] <- counts[[to]] + 1
  sim$state <- counts
}

sim$addTransition(
  "T" -> "X",
  theta,
  changed_callback = function(time, agent) {
    for (id in getState(agent)$contact_ids) {
      contact <- sim$agent(id)
      if (runif(1) >= p)
        next

      if (matchState(contact, "S")) {
        setState(contact, "Q")
        change_count("S", "Q")
      } else if (matchState(contact, "I")) {
        setState(contact, "T")
        change_count("I", "T")
      }
    }
  },
  logging = list(dec("T"), inc("X"))
)
```

For models with migration or removal, store a model-level identifier and use a
registry that resolves it to a current agent instead of assuming ID equals
population index.

## Run the simulation

```r
result <- sim$run(0:200)
print(result)
```

## Reference

Bednarski S, Cowen LLE, Ma J, Philippsen T, van den Driessche P, Wang M.
“A contact tracing SIR model for randomly mixed populations.” *Journal of
Biological Dynamics* 16 (2022): 859–879.
