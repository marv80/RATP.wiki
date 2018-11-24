###  Dijkstra’s shortest path algorithm


# Introduction

Edsger Wybe Dijkstra was a Dutch scientist, programmer, software engineer and early pioneer in computing science. He started working on the Dijkstra's algorithm in 1956 and this was published in 1959.

The goal of the algorithm is to find the shortest path from a source to the vertices in a graph.
Dijkstra's algorithm runs in time O(|E|+|V| log |V|), V represents the number of vertices and E is the number of edges.


# Animation of the algorithm

![dijkstras_progress_animation](https://user-images.githubusercontent.com/44749109/48971103-cf6ff300-f015-11e8-97c2-c0349f5e9899.gif)

The original goal of this animation was to solve a robot motion planning problem but it can illustrate perfectly how the Dijkstra's algorithm works.
The goal is to find the shortest way from the start node in the lower left corner in red to the node on the upper right corner in green. The open nodes represent the unvisited nodes and the filled nodes are those which are visited. More the color is greener, more the distance is closer. 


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


# An exemple to improve understanding

Here is the exemple that we will study:

![dijkstra_animation1](https://user-images.githubusercontent.com/44749109/48971180-a8fe8780-f016-11e8-9502-c59d327bf2c8.gif)

We are finding the shortest path between the node a and the node b.
The first step is to evaluat the distance value from the root to the three adjacent nodes: 
* [1] --> [2] the distance value is 7
* [1] --> [3] the distance value is 9
* [1] --> [6] the distance value is 14

Now we are intersting by the adjacent nodes of the vertices. As we did in the first step, we evaluate the distance value but this time we will take care of the distance between the adjacent nodes and the root.
To go to the node [3]:
* [1] --> [2] --> [3] the distance value is 7 + 10, this distance value is more important than the distance between [1] and [3] so we are not going to use the node [2] to rely [1] to [3].

To go to the node [4]:
* [1] --> [2] --> [4] the distance value is 7 + 15 = 22
* [1] --> [3] --> [4] the distance value is 9 + 11 = 20
To join the source from the node [4], we will use the node [3].

To go to the node [6]:
* We have seen before that between [1] --> [6] the distance value is 14
* [1] --> [3] --> [6] the distance value is 9 + 2 = 11
To join the source from the node [6], we will use the node [3].

Finally, to join the source to [5]:
* [1] --> [6] --> [5] the distance value is 14 + 9 = 23
* using the node [4]: [1] --> [3] --> [4] --> the distance value is 9 + 11 + 6 = 26

To conclude, the shortest path between a and b is: [1] --> [3] --> [6] --> [5] and the sum of distance values is 20.


