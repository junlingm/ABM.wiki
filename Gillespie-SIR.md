# Simulate an SIR Model with the Gillespie Method

This example uses the general event engine directly rather than agent state
transitions. The simulation object itself stores the three compartment counts.

```r
library(ABM)

N <- 10000
I0 <- 10
beta <- 0.4
gamma <- 0.2

wait_exp <- function(rate) if (rate == 0) Inf else rexp(1, rate)

sim <- Simulation$new()
sim$state <- list(S = N - I0, I = I0, R = 0)
sim$addLogger("S")
sim$addLogger("I")
sim$addLogger("R")
```

When one event changes the system state, both previously scheduled Gillespie
events become invalid. The following function clears and resamples them:

```r
reschedule <- function(time, agent) {
  clearEvents(agent)
  state <- getState(agent)

  infection_time <- time + wait_exp(beta * state$I * state$S / N)
  schedule(agent, newEvent(infection_time, handle_infection))

  recovery_time <- time + wait_exp(gamma * state$I)
  schedule(agent, newEvent(recovery_time, handle_recovery))
}

handle_infection <- function(time, sim, agent) {
  state <- getState(agent)
  state$S <- state$S - 1
  state$I <- state$I + 1
  setState(agent, state)
  reschedule(time, agent)
}

handle_recovery <- function(time, sim, agent) {
  state <- getState(agent)
  state$I <- state$I - 1
  state$R <- state$R + 1
  setState(agent, state)
  reschedule(time, agent)
}
```

An R event handler receives the current `time`, a borrowed pointer to the
`Simulation`, and a borrowed pointer to the agent owning the event. Those
pointers are valid only during the callback.

```r
reschedule(0, sim$get)
result <- sim$run(0:100)
print(result)
```
