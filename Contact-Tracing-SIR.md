# A SIR Model for Contact Tracing

## Contact Tracing

## Parameter values

```r
  N=10000
  p = 0.2
  beta = 0.4
  gamma = 0.1
  tau = 0.15
  I0 = 20
  theta = 10
```
## Initialize the simulation

```r
  sim = Simulation$new(N, function(i) {
    list(if (i<I0) "I" else "S", contacts=list())
  })
  sim$addLogger(newCounter("1S", "S"))
  sim$addLogger(newCounter("2I", "I"))
  sim$addLogger(newCounter("3T", "T"))
  sim$addLogger(newCounter("4X", "X"))
  sim$addLogger(newCounter("5R", "R"))
  m = newRandomMixing()
  sim$addContact(m)
```

## Transitions and callbacks

```r
  sim$addTransition("I"->"R", gamma)
  sim$addTransition("I"->"T", tau)
  sim$addTransition(
    "I" + "S" -> "I" + "I" ~ m, beta,
    changed_callback = function(time, agent, contact) { 
      sa = getState(agent)
      sa$contacts = c(sa$contacts, contact)
      sc = getState(contact)
      sc$contacts = c(sc$contacts, agent)
      setState(agent, sa)
      setState(contact, sc)
    })
  sim$addTransition(
    "T"->"X", theta, 
    changed_callback = function(time, agent) {
      for (c in getState(agent)$contacts) {
        if (matchState(c, "I") && runif(1) < p) {
          setState(c, "T")
        }
      }
    })
```

## Run the simulation

```
result = sim$run(0:200)
print(result)
```
