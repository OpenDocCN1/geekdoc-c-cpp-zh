The probabilities are equal for every unassigned node in the particular path being initialized. The set of unassigned nodes are in the set S(unassigned). (b) The second method assigns the next-node probabilities by relative distance,

```
P_{i \in S(unassigned)} = \frac{D(node_i - node_{current})}{\sum_{k \in S(unassigned)} D(node_k - node_{current})}
```

where D(*) is the Euclidean distance. (c) The third method assigns the next-node probabilities by cluster. Effectively, this reduces the problem to a search within a cluster until all of the locations in a cluster are visited, and then the next cluster is appended. This is in effect a hybrid approach, and depends on an appropriate clustering algorithm—such as k-means clustering—to be performed first. The constraint can be relaxed such that the weighting within the clusters is simply relatively higher than the weighting outside of the clusters in comparison to what would otherwise be assigned by methods (a), (b), (d), or (e). Speaking of which, method (d) creates the next-node probabilities based on the direction of travel. If the current direction of the travel is clockwise (or counterclockwise) around the centroid of all the locations, then the next nodes in the clockwise (or counterclockwise) direction being traversed can be weighted more highly relative to its otherwise-assigned weight. The final method (e) weights the next-node probability based on the inverse of the distance; that is,

```
P_{i \in S(unassigned)} \propto \frac{1}{D(node_i - node_{current})}
```

Taking into account all remaining unassigned nodes,

```
P_{i \in S(unassigned)} = \frac{\sum_{k \in S(unassigned)} \frac{1}{D(node_k - node_{current})}}{D(node_i - node_{current})}
```

+   3. The fitness measurement for each path is trivial to compute: it is the sum of the distances from the starting node through all the other nodes and back to the starting node. The results were not particularly surprising. As reported in Simske and Matthews (2004), when applying the inverse distance approach to both initialization and crossover (discussed below), excellent fitness and rapid convergence were observed.

+   4. The means to select a next iteration of search strings involved crossover, which involves simple reversal of a length of nodes: for example, if nine cities are visited in order from {4,2,5,8,3,9,1,7,6} and crossover is dictated to occur from nodes 3 to 7, then the order of cities visited becomes {4,2,1,9,3,8,5,7,6}. This effectively swaps part of one gene with a previous version of itself, and leads to generally much more change than a point mutation. Mutation in such a situation includes substitution, which for the example results in the swapping of nodes 3 and 7, producing the order {4,2,1,8,3,9,5,7,6}.

+   5. The algorithm described in points 2–4 is terminated after a certain number of iterations in which no overall improvement in fitness is observed.

The results of applying these steps to the TSP were immediate. In particular, the inverse distance approach resulted in much faster convergence and much less residual error after