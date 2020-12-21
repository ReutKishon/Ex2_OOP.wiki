# This class represents the algorithmic part of the game. 
# All logical functions are implemented here.

# Methods: 

* public static void addAgentNearPokemon(int agentsNum, ArrayList<Pokemon> pokemonList, 
  game_service game, directed_weighted_graph graph): This method strategically places the 
  agents at the beginning of the game so that each agent is placed near Pokemon (if any).
  According to the edge where the Pokemon is placed, the agent is placed at the src node of 
  the edge.
  
* public static edge_data getPokemonEdgeByJson(String pokemonInfo, directed_weighted_graph 
  graph) throws JSONException : This method returns the edge where the Pokemon is placed. 
  according to the information in the json string it gets (type , position and etc)

* public static int nextNode(Scenario scenario, Agent agent): This method returns the next 
  node that the agent needs to move to, in order to eventually reach the nearest Pokemon.
  Each agent has the shortest route he has to take to reach the desired Pokemon. In this 
  method we will look in this route for the node that the agent is currently standing on 
  and therefore we will decide that the next node will be the next vertex in the route.

* public static void setFinalDestAndRoute(Scenario scenario, int src, Agent agent):
  In this method we will look for the Pokemon closest to the current agent.
  Once found, we will check if the path to this Pokemon is shorter than that of another agent 
  using the Pokemon fields that keep the minimum distance to it and the appropriate agent. If 
  the path is not shorter - then another Pokemon is selected.
  Otherwise if shorter, we will update the Agent's curr_pokemon to be this Pokemon and the the 
  path to that pokemon in route field. And in the Pokemon object we will update the minimum 
  distance fields and the Agent field to be the current agent.
  And update the previous agent to set him a new pokemon.


