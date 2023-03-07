# Population Class

This is an R6 class that represents a population. A population is a collection of agents. There are two important tasks
for a population:
  1. to manage the agents in it
  2. to define the contact patterns of the agents
  
The contact patterns are defined by objects of the Contact class that are associated with the population. A population may have multiple  Contact objects, for example, one for random mixing, one for close contacts represented by a contact netowrk, and another for social
network.
