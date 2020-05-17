# Multi scenario 15-May-2020 meeting notes

## Current Pynsim structure 


![pynsim](https://user-images.githubusercontent.com/3767327/82147550-79b18b00-9847-11ea-9c8d-9ded9087b219.png)


The current implementation of Pynsim allows the user to:

1. Define a set of Nodes and Links, eventually grouped by Institutions, all together interconnected by a Network.
The Pynsim Components (Nodes, Links, Networks and Institutions) can be subclassed to create bespoke Classes and Objects to be used inside the users models

2. Subclass the Engine class defining one or more engines that can manipulate the network’s components, nodes and links, altering hence then network status.

3. Define a simulation, passing variables and scenarios to the components defined in step 1, and assigning the engines defined in 2, and then running the engines in order.

All together the simulation runs the engines in a predefined order, the same order of the adding, which will operate over the defined components using the passed variables and scenarios.
