```
Pick arbitrary \( i \in V \)
\( S \leftarrow \{i\} \)
while \( |S| < k \) do
    \( j \leftarrow \arg \max_{j \in V} d(j, S) \)
    \( S \leftarrow S \cup \{j\} \)
```

# Algorithm 2.1: A greedy 2-approximation algorithm for the \( k \)-center problem.

![](bbox=[0.2, 0.25, 0.75, 0.39])

# Figure 2.2: An instance of the \( k \)-center problem where \( k = 3 \) and the distances are given by the Euclidean distances between points. The execution of the greedy algorithm is shown; the nodes 1, 2, 3 are the nodes selected by the greedy algorithm, whereas the nodes \( 1^*, 2^*, 3^* \) are the three nodes in an optimal solution.

between each pair of vertices \( i, j \in V \). We assume \( d_{ii} = 0, d_{ij} = d_{ji} \) for each \( i, j \in V \), and that the distances obey the triangle inequality: for each triple \( i, j, l \in V \), it is the case that \( d_{ij} + d_{jl} \ge d_{il} \). In this problem, distances model similarity: vertices that are close to each other are more similar, whereas those farther apart are less similar. We are also given a positive integer \( k \) as input. The goal is to find \( k \) clusters, grouping together the vertices that are most similar into clusters together. In this problem, we will choose a set \( S \subseteq V, |S| = k \), of \( k \) cluster centers. Each vertex will assign itself to its closest cluster center, grouping the vertices into \( k \) different clusters. For the \( k \)-center problem, the objective is to minimize the maximum distance of a vertex to its cluster center. Geometrically speaking, the goal is to find the centers of \( k \) different balls of the same radius that cover all points so that the radius is as small as possible. More formally, we define the distance of a vertex \( i \) from a set \( S \subseteq V \) of vertices to be \( d(i, S) = \min_{j \in S} d_{ij} \). Then the corresponding radius for \( S \) is equal to \( \max_{i \in V} d(i, S) \), and the goal of the \( k \)-center problem is to find a set of size \( k \) of minimum radius.

In later chapters we will consider other objective functions, such as minimizing the sum of distances of vertices to their cluster centers, that is, minimizing \( \sum_{i \in V} d(i, S) \). This is called the \( k \)-median problem, and we will consider it in Sections 7.7 and 9.2. We shall also consider another variant on clustering called correlation clustering in Section 6.4.

We give a greedy 2-approximation algorithm for the \( k \)-center problem that is simple and intuitive. Our algorithm first picks a vertex \( i \in V \) arbitrarily, and puts it in our set \( S \) of cluster centers. Then it makes sense for the next cluster center to be as far away as possible from all the other cluster centers. Hence, while \( |S| < k \), we repeatedly find a vertex \( j \in V \) that determines the current radius (or in other words, for which the distance \( d(j, S) \) is maximized) and add it to \( S \). Once \( |S| = k \), we stop and return \( S \). Our algorithm is given in Algorithm 2.1.

An execution of the algorithm is shown in Figure 2.2. We will now prove that the algorithm