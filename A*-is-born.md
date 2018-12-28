# Why A* was born?

The algorithm was published in 1968 by Peter Hart, Nils Nilsson and Bertram Raphael of Stanford Research Institute.
A* was created during the Shakey project, build a mobile robot that can plan its own actions. Originally, its goal was to find least-coast path in this case: cost of a path = sum of its edge costs. But, finally A* is useful to find optimal paths in a lot of cases.


# What is A* ?

A* is an algorithm which responds to the shortest path problem. Using weighted graphs, its aims is to find a path from a node of a graph to a given node with the smallest cost. A* does not precise if the goal is to find the shortest time or the shortest distance in meters.

![astar_progress_animation](https://user-images.githubusercontent.com/44749109/50484773-9818ab80-09f2-11e9-8b76-af3dcf392bf4.gif)

Once we get past the obstacle, the algorithm prioritizes the node with the lowest cost and the ‘best’ chance of reaching the end.


# A* or Dijkstra?


A* has better performance by using heuristics to guide its search.