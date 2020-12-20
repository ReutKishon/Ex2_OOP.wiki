This class represents the agents that supposed to collect the pokemons during the game. 

The number of agents depends on the specific scenario.

There is a limited time for the agents to get as many points as possible in the game!

We are positioning the agents wisely on the graph close as possible to the pokemons - for high-score.

# Fields:
    id - the agent's id.
    currentSrc - the node key the agent is currently on.
    currentDest - the node key the agent will move to.
    Point3D pos - the position of the agent.
    double value - the points the agent has collected so far.
    double speed- the agent's speed.


Constructors for Agent class:

    public Agent(String s)  - our constructor gets Json string that contains the agent's info.
    In this method we extract the info to the corresponding fields.

## Methods:
setters and getters of the fileds.



