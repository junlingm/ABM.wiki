# Population Class

`Population` is an R6 class that owns agents and their contact patterns. It
inherits from [Agent](Agent), so a population may also have state and events.
Populations can be nested to represent groups such as households, schools, or
geographic patches.

## Constructor

```r
Population$new(population = 0, initializer = NULL)
```

`population` may be an integer size, a list containing one initial state per
agent, or an external pointer returned by `newPopulation()`.

With a numeric size, `initializer(i)` is called with one-based indexes:

```r
population <- Population$new(
  3,
  function(i) list(index = i, stage = "S")
)
```

A list initializer assigns its elements by position:

```r
population <- Population$new(list(
  list(stage = "I", age = 30),
  list(stage = "S", age = 20),
  list(stage = "S", age = 10)
))
```

A scalar state is treated like a one-element list.

## Add an agent or subpopulation

```r
population$addAgent(agent)
```

`agent` may be an R6 `Agent`/`Population` or an appropriate external pointer.
If it already belongs to another population, it leaves the former owner before
joining the new one. Adding a population to itself or one of its descendants
is rejected.

An agent can leave its current population with `agent$leave()` or
`leave(agent_pointer)`.

## Add a contact pattern

```r
population$addContact(contact)
```

`contact` may be a built-in contact pointer or an R6 [Contact](Contact). Adding
the same contact object twice is a no-op. Contacts belonging to nested
populations are registered automatically up the population hierarchy and are
deregistered when the subpopulation leaves.

## Access agents

```r
population$size
population$agent(i)
population$setState(i, state)
```

Indexes start at 1. `$agent(i)` returns a borrowed external pointer whose
validity follows that agent's current population membership.

## Low-level constructor

```r
newPopulation(n, initializer = NULL)
```

`n` has the same numeric-or-list behavior as the R6 constructor and returns an
external pointer to the C++ population object.
