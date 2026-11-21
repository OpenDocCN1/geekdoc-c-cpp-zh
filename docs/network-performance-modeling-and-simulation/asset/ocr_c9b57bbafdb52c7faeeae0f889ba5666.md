Section 11.5 is devoted to the introduction of these techniques. The Monte Carlo approach has its own drawbacks; some techniques used to deal with them are discussed here. In case of small models, say having less than 40 or 50 components, our experiences say that the most powerful technique is factoring (Section 11.4). Section 11.6 deals with bounds which may be an alternative in some cases, in particular when it is not possible to have exact results or to apply Monte Carlo methods. Conclusions are reported in Section 11.7.

# 11.2 DIRECT METHODS

The most direct brute force approach to compute R is simply to list the whole set of state vectors, checking for each one if the network is operational or not. We have

```
R = \sum_{\vec{x} \in \Phi(\vec{y}=1)} Pr(\vec{X} = \vec{x})
= \sum_{\vec{x} \in \Phi(\vec{y}=1)} \left( \prod_{i|x_i=1} r_i \right) \left( \prod_{j|x_j=0} (1-r_j) \right).
```

This formula is obviously valid for any structure function Phi. The problem is that it is quickly unusable due to the number of involved terms. For our reference model, an undirected graph with perfect nodes and M edges, we have 2^M state vectors.

A second brute force approach is to apply Poincare's formula working with minpaths or mincuts. Let us develop the minpaths version. A path vector is a state vector x such that Phi(x) = 1. A path set, or simply a path, is a set of components such that if they are up, then the system is up. If x is a path vector, then the set of edges O(x) = {i | x_i = 1} is a path; if pi is a path, then any x such that O(x) = pi is a path vector since Phi is coherent. A minpath vector is a path vector x such that for any y < x we have Phi(y) = 0. In the same way, a minpath set (or simply a minpath) is a path pi such that none of its proper subsets is a path. For instance, as regards the R_st metric, a path corresponds to the standard concept of path in graph theory, between nodes s and t; a minpath corresponds to an elementary path between the source and the terminal (a path that does not visit a node more than once). If the all-terminal measure is considered, then paths are spanning subgraphs of G and minpaths are spanning trees of G.

Let us denote by {pi_1, ..., pi_MP} the list of minpaths in some order and