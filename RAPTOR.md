###  Round-Based Public Transit Routing


# The context 

The problem of the computing all paths in a dynamic transit transport includes two principal elements:
* arrival/ departure time
* number of transfert
Most of the different algorithms whose were implemented before RAPTOR were based on the Dijkstra one. The problem was represented with a graph and was basically solved as we have seen in the previous page. These algorithms are efficent but they could be more effective. One of their problem is the hight time query.


# Delling's algorithm

Daniel Delling introduced the Raptor's algorithm in 2012.  
RAPTOR is a new round-based public transit router. It looks at each route in the network at most once per round and does not rely on preprocessing. It does not browse a graph neither. The algorithm permits to find the path with the shortest arrival time and with less changes as possible. RAPTOR only uses dynamic works and it can be easily extended to handle some parameters. For exemples, it takes flexible departure times or paid areas into consideration.


# How does the algorithm work?

This algorithm is based on network route tables. As we have seen, this dynamic programming algorithm is organized in "rounds". Our goal is to find how calculate the transit stops accessible in i + 1 changes given the optimal paths from A to i or less changes. To do it, we need to work on every path of the transit stops with optimal paths in i changes. This means we will browse in order, all of the transit stop traversed by the route, by keeping the race up to date, that can be taken as soon as possible. We also need to consider the transit stop reached in the previous round. We need to initialize the algorithm with A with 0 changes and repeat rounds until there is no more better optimal path found.