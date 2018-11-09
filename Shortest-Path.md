# Shortest Path Problem 

## The Problem 

How can we calculate the shortest way between two given points?
![reflexion](https://user-images.githubusercontent.com/44749109/48282538-390ad180-e45a-11e8-9eab-b2b989415a8d.png)


This question deals with the famous "Shortest path problem". In graph theory, the main goal is to find in the graph the sum of the weights of the edges is the more  minimal as possible. Let us explain to you this …

A valued graph is a graph whose arcs are associated with a real number called the length of the arc. Let’s note l (a, b) the length of the arc (a, b). A path starts from a vertex a to a vertex b; the length of the path is the sum of the lengths of the edges which constitute it. 
From a valued graph and a root vertex of this graph, we will have to find the shortest paths of this vertex to all the vertices of the graph.

A lot of algorithms permit to reply to this problem according to the constraints that the user has to face. This is how the "Shortest path problem" can be modeled:
*	A place is a node.
*	A road is a vertice.
*	The different vertices are weighted; they include a number which correspond to a unit chosen.
*	The number associated with each edge can represent a length, a time, a cost … In our case, the edge represents a time.

Here are few questions that we used to choose whose algorithms our team will implement.
* 	What is the type of the values? 
*	Are we dealing with a time constraint?
*	What would be the best time complexity?
*	What about the volume of data?
*	Is it about an undirected/directed graph?
*	Are we studying an unweighted graph?

We have worked on the problems that we can handle during our project. We are using the RATP data and we all know that a journey time is flexible according to the traffic, or some unexpected events. Another constraint that we face is the transit time between the metro, tram and bus lines.


## Graph Representation 

We chose to start by practicing Dijkstra algorithm and the Raptor one on 2 sets of data:
*	A set composed by ourselves with the same format as the RATP data but with only 5 simple lines that we can associate to an oriented graph.
*	Another set of data which is composed of some metro, train and bus lines to be sure that the algorithm is able to give us the best answer according to the Multi-modal aspect of the problem. 

BONUS, Since we’re going to implement a non-graph-based algorithm, we will try to implement if we do have enough time an iteration of Djikstra’s with the velib stations.

In the following pages, you will learn more about our two choices of algorithms.


## Different algorithms 



