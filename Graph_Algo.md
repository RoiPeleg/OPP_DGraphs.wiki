### init(graph g)
gets a graph for initiation, sets it's core of operations on it.

### init(String file_name)
gets a java stream file on a graph and init the graph of this class with it.

### voidsave(String file_name)
save this graph to a java stream file.

### boolean isConnected()
return if every vertex is reachable from every other vertex.

### shortestPathDist(int src, int dest)
given source and destination, returns the weight of the shortest path between this source and destination. if there isn't a path the function returns **Double max value as infinity**.

shortestPath(int src, int dest):
gets the source and destination and returns the shortest path between this source and destination - as an ordered List of nodes.

TSP(List targets):
computes a relatively short path which visit each node in the targets List. Note: this is NOT the classical traveling salesman problem, as you can visit a node more than once, and there is no need to return to source node - just a simple path going over all nodes in the list. if the graph is not connected the function return null. this algorithm used the greedy method and pick the closes vertex to be the next vertex to visit.

copy():
returns a copy of the graph.