## Dijkstra’s shortest path algorithm


# Introduction

Edsger Wybe Dijkstra was a Dutch scientist, programmer, software engineer and early pioneer in computing science. The Dijkstra's algorithm was published in 1959.

The goal of the algorithm is to find the shortest path from a source to the vertices in a graph.
Dijkstra's algorithm runs in time O(|E|+|V|\log |V|), V represents the number of vertices and E is the number of edges.

# Animation of the algorithm



# Understand the algorithm 

We use two sets (1) and (2):
* the first one has the vertices which are in the shortest path tree
* the other one contains the vertices which are not in the shortest path tree yet
To build a Dijkstra's algorithm we need to integrate each vertex after vertex (in the second set) which has the shortest distance from the source.

Here are the steps used in the Dijsktra:
1. Creation of a set (1) in which the vertices used in the algorithm will be included. These vertices are the necessary one to "build" the shortest path in the graph.
2. We put a "distance" value for each vertex. The source's "distance" is 0. Obviously, the distance between the source and the source is null. The root is our starting point. 
3. While the set doesn't include all of the vertices, we choose a vertex A (from the set (2) and with a minimal "distance" value) and we include it in the set (1). 
4. Now we need to update the "distance" value of all adjacent vertices of our vertex A browsing all adjacent vertices: for each of them, if the sum of the "distance" value of A (from the root) and weight of edge [A -> adjacent vertex], is less than the distance value of the adjacent vertex, then update the distance value of the adjacent vertex. 
