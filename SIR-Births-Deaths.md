# An SIR Model with Births and Deaths

Agents may join, leave, or move between populations. This example uses custom
events for constant-rate births and individual natural deaths, while disease
changes use transition rules.

## Parameters and simulation

```r
library(ABM)

gamma <- 0.2
beta <- 0.4
n <- 10000
mu <- 0.01
lambda <- 100
I0 <- 5

sim <- Simulation$new(n, function(i) if (i <= I0) "I" else "S")
sim$state <- list(S = n - I0, I = I0, R = 0)
sim$addLogger("S")
sim$addLogger("I")
sim$addLogger("R")
```

## Keep counters synchronized in custom events

`inc()` and `dec()` are transition actions. Births and deaths are custom
events, so their handlers update simulation state directly:

```r
change_count <- function(sim, name, change) {
  state <- getState(sim)
  state[[name]] <- state[[name]] + change
  setState(sim, state)
}

death_handler <- function(time, sim, agent) {
  stage <- getState(agent)[[1]]
  change_count(sim, stage, -1)
  leave(agent)
}

schedule_death <- function(agent, birth_time) {
  schedule(
    agent,
    newEvent(birth_time + rexp(1, mu), death_handler)
  )
}

birth_event <- function(time) {
  newEvent(time + rexp(1, lambda), function(time, sim, agent) {
    newborn <- newAgent("S")
    addAgent(sim, newborn)
    change_count(sim, "S", 1)
    schedule_death(newborn, time)
    schedule(agent, birth_event(time))
  })
}
```

Schedule a death for each initial agent and the first birth event:

```r
for (i in seq_len(n))
  schedule_death(sim$agent(i), 0)

sim$schedule(birth_event(0))
```

`setDeathTime()` remains convenient when no output counter needs to be updated
at death. A custom death event is used here because it can decrement the
appropriate counter before the agent leaves.

## Disease dynamics

```r
sim$addContact(newRandomMixing(rate = beta, type = "random"))
sim$addTransition(
  "I" -> "R",
  gamma,
  logging = list(dec("I"), inc("R"))
)
sim$addTransition(
  "I" + "S" -> "I" + "I" ~ "random",
  logging = list(dec("S"), inc("I"))
)

result <- sim$run(0:200)
print(result)
```

When an agent leaves, its pending transition and contact events are
unscheduled, so later events cannot retain a destroyed population owner.
