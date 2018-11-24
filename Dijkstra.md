#  Dijkstra’s shortest path algorithm

The goal of the algorithm is to find the shortest path from a source to the vertices in a graph.
We use two sets:
* the first one has the vertices which are in the shortest path tree
* the other one contains the vertices which are not in the shortest path tree yet
To build a Dijkstra's algorithm we need to integrate each vertex after vertex (in the second set) which has the shortest distance from the source.