# A Multi-Group SEIR Model

This example has two agent-state domains: the unnamed disease stage and the
named `group`. The four entries of `beta` describe transmission rates from an
infectious agent in group `i` to a susceptible agent in group `j`.

```r
library(ABM)

beta <- matrix(c(0.4, 0.2, 0.2, 0.3), nrow = 2, byrow = TRUE)
gamma <- 0.2
sigma <- 0.5
N <- 10000
I0 <- 20

sim <- Simulation$new(N, function(i) {
  list(if (i <= I0) "I" else "S", group = (i - 1) %% 2 + 1)
})
```

## Group-specific output

```r
initial_infectious <- c(
  sum(seq_len(I0) %% 2 == 1),
  sum(seq_len(I0) %% 2 == 0)
)
group_size <- c(
  sum(seq_len(N) %% 2 == 1),
  sum(seq_len(N) %% 2 == 0)
)

sim$state <- list(
  S1 = group_size[1] - initial_infectious[1],
  S2 = group_size[2] - initial_infectious[2],
  E1 = 0, E2 = 0,
  I1 = initial_infectious[1], I2 = initial_infectious[2],
  R1 = 0, R2 = 0
)

for (name in names(sim$state))
  sim$addLogger(name)
```

Filters let the spontaneous rules update the appropriate group counters:

```r
is_group_1 <- function(state) state$group == 1
is_group_2 <- function(state) state$group == 2

sim$addTransition(
  "E" -> "I",
  sigma,
  logging = list(
    dec("E1", is_group_1), inc("I1", is_group_1),
    dec("E2", is_group_2), inc("I2", is_group_2)
  )
)
sim$addTransition(
  "I" -> "R",
  gamma,
  logging = list(
    dec("I1", is_group_1), inc("R1", is_group_1),
    dec("I2", is_group_2), inc("R2", is_group_2)
  )
)
```

## Group-specific contact rates

Contact rates now belong to contact patterns. Because the four group pairs
have different rates, create one named contact pattern for each pair:

```r
for (i in 1:2) {
  for (j in 1:2) {
    type <- paste0("group-", i, "-", j)
    sim$addContact(newRandomMixing(rate = beta[i, j], type = type))

    from_i <- list("I", group = i)
    to_i <- list("I", group = i)
    from_j <- list("S", group = j)
    to_j <- list("E", group = j)

    sim$addTransition(
      from_i + from_j -> to_i + to_j ~ type,
      logging = list(
        dec(paste0("S", j)),
        inc(paste0("E", j))
      )
    )
  }
}
```

Each rule has a distinct contact type because one contact object cannot own
multiple rates. The rule still checks both agents' group states before making
the change.

## Run the simulation

```r
result <- sim$run(0:250)
print(result)
```
