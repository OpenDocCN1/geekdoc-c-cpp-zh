
![](img/d26b616af703f079de5d6ddf63d95c83_314_0.png)

FIGURE 15.4: Anonymization by clustering nodes

## 15.3 Anonymization Methods for Social Networks

In the rest of the chapter, we will describe in more details some of the existing anonymization methods.

### 15.3.1 Edge Insertion and Label Generalization

Zhou and Pei [271] consider the 1-neighborhood of a node as a possible adversary's background knowledge. The aim of protection is node re-identification. Here graph changes by edge addition and change of labels are allowed in the algorithm.

There are two main steps in the anonymization:

- 1. Find the 1-neighborhood of each node in the network.
- 2. Group the nodes by similarity and modify the neighborhoods of the nodes with the goal of having at least k nodes with the same 1-neighborhood in the anonymized graph.

The second step in the above faces the difficult problem of graph isomorphism, which is one of a very small number of known problems in NP with uncertainty in NP-completeness, that is, there is no known polynomial algorithm and also no known proof of NP-completeness. Hence only exponential time algorithms are available. To solve this problem, Zhou and Pei [271] use a minimum depth-first-search coding for each node, which is adopted from [257].

### 15.3.2 Clustering Nodes for k-Anonymity

Hay et al. [110] propose to form clusters or equivalent classes of nodes. Clusters of nodes of size at least k are formed. The aim is to make the nodes inside each cluster indistinguishable, so that node re-identification is not possible. This method can resist attacks based on different kinds of adversary’s knowledge, including $\mathcal{H}_i$, neighboring subgraph, and 1-neighborhood.

In the terminology of [110], each cluster of nodes is called a supernode, and an edge between two supernodes is called a superedge. The superedges include self-loops and are labeled with a non-negative weight, which indicates the density of edges within and across supernodes.

In the graph G = (V, E) in Figure 15.4, there are 3 supernodes, S1, S2, S3. That is, V = {S1, S2, S3}. The superedge between S1 and S2 has a weight of 2, since there are 2 edges in the original graph of Figure 15.1 linking nodes in S1 to nodes in S2. We say that d(S1, S2) = 2. Similarly the weight of the superedge between S1 and S3, given by d(S1, S3), is 2. Each node can have a self-loop also. The self-loop of S1 has a weight of 2 since within S1, there are two edges in the original graph among the nodes in S1. In a similar manner, the self-loops for S2 and S3 are given weights of d(S2, S3) = 1.

Since each supernode in Figure 15.4 has at least 2 nodes in the original graph, and the nodes inside each supernode are indistinguishable from each other, this graph is 2-anonymous.

In order to preserve the utility, we examine the likelihood of recovering the original graph given the anonymized graph. If the graph G = (V, E) in Figure 15.4 is provided instead of that in Figure 15.1, there will be multiple possibilities of the original graphs, each being a possible world. Let W(G) be the set of all possible worlds. If we assume equal probability for all possible worlds, then the probability of the original graph, which is one of the possible worlds, is given by 1/|W(G)|. This probability should be high in order to achieve high utility of the published data.

We can formulate |W(G)| by

```
|W(G)| = \prod_{X \in V} (\frac{k}{2} |X|(|X| - 1)) \prod_{X, Y \in V} (\frac{|X| |Y|}{d(X, Y)}) (15.1)
```

For example, in Figure 15.4,

```
|W(G)| = ( 3/2 · 2 ) ( 2/1 · 1 ) ( 2/1 · 1 ) ( 3/2 · 2 ) ( 3/2 · 2 ) = 675
```

The algorithm in [110] follows a simulated annealing method to search for a good solution. Starting from a graph with a single supernode which contains all the original nodes, the algorithm repeatedly tries to find alternatives by splitting a supernode, merging two supernodes, or moving an original node from one supernode to another. If the above probability of 1/|W(G)| increases with the newly form alternative, the alternative is accepted to be explored. The termination criterion is that fewer than 10% of the current alternatives are accepted.

### 15.3.3 Supergraph Generation

