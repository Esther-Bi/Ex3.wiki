**Dijkstra:**<br>
In order to optimize the functions we used Dijkstra's function.<br>
The function receives an ID number and accesses the vertex with this ID, which will be the source.<br>
The function then accesses each vertex and changes its value to the distance from the source.<br>
After all this, we can fins the shortest path or and it's weight from the source to any connected vertex.

**Shortest path:**<br>
Searching for the shortest path existing between two given nodes.<br>
Using Dijkstra will initialize the parent of each vertex to find out what the value of the shortest path is and also where it passes.

**TSP:**<br>
Again, using greedy algorithm, we will take the first vertex in the give, list and look for the closest vertex to it.<br>
If we pass in another required vertex, we'll remove this vertex and continue.<br>
The functions returns the ordered vertices ID list in which we pass over in all vertices in the given list.<br>

**Center point of graph:**<br>
Run Dijkstra on every node and find the maximum distance to another node.<br>
Return the node in which the maximum distance to another node that was computed is the minimum.