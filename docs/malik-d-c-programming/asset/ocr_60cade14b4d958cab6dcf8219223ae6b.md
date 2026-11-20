Iteration 4 of Steps 3 to 5: At Step 3, the vertex 1 is selected, and at Step 4, weightFound[1] is set to true. In this iteration, the action of Step 5 is null because the shortest path from the vertex 0 to every other vertex in the graph has been determined. Figure 20-12 shows the final graph.

![](bbox=[0.203, 0.22, 0.893, 0.5])

FIGURE 20-12 Graph after the fourth iteration of Steps 3, 4, and 5

The following C++ function, shortestPath, implements the previous algorithm:

```
void weightedGraphType::shortestPath(int vertex)
{
    for (int j = 0; j < gSize; j++)
        smallestWeight[j] = weights[vertex][j];

    bool *weightFound;
    weightFound = new bool[gSize];

    for (int j = 0; j < gSize; j++)
        weightFound[j] = false;

    weightFound[vertex] = true;
    smallestWeight[vertex] = 0;

    for (int i = 0; i < gSize - 1; i++)
    {
        double minWeight = DBL_MAX;
        int v;
    }
```