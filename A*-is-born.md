# Why A* was born?

The algorithm was published in 1968 by Peter Hart, Nils Nilsson and Bertram Raphael, some researchers of Stanford Research Institute. A* was created during the Shakey project, it consists of building a mobile robot that can plan its own actions. The first idea for Shakey's path planning was to implement the Graph Traverser algorithm. This algorithm uses a heuristic function h(n) and the distance between a node to the “goal node. The researchers decided to sum h(n) and the distance of n to the start node: g(h). 
A* was firstly implemented to find least-coast path when we have: cost of a path = sum of its edge costs. But finally A* is useful to find optimal paths in a lot of different cases.


# What is A* ?

A* is an algorithm which responds to the shortest path problem. Using weighted graphs, its aims is to find a path from a node of a graph to a given node with the smallest cost. A* does not precise if the goal is to find the shortest time or the shortest distance in meters.
Here is an example of A*. Once we get past the obstacle, the algorithm prioritizes the node with the lowest cost and the ‘best’ chance of reaching the end.

![astar_progress_animation](https://user-images.githubusercontent.com/44749109/50484773-9818ab80-09f2-11e9-8b76-af3dcf392bf4.gif)


# Use A*

This is the example that we are going to use to understand how the algorithm works. The source is the node 0, the current node is the node 4 and our goal is to find the shortest path to go to node 19.

![example_a](https://user-images.githubusercontent.com/44749109/50522814-1ea1bb80-0acd-11e9-9c1e-c249463b7a2d.png)

To remember, A* uses f(n) = g(n) + h(n):
* f is total cost of the node n
* g is distance between the current node and the source
* h is the heuristic function, it estimates the distance between the current node and the "goal node"

We apply our model on this case:
* g: there are 4 spaces between the current node and the source 0, the current node value is 4 for node 4
* h: we apply Pythagorean Theorem to find the distance between our node to the node 19: 7x7 + 3x3 = 58. To be sure to find the ‘best’ values, the heuristic is always an underestimation of the total path.
* f: we can now calculate the cost of the path: 4+ 58 = 62


# A* or Dijkstra?

A* has better performance by using heuristics to guide its search. It does not run through every node and only uses the ones that have the best chance of getting us to the "goal node" but  it does not necessarily return the best results. Dijkstra is a special case for A*. In fact if h(n) = 0, the A* algorithm works like the Dijkstra one.