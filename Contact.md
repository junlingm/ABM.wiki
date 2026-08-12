# Contact Class

A contact pattern supplies the possible contacts of an agent. Each pattern is
owned by one [Population](Population), and a population may have multiple
patterns, such as random mixing, household contacts, and a social network.

Since version 0.6, a contact has two properties used when registering contact
transitions:

- `rate`: a numeric exponential rate, a function returning a waiting time, or
  a `WaitingTime` object;
- `type`: a non-empty string identifying the pattern.

Contact transitions refer to the type string. This keeps transition rules
independent of a particular `Contact` object.

## Built-in contact patterns

### Random mixing

```r
newRandomMixing(rate = NULL, type = "contact")
```

```r
sim <- Simulation$new(100)
sim$addContact(newRandomMixing(rate = 0.4, type = "random"))
```

### Configuration-model network

```r
newConfigurationModel(rng, rate = NULL, type = "contact")
```

`rng(n)` must return `n` degrees. Stubs are randomly paired; self-loops,
duplicate edges, and a final unmatched stub are dropped.

```r
sim <- Simulation$new(100)
sim$addContact(newConfigurationModel(
  rng = function(n) rpois(n, 5),
  rate = 0.1,
  type = "network"
))
```

Adding the same contact object to a population more than once is a no-op.

## Defining an R contact pattern

Subclass `Contact` and call the parent constructor with the rate and type:

```r
MyContact <- R6::R6Class(
  "MyContact",
  inherit = Contact,
  public = list(
    initialize = function(rate, type = "custom") {
      super$initialize(rate = rate, type = type)
    },
    build = function() {},
    contact = function(time, agent) list(),
    addAgent = function(agent) {},
    remove = function(agent) {}
  )
)
```

The overridable methods are:

- `build()`: finish constructing the pattern after it is attached;
- `contact(time, agent)`: return a list of borrowed agent pointers;
- `addAgent(agent)`: incorporate an agent added after attachment;
- `remove(agent)`: remove an agent that leaves the population.

During `build()`, the inherited private field `private$population` contains a
borrowed pointer to the attached population. Agent pointers supplied to these
callbacks are also borrowed: store them only while their population membership
remains valid.

## Active fields

- `$type` returns the contact type.
- `$get` returns the underlying C++ external pointer.
- `$attached` reports whether the contact is currently attached.

An R contact object is retained by its population for as long as it is
attached, so dropping the caller's R variable does not destroy an active
contact pattern.
