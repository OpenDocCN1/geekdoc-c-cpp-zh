# Traveling Salesman Problem (TSP)

In the traveling salesman problem we need to find the shortest tour through a given set of N cities that salesman visits each city exactly once before returning to the city where he started.

Alternatively: Finding the shortest Hamiltonian circuit in a weighted connected graph. A cycle that passes through all the vertices of the graph exactly once.

![](bbox=[0.315, 0.323, 0.645, 0.545])

Tours where A is starting city:

| Tour | Cost |
|---|---|
| A→B→C→D→A | 1+3+6+5 = 15 |
| A→B→D→C→A | 1+4+6+8 = 19 |
| A→C→B→D→A | 8+3+4+5 = 20 |
| A→C→D→B→A | 8+6+4+1 = 19 |
| A→D→B→C→A | 5+4+3+8 = 20 |
| A→D→C→B→A | 5+6+3+1 = 15 |

```
Algorithm TSP
Select a city
MinTourCost = infinite
For ( All permutations of cities ) do
    If( LengthOfPathSinglePermutation < MinTourCost )
```