This is the first part of the project.
In this section we implement a directed weighted graph.
This section includes a number of class:

1.EdgeData implements edge_data: each edge has src,dest,weight,info and tag.EdgeData have 2 constructors one copy and one get int src,dest(keys of the node) and double weight.
The functions of this class are getSrc,getDest,getWeight,getInfo,setInfo,getTag,setTag,equals and toString.

2.NodeData implements node_data:each node has key,weight,infi,tag, and geo_location.NodeData have 2 constructors one copy and one  that get int key.
The functions of this class are getKey,getLocation,geetWeight,setWeight,getInfo,setInfo,getTag,setTag,equals and toString.

3.NodeAlgo implements Comparable<NodeAlgo>-eachNodeAldo has key,weight and node_data paren.
The functions of this class are getKey,getWeight,getParent,setWeight,setParent,compareTo that comper 2 NodeAlgo by the weight.This class was created so that we could save the weight and the arent father Dijkstra algorithm.

4.GeoLocation implements geo_location-the  fields of this class is x,y,z.
The functions of this class are-x,y,z,distance (between two geo_location),equals and toString.

5.DWGraph_DS implements directed_weighted_graph:each graph has nodeHash which contains all the nodes in the graph,edgeHashOut this is HashMap that contains all the key of nodes in the graph and at each node there is another HashMap of all the edges that come out of that nodes and edgeHashIn that is a HshMap of all the nodes in the graph and within each node there is a HashMap of all the nodes that have edge from them to this node.
 DWGraph_DS have 2 constructors one copy and one empty.
The functions of this class are:
-getNode-by his hey
-getEdge-this function get int src,int dest(keys of nodes) and return the edge_data
-addNode-add new node to the grpaph
-connect-get src,dest and weight and creates a new edge between them with the weight he got if the edge exists only updates the weight.
-getV-return  pointre for the collection with all the nodes in the graph
-getE-get node and return pointer for a collection with all the edges coming out of the node.
-removeNode-get key and remove the node with this key from the graph and all the edges that come out from this node or go in to this node,this function return the node that was remove null if none.
-remove edge-get src and dest and remove the edge between them,this function return the edge that was remove null is none.
-nodeSize-return the number of nodes that in the graph.
-edgeSize-return th number of edges that in the graph.
-getMc-return the number of W changes made to the graph.
-equals
-toStrig

6.DWGraph_Algo implements dw_graph_algorithms:each DWGraph_Algo has directed_weighted_graph called myGraph.DWGraph_Algo have 2 constructors one that get directed_weighted_graph and one empty.
The functions of this class are:
-init-get directed_weighted_graph and init the raph on which this set perates on.
-getGraph-retur myGraph.
-copy-Makes a deep copy to myGraph by calling the copy constructors of directed_weighted_graph and return the copy graph.
-isConnected-this funcation return true if there is path from eachnode to each other node.This function uses the BFS algorithm. 
We take a node from the graph and send it to the BFS with true value meaning that we look at the edges as they are.
Go through all the vertices and check that all their tAG values ​​are 0 and not -1 meaning there is a way from this node to them, then send the node again to BFS with false value to look at all edges upside down, we will go over the nodes again and if the tag value in each node is 0 So the graph is connected Because there is a path from this node to all the othe nodes anf from all the other nodes to him.
-shortestPathDist-this function get src and dest and returns the length of the shortest path between them.the function uses Dijkstra algorithm which returns HashMap of NodeAlgo that each one of the NodeAlgo has the weight of the short path from src to him so we will run the algorithm on srcand return the value of the weight that is in dest if there is no path return -1.
-shortestPath-get src and dest and returns the shortest path between them-as an ordered List of nodes if ther is no path return null.This function also uses Dijkstra algorithm.she sends src to the algorithm and receives a list of all the NodeAlgo,each NodeAlgo save the key of his parent that is the node that is in before of him in the shortest path and thus this path can be reconstructed.
(More about BFS and Dijkstra can be read in the page called algorithms we used)
The last 2 functions use the following 3 class-NodeJaso,EdgeJason and GraphJason 
-sava-Saves this weighted directed graph to the given file name - in JSON format.
-lode-load a graph to this graph algorithm.

7.NodeJason-In this class we can loda node from a Jason file and save a node to a Jason file.

8.EdgeJaso-In this class we can loda edge from a Jason file and save an edge to a Jason file.

9.GraphJaso-In this class we can load Graph from  a Jason file and save an Graph to a Jason file.