# A Network SIR Model

This model differs from the random-mixing SIR model only in its contact
pattern. `newConfigurationModel()` samples degrees, constructs a network, and
returns all neighbors of an agent as possible contacts. The numeric contact
rate below is therefore a per-neighbor transmission rate.

```r
library(ABM)

gamma <- 0.2
beta <- 0.1333
n <- 10000
I0 <- 10

sim <- Simulation$new(n, function(i) if (i <= I0) "I" else "S")
sim$state <- list(S = n - I0, I = I0, R = 0)
sim$addLogger("S")
sim$addLogger("I")
sim$addLogger("R")

# A configuration-model network with mean degree 5.
sim$addContact(newConfigurationModel(
  rng = function(n) rpois(n, 5),
  rate = beta,
  type = "network"
))

sim$addTransition(
  "I" -> "R",
  gamma,
  logging = list(dec("I"), inc("R"))
)
sim$addTransition(
  "I" + "S" -> "I" + "I" ~ "network",
  logging = list(dec("S"), inc("I"))
)

result <- sim$run(0:100)
print(result)
```

The network is updated when agents join or leave after it has been built.
Self-loops, duplicate edges, and a final dangling stub are dropped while
pairing configuration-model stubs.