In the model proposed by Liu and Terzi [159], the adversary attack is based on the degree of the target node, that is the knowledge of the adversary is given by $\mathcal{H}_1$. Both edge insertion and deletion are allowed to modify the given graph to form an anonymized graph. Given a graph $G = (V, E)$, if we sort the degrees of each node, then the sorted list is a degree sequence for $G$. Anonymization is based on the construction of a graph that follows a given degree sequence.

### DEFINITION 15.3 k-anonymous graph

The degree sequence $d$ of a graph $G$ is $k$-anonymous if and only if each degree value in $d$ appears at least $k$ times in $d$.

For example $d = \{5, 5, 3, 3, 2, 2\}$ is 2-anonymous, but not 3-anonymous.

The degree sequence of Figure 15.1 is given by $\{4, 3, 2, 2, 2, 1\}$, which is not $k$-anonymous for any $k$ greater than 1.

In Figure 15.1, if we delete edge $(x2, x6)$ and add edge $(x3, x7)$, then the degree sequence of the modified graph becomes $\{3, 3, 2, 2, 2, 2\}$ and it is 2-anonymous. Obviously, if an adversary only knows the degree of a target node, then there are always at least 2 nodes that have the same degree and they are not distinguishable.

To preserve the utility of the published data, we measure the distance of a degree sequence $\hat{d}$ from the original sequence $d$ by the following:

$L_1(\hat{d} - d) = \sum_i |\hat{d}(i) - d(i)|$ (15.2)

where $d(i)$ refers to the i-th value in the list $d$.

There are two main steps in the anonymization:

- 1. Given a degree sequence $d$, construct a new degree sequence $\hat{d}$ that is $k$-anonymous and such that the degree-anonymization cost

$D_A(d, \hat{d}) = L_1(\hat{d} - d)$ (15.3)

is minimized.

- 2. With $\hat{d}$, try to construct a graph $\hat{G}(\hat{V}, \hat{E})$ such that $d_{\hat{G}} = \hat{d}$ and $\hat{E} \cap E = E$.

A dynamic programming algorithm is proposed for Step 1, which solves the problem in polynomial time. For the second step an algorithm Construct-Graph is taken from [80] as the backbone, this algorithm constructs a graph given a degree sequence. After Step 1, we obtain a k-anonymous degree sequence d. This is input to the algorithm ConstructGraph. If the resulting graph G1 is a subgraph of G, then we can return G1. However, Step 2 may fail so that some edges in G are not in G1. The degree sequence can be relaxed to increase the values of some degrees while maintaining the k-anonymity. ConstructGraph is run again on the new sequence. If it is still not successful, we consider deletion of edges that violate the supergraph condition.

### 15.3.4 Randomized Social Networks

In the report [111], an anonymization technique based on random edge deletions and insertions is proposed, which can resist $\mathcal{H}_1$ attacks. However, the utility degradation from this anonymity is steep.

Ying and Wu [264] quantify the relationship between the amount of randomization and the protection against link re-identification. A randomization strategy is proposed that preserves the spectral properties of the graph. With this method, the utility of the published graph is enhanced.

### 15.3.5 Releasing Subgraphs to Users: Link Recovery

Korolova et al. [143] consider link privacy: the goal of an adversary is to find a fraction of the links in the network. The links represent the relationship among users and it is deemed sensitive. Here the graph is not released, and the owner of the network would like to hide the links. Each user can see its neighborhood in the network. An adversary can bribe a number of users to gain information about other linkages.

For example on Facebook, each user can determine if they allow their friends to see his/her friend list, and also maybe allow the friends of friends to see it.

### 15.3.6 Not Releasing the Network

Rastogi et al. [192] propose a different scenario that does not publish the social network. Instead, from the system point of view, the input is the network I, and a query q on I, the output is an approximation A(I, q) of the query answer q(I). I is considered a relation database containing tuples. The adversary can revise the estimate of any tuple in I given the values of A(I, q). The aim is to resist the attack where the estimate becomes close to the actual values.
