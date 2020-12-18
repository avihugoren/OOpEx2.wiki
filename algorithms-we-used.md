# **BFS**
In this project we implemented the BFS algorithm with the addition of a Boolean parameter that says in which direction to look the edges if it true then in the normal direction and if FALSE then in the opposite direction.
We use the algorithm to check if the graph is connected.
the running time complexity is O(|v|+|e|).

# **Dijkstra**
 this algorithm get node src and set in each nodes the weighted*og the shortes path between them and src.This algorithm used PriorityQueue which compares by the weight in the nodes.in ach node we cans also save his parent so we can restore the path.
We used this algorithm to calculate the shortest path and get all the nodes in this path. 
the running time complexity is o((|e|+|v|)*log|v|)-e the number of edge and v the number of nodes.