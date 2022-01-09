the algorithms we used in this assignment are the algorithms we worked on Ex3.

The first  class that we used is **DiGraph.py**. which include all the functions that will help us to build a graph and work with it properly.

The functions are:

**v size**- returns the number of the vertices in the graph.

**e_size**- returns the number of the edges in the graph.

**Get_all_v**- return a dictionary of all the nodes in the graph.

**All_in_edeges_of_node**- return a dictionary of all the nodes connected into the node.

**All_out_edeges_of_node**- return a dictionary of all the nodes connected from the node.

**Get_mc**- return the current version of the graph.

**Add_edge**- adds an edge to the graph.

**Add_node**- adds a node to the graph.

**remove_edge**- removes an edge to the graph.

**remove_node**- removes a node to the graph.


The second class that we used is **GraphAlgo.py**. which include all the algorithms that will help us to build the game properly.

The functions are:

**Get_graph**- return the graph the algorithm works on

**Load_from_json**- loads a graph from a JSON file.

**Save_to_json**- saves the graph in JSON format to a file.

**Shortest_path**-return the shortest path from node id1 to node id2 using Dijkstra's algorithm.

**TSP**- find the shortest path that visits all the nodes in the list.

**Centerpoint**- finds the node that has the shortest distance to its farthest node.

**Plot_graph**- plots the graph.

In **student_code.py** we mainly used the functions **Load_from_json** and to make the game run more efficiently and properly we used the **Shortest_path** too.

Our algorithm is simple we load the given graph from the server convert it to object with the function **Load_from_json**.
 
Looping all over the given Pokémon's and agents and then using the **Shortest_path** function to make the agents catch efficiently the Pokémon's.


