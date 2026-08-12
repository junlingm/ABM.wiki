# A Household SEIR Model

This example combines random mixing with a contact pattern implemented in R.
Every household member is a possible contact, so the household rate is a
per-pair rate. The random-mixing rate is per initiating agent.

## Define a household contact

An R contact subclass calls `super$initialize()` with its rate and type,
builds its structure when attached, and returns borrowed agent pointers from
`contact()`.

```r
Household <- R6::R6Class(
  "Household",
  inherit = Contact,
  public = list(
    initialize = function(rng, rate, type = "household") {
      super$initialize(rate = rate, type = type)
      private$rng <- rng
    },

    build = function() {
      n <- getSize(private$population)
      private$households <- list()
      private$household_by_id <- list()

      next_agent <- 1
      household_id <- 1
      while (next_agent <= n) {
        size <- max(1L, as.integer(private$rng()))
        members <- list()
        for (j in seq_len(size)) {
          if (next_agent > n)
            break
          member <- getAgent(private$population, next_agent)
          members[[length(members) + 1L]] <- member
          private$household_by_id[[as.character(getID(member))]] <- household_id
          next_agent <- next_agent + 1
        }
        private$households[[household_id]] <- members
        household_id <- household_id + 1
      }
    },

    contact = function(time, agent) {
      household_id <- private$household_by_id[[as.character(getID(agent))]]
      private$households[[household_id]]
    }
  ),
  private = list(
    rng = NULL,
    households = NULL,
    household_by_id = NULL
  )
)
```

For a model that adds or removes agents after construction, also implement
`addAgent()` and `remove()` to keep these household tables synchronized.

## Build the simulation

```r
library(ABM)

latent_wait <- newGammaWaitingTime(5, 1)
infectious_wait <- newGammaWaitingTime(5, 1)
beta_random <- 0.05
beta_household <- 0.1
n <- 10000
I0 <- 10

sim <- Simulation$new(n, function(i) if (i <= I0) "I" else "S")
sim$state <- list(S = n - I0, E = 0, I = I0, R = 0)
sim$addLogger("S")
sim$addLogger("E")
sim$addLogger("I")
sim$addLogger("R")

sim$addContact(newRandomMixing(
  rate = beta_random,
  type = "random"
))
sim$addContact(Household$new(
  rng = function() rpois(1, 7) + 1,
  rate = beta_household,
  type = "household"
))

sim$addTransition(
  "E" -> "I",
  latent_wait,
  logging = list(dec("E"), inc("I"))
)
sim$addTransition(
  "I" -> "R",
  infectious_wait,
  logging = list(dec("I"), inc("R"))
)
sim$addTransition(
  "I" + "S" -> "I" + "E" ~ "random",
  logging = list(dec("S"), inc("E"))
)
sim$addTransition(
  "I" + "S" -> "I" + "E" ~ "household",
  logging = list(dec("S"), inc("E"))
)

result <- sim$run(0:300)
print(result)
```
