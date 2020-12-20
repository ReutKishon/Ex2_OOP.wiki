This class represents the pokemon that the robot is supposed to collect during the game.

note: each pokemon has different score

# Fields:
 type - the type of the pokemon which tells what direction of the edge the pokimon is laying.

 Point3D pos - pokemon's location.

 value - the value of the pokemon (worth).

 edge_data edge - the edge that the pokemon is laying on.


# Constructor:

   public Pokemon(String s, directed_weighted_graph graph) -
   our constructor gets Json string that contains the pokemon's info.
   In this method we extract the info to the corresponding fields. and also gets graph in order 
   to calculate the edge that the pokemon is laying on.


# Methods:
setters and getters of the fields.