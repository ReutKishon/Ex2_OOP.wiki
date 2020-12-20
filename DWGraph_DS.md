* DWGraph_DS implements the interface graph.

## About the graph:
 Our graph is a weighted directed graph.

#weighted graph definition: A graph having a weight, or number, associated with each edge. in this project we require all weights to be non negative.

#directed graph definition: A graph that is made up of a set of vertices connected by edges, where the edges have a direction associated with them.

## DWGraph_DS functions:

1. getNode(int key) - Returns the node_data by the key, null if none.

2. getEdge(int src, int dest) - Returns the data of the edge (src,dest), null if none.

3. addNode(node_data n) - Adds a new node to the graph with the given node_data.

4. connect(int src, int dest, double w) - Connects an edge with weight w between node src to node dest.

5. Collection<node_data> getV() - This method returns a pointer (shallow copy) for the  
   collection representing all the nodes in the graph.

6. Collection<edge_data> getE(int node_id) - This method returns a pointer (shallow copy) for 
   the collection representing all the edges getting out of the given node (all the edges 
   starting (source) at the given node).

7. node_data removeNode(int key) - Deletes the node (with the given ID) from the graph - and 
   removes all edges which starts or ends at this node.

8. edge_data removeEdge(int src, int dest) - Deletes the edge from the graph.

9. nodeSize() - Returns the number of vertices (nodes) in the graph.

10. edgeSize() - Returns the number of edges. 

11. getMC() - return the Mode Count - for testing changes in the graph.