## This class is dealing with complicated algorithms like:  shortest path, is connected , copy, save and load from json file.

Graph_Algo implements the interface graph_algorithms

# What is shortest path problem?
The problem of finding a path between two nodes in a graph such that the sum of the weights of its constituent edges is minimized. We've decided to use Dijkstra's algorithm to solve it.

# What is strongly connected problem?
A graph is said to be strongly connected or diconnected if every node is reachable from every other node.

# For more information about our data stracture, you can click the links below:

for Dijkstra - https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm

for connectivity of the graph - https://en.wikipedia.org/wiki/Connectivity_(graph_theory)

## Graph_Algo functions:

init(directed_weighted_graph g) - Init the graph on which this set of algorithms operates on.

graph copy() - Compute a deep copy of this graph.

init(String file_name) - The method saves the graph to a file.

save(String file) - Saves this weighted (directed) graph to the given file name - in JSON format.

load(String file) - This method load a graph to this graph algorithm. if the file was successfully loaded - the underlying graph of this class will be changed (to the loaded one), in case the graph was not loaded the original graph should remain "as is".

isConnected() - Returns true if and only if there is a valid path from EVREY node to each other node.

shortestPathDist(int src, int dest) - returns the length of the shortest path between src to dest.

List<node_data> shortestPath(int src, int dest) - returns the the shortest path between src to dest - as an ordered List of nodes.



