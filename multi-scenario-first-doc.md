# Multi scenario 15-May-2020 meeting notes

## Current Pynsim structure 


![pynsim](https://user-images.githubusercontent.com/3767327/82147550-79b18b00-9847-11ea-9c8d-9ded9087b219.png)


The current implementation of Pynsim allows the user to:

1. Define a set of Nodes and Links, eventually grouped by Institutions, all together interconnected by a Network.
The Pynsim Components (Nodes, Links, Networks and Institutions) can be subclassed to create bespoke Classes and Objects to be used inside the users models

2. Subclass the Engine class defining one or more engines that can manipulate the network’s components, nodes and links, altering hence then network status.

3. Define a simulation, passing variables and scenarios to the components defined in step 1, and assigning the engines defined in 2, and then running the engines in order.

All together the simulation runs the engines in a predefined order, the same order of the adding, which will operate over the defined components using the passed variables and scenarios.

## Usage of Pynsim
Actually the usage of Pynsim in the group is Hybrid, and this is what I got from the meeting.

1. The user defines a model:
The engines/models will contain both code and data (variables and scenarios). 
The nodes are bespoken designed inside the model itself without using the Pynsim components.
The model defines nodes using Pynsim components JUST as a sharing (input/output) area for data. 
These nodes are used to store the result of any engine elaboration to be passed the relatively following engine. 

2. The engines are inter-dependant but the interaction is not necessary unidirectional and cannot be predetermined with just an array ordering.

3. They tried implementing multiscenario with their current architecture: every model/engine contains internally all the matrix of the data of the first engine multiplied by the second by the third and so on. Because every engine is indipendently developed, they faced problems in mantaining this structure coherent betweem multiple iterations because the matrix continues to grow up in dimensions at every iteration even if not needed.

### Moea

In the single scenario configuration, this system allows them to provide different variables values at every iteration, whilst using the same scenario in every iteration. This allows the system to find a local best solution comparing the result.
To improve performances, the library splits every single instance of simulation on different threads, using potentially all the available threads.
In this situation parallelizing multi-scenario execution becomes not possible because the MOEA already uses all the HW resources.

A multiscenario controller, that acts as a master controller to run indipendent simulations, is not therefore what they are in need.

