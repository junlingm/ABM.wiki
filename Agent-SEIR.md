# An Agent-Based SEIR Model

This example uses the current interface introduced in version 0.5 and refined
in version 0.6.

## Parameters and initial state

```r
library(ABM)

beta <- 0.4
sigma <- 0.5
gamma <- 0.2
n <- 10000
I0 <- 5

sim <- Simulation$new(n, function(i) if (i <= I0) "I" else "S")
```

A scalar initializer result is treated like a one-element state list. The
initializer receives one-based agent indexes.

## Simulation counters and output

State counts are numeric variables in the simulation's own state. Registering
a state name makes it an output column:

```r
sim$state <- list(S = n - I0, E = 0, I = I0, R = 0)
sim$addLogger("S")
sim$addLogger("E")
sim$addLogger("I")
sim$addLogger("R")
```

Each transition below uses `inc()` and `dec()` to update these counts after a
successful state change.

## Contact pattern

The random-mixing contact owns the transmission waiting time. A numeric rate
uses an exponential waiting-time distribution. The type name associates the
contact transition with this pattern.

```r
sim$addContact(newRandomMixing(rate = beta, type = "random"))
```

## Transitions

```r
sim$addTransition(
  "E" -> "I",
  sigma,
  logging = list(dec("E"), inc("I"))
)
sim$addTransition(
  "I" -> "R",
  gamma,
  logging = list(dec("I"), inc("R"))
)
sim$addTransition(
  "I" + "S" -> "I" + "E" ~ "random",
  logging = list(dec("S"), inc("E"))
)
```

The first two rules are spontaneous transitions and therefore supply their
waiting times directly. The contact rule gets its waiting time from the
`"random"` contact pattern.

## Time-dependent contact rate

A contact rate may instead be a function of the current time. The function
returns a waiting time, not an absolute event time. Here transmission is
reduced by a factor `p` at time `T`:

```r
T <- 15
p <- 0.5

beta_wait <- function(time) {
  if (time >= T)
    return(rexp(1, beta * p))

  wait <- rexp(1, beta)
  if (time + wait <= T)
    wait
  else
    T - time + rexp(1, beta * p)
}

sim$addContact(newRandomMixing(
  rate = beta_wait,
  type = "controlled-random"
))
sim$addTransition(
  "I" + "S" -> "I" + "E" ~ "controlled-random",
  logging = list(dec("S"), inc("E"))
)
```

Use this controlled contact in place of the constant-rate contact and rule,
not in addition to them.

## Run the simulation

```r
result <- sim$run(0:200)
print(result)
```
