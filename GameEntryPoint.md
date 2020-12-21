In this class we activate the game.

# Methods:

* moveAgents(game_service game) : move the agents to their destinations by game.move(). 
 game.move() returns the status of the agents (position and etc) in json string.
 according to that string we update the agents object in Scnerio. 
 and we update the pokemons using game.getPokemons().
 In this method we call to setGamesNextAgentsDestination(game) in order to set the next agents 
 destination. 


* setGamesNextAgentsDestination(game) : Every agent has curr_pokemon field. means his final 
 destination pokemon. if curr_pokemon of an agent is null or an agent has reached his pokemon 
 destination-  we need to set him a new pokemon. so we call the method 
 setFinalDestAndRoute(scenario, agent.getCurrentSrc(), agent) in game_Algo.
 If agent has pokemon destination - if his current_dest equals to -1: we find the next node it 
 needs to move to by nextNode method in game_Algo.  and set it by                 
 game.chooseNextEdge(agent.getId(), dest).

 



