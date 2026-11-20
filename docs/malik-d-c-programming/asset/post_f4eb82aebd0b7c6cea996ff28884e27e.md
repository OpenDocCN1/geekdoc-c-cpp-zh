
bool graphType::isEmpty() const
{
   return (gSize == 0);
}

The definition of the function createGraph depends on how the data is input into the program. For illustration purposes, we assume that the data to the program is input from a file. The user is prompted for the input file. The data in the file appears in the following form:

```
5
0 2 4 ... -999
1 3 6 8 ... -999
...
```

The first line of input specifies the number of vertices in the graph. The first entry in the remaining lines specifies the vertex, and all of the remaining entries in the line (except the last) specify the vertices that are adjacent to the vertex. Each line ends with the number -999.

Using these conventions, the definition of the function createGraph is:

```cpp
void graphType::createGraph()
{
   ifstream infile;
   char fileName[50];

   int index;
   int vertex;
   int adjacentVertex;

   if (gSize != 0) //if the graph is not empty, make it empty
      clearGraph();

   cout << "Enter input file name: ";
   cin >> fileName;
   cout << endl;

   infile.open(fileName);

   if (!infile)
   {
      cout << "Cannot open input file." << endl;
      return;
   }

   infile >> gSize; //get the number of vertices

   for (index = 0; index < gSize; index++)
   {
      infile >> vertex;
      infile >> adjacentVertex;
      while (adjacentVertex != -999)
      {
          graph[vertex].insertLast(adjacentVertex);
          infile >> adjacentVertex;
      } // end while
   } // end for
   infile.close();
} // end createGraph
```

The function clearGraph empties the graph by deallocating the storage occupied by each linked list and then setting the number of vertices to zero.

```cpp
void graphType::clearGraph()
{
    int index;

    for (index = 0; index < gSize; index++)
        graph[index].destroyList();

    gSize = 0;
} // end clearGraph
```

The definition of the function printGraph is given next.

```cpp
void graphType::printGraph() const
{
    int index;

    for (index = 0; index < gSize; index++)
    {
        cout << index << " ";
        graph[index].print();
        cout << endl;
    }

} // end printGraph
```

The definitions of the constructor and the destructor are:

```cpp
//Constructor
graphType::graphType(int size)
{
    maxSize = size;
    gSize = 0;
    graph = new unorderedLinkedList<int>[size];
}
```

```cpp
//Destructor
graphType::~graphType()
{
    clearGraph();
}
```

## Graph Traversals

Processing a graph requires the ability to traverse the graph. This section discusses the graph traversal algorithms.

Traversing a graph is similar to traversing a binary tree, except that traversing a graph is a bit more complicated. Recall that a binary tree has no cycles. Also, starting at the root node, we can traverse the entire tree. On the other hand, a graph might have cycles, and we might not be able to traverse the entire graph from a single vertex (for example, if the graph is not connected). Therefore, we must keep track of the vertices that have been visited. We must also traverse the graph from each vertex (that has not been visited) of the graph. This ensures that the entire graph is traversed.

The two most common graph traversal algorithms are the **depth first traversal** and **breadth first traversal**, which are described next. For simplicity, we assume that when a vertex is visited, its index is output. Moreover, each vertex is visited only once. We use the `bool` array `visited` to keep track of the visited vertices.

### Depth First Traversal

The **depth first traversal** is similar to the preorder traversal of a binary tree. The general algorithm is:

```
for each vertex, v, in the graph
    if v is not visited
        start the depth first traversal at v
```

Consider the graph G of Figure 20-6.

![](img/aa84ba351d82a9d82a66bc1df372151c_1464_0.png)

**FIGURE 20-6** Directed graph G

A depth first ordering of the vertices of the graph G in Figure 20-6 is

- 0, 1, 4, 3, 2, 5, 7, 8, 6, 9

For the graph of Figure 20-6, the depth first search starts at the vertex 0. After visiting all of the vertices that can be reached starting at the vertex 0, the depth first search starts at the next vertex that is not visited. There is a path from the vertex 0 to every other vertex except the vertices 6 and 9. Therefore, when the depth first search starts at the vertex 0, all of the vertices except 6 and 9 are visited before these vertices. After completing the depth first search that started at the vertex 0, the depth first search starts at the vertex 6 and then at the vertex 9. Note that there is no path from the vertex 6 to the vertex 9. Therefore, after completing the depth first search that started at the vertex 6, the depth first search starts at the vertex 9.

