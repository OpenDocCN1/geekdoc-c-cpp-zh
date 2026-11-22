```
unsigned int NumLeafs;
unsigned int NumChainedLeafs;
QUEUE SortedList;
NODE Data[MAXKEYS];
);
```

![](bbox=[0.08, 0.23, 0.85, 0.43])

FIGURE 14-4: Tree traversal and hash generation

Implementing the simulation using a hashed octree resulted in a further improvement on the time taken for each simulation when using the same hardware. Figure 14-5 shows how the changes in the n-bodies algorithm affect the simulation time. In the traditional n-bodies solution, the time taken in the simulation rises very sharply as new bodies are introduced. The most favorable algorithm is the hashed octree, which produces a very manageable rate of rise.

![](bbox=[0.08, 0.58, 0.6, 0.85])

FIGURE 14-5: Significant performance improvements can be made by changing the heuristics of the application