The general algorithm to do a depth first traversal at a given node, v, is:

- 1. Mark node v as visited
- 2. Visit the node
- 3. for each vertex u adjacent to v
  - if u is not visited
  - start the depth first traversal at u

Clearly, this is a recursive algorithm. We use a recursive function, dft, to implement this algorithm. The vertex at which the depth first traversal is to be started, and the bool array visited, are passed as parameters to this function:

```cpp
void graphType::dft(int v, bool visited[])
{
    visited[v] = true;
    cout << " " << v << " "; //visit the vertex
    linkedListIterator<int> graphIt;
    //for each vertex adjacent to v
    for (graphIt = graph[v].begin(); graphIt != graph[v].end(); ++graphIt)
    {
        int w = *graphIt;
        if (!visited[w])
            dft(w, visited);
    } //end while
} //end dft
```

In the preceding code, note that the statement:

```
linkedListIterator<int> graphIt;
```

declares graphIt to be an iterator. In the for loop, we use it to traverse a linked list (adjacency list) to which the pointer graph[v] points. Next, let us look at the statement:

```
int w = *graphIt;
```

The expression *graphIt returns the label of the vertex, adjacent to the vertex v, to which graphIt points.

Next, we give the definition of the function depthFirstTraversal to implement the depth first traversal of the graph:

```cpp
void graphType::depthFirstTraversal()
{
    bool *visited; //pointer to create the array to keep
                   //track of the visited vertices
    visited = new bool[gSize];

    int index;

    for (index = 0; index < gSize; index++)
        visited[index] = false;

    //For each vertex that is not visited, do a depth
    //first traversal
    for (index = 0; index < gSize; index++)
        if (!visited[index])
            dftAtVertex(index, visited);

    delete [] visited;
} //end depthFirstTraversal
```

The function depthFirstTraversal performs a depth first traversal of the entire graph. The definition of the function dftAtVertex, which performs a depth first traversal at a given vertex, is as follows:

```cpp
void graphType::dftAtVertex(int vertex)
{
    bool *visited;

    visited = new bool[gSize];

    for (int index = 0; index < gSize; index++)
        visited[index] = false;

    dft(vertex, visited);

    delete [] visited;
} // end dftAtVertex
```

## Breadth First Traversal

The breadth first traversal of a graph is similar to traversing a binary tree level by level (the nodes at each level are visited from left to right). All of the nodes at any level, i, are visited before visiting the nodes at level i + 1.

A breadth first ordering of the vertices of the graph G (Figure 20-6) is:

- 0, 1, 3, 4, 2, 5, 7, 8, 6, 9

For the graph G, we start the breadth traversal at vertex 0. After visiting the vertex 0, next we visit the vertices that are directly connected to it and are not visited, which are 1 and 3. Next, we visit the vertices that are directly connected to 1 and are not visited, which is 4. After this, we visit the vertices that are directly connected to 3 and are not visited, which in this instance is the single vertex 2. After this, we visit the vertices that are directly connected to 2 and are not visited, and so on.

As in the case of the depth first traversal, because it might not be possible to traverse the entire graph from a single vertex, the breadth first traversal also traverses the graph from each vertex that is not visited. Starting at the first vertex, the graph is traversed as much as possible; we then go to the next vertex that has not been visited. To implement the breadth first search algorithm, we use a queue. The general algorithm is:

- a. for each vertex v in the graph
  - if v is not visited
  - add v to the queue //start the breadth first search at v
- b. Mark v as visited
- c. while the queue is not empty
  - c.1. Remove vertex u from the queue
  - c.2. Retrieve the vertices adjacent to u
  - c.3. for each vertex w that is adjacent to u
    - if w is not visited
    - c.3.1. Add w to the queue
    - c.3.2. Mark w as visited

The following C++ function, breadthFirstTraversal, implements this algorithm:

```cpp
void graphType::breadthFirstTraversal()
{
    linkedQueueType<int> queue;
    bool *visited;
    visited = new bool[gSize];
    for (int ind = 0; ind < gSize; ind++)
        visited[ind] = false; //initialize the array
                                //visited to false
    linkedListIterator<int> graphIt;
    for (int index = 0; index < gSize; index++)
        if (!visited[index])
        {
            queue.addQueue(index);
            visited[index] = true;
            cout << " " << index << " ";
        }
}
```
