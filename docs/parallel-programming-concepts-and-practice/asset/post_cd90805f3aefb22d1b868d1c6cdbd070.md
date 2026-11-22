
![](img/060e94bd0995d0022741c9074160fafb_33_0.png)

**FIGURE 2.4**
Example of compacting a sparse array A of size 16 into two smaller arrays: V (values) and C (coordinates).

![](img/060e94bd0995d0022741c9074160fafb_33_1.png)

**FIGURE 2.5**
Example of compacting the values of a sparse array A of size 16 into the array V on a PRAM with four processors.

## 2.2 NETWORK TOPOLOGIES

Interconnection networks are important architectural factors of parallel computer systems. The two main network types are _shared_ and _switched_. A prominent example of a shared network is a bus (such as traditional Ethernet), which can communicate at most one message at a time. This usually limits its scalability in comparison to switched networks, which are able to simultaneously transfer several messages between different pairs of nodes. Interconnection networks in high-performance distributed memory architectures are therefore typically implemented as switching networks allowing for fast point-to-point communication between processors. The specific _network topology_ is a key factor for determining the scalability and performance of a parallel computer architecture.

We will now study some typical switch network topologies and compare their qualities in terms of graph theoretical concepts. We represent a network as a connected graph whose vertices represent nodes (these could be switches or processors) and the edges represent communication links. They can be classified into _direct_ and _indirect_ networks. In a direct network all nodes have a processor attached, i.e. there are direct connections between processors. On the other hand, indirect networks also incorporate intermediate routing-only nodes.

We will now use the following three features to compare the qualities of different network topologies:

- **Degree:** The _degree_ (deg) of a network is the maximum number of neighbors of any node.

- **Diameter:** The _diameter_ (diam) of a network is the length of the longest of all shortest paths between any two nodes.

![](img/060e94bd0995d0022741c9074160fafb_34_0.png)

**FIGURE 2.6** (A) The linear array with eight nodes, L8: each node has at most two neighbors, i.e. deg(L8) = 2. (B) The longest distance is between P0 and P7, leading to a diameter of 7. (C) Removing the link between P3 and P4 disconnects L8 in two equal-sized halves, i.e. bw(L8) = 1.

- **Bisection-width:** The bisection-width (bw) of a network is the minimum number of edges (or links) to be removed to disconnect the network into two halves of equal size. In case of an odd number of nodes, one half can include one more node.

The design of an interconnection network is usually a trade-off between a number of *contradictory requirements*. Using the three features we have just defined, we can formulate the following three desirable properties.

- **Constant degree:** The degree of a network should be constant; i.e., it should be independent of the network size. This property would allow a network to scale to a large number of nodes without the need of adding an excessive number of connections.

- **Low diameter:** In order to support efficient communication between any pair of processors, the diameter should be minimized.

- **High bisection-width:** The bisection-width identifies a potential bottleneck of a network and has an implication on its internal bandwidth. A low bisection-width can slow down many collective communication operations and thus can severely limit the performance of applications. However, achieving a high bisection width may require non-constant network degree.

The first topology we consider is the **linear array** with n nodes P0, ..., Pn-1, denoted as Ln. Node Pi (0 < i < n - 1) is connected to its left neighbor Pi-1 and its right neighbor Pi+1 and thus the degree is 2; i.e. deg(Ln) = 2. The longest distance between any two nodes is between the leftmost node P0 and the rightmost node Pn-1. Data communicated between them needs to traverse n - 1 links and thus diam(Ln) = n - 1. Finally, the bisection-width is 1 (bw(Ln) = 1) since only the link between P(n/2 - 1) and P(n/2) needs to be removed in order to split Ln into two disconnected halves. Fig. 2.6 illustrates L8 as an example.

By increasing the dimensionality of the linear array it is possible to improve both bisection-width and diameter while keeping a constant degree. In a **2D mesh** the n nodes are arranged in a (usually square) grid of size n = k x k, denoted as $M_{k,k}$. For the sake of simplicity let us further assume that k is even. We illustrate this topology for k = 4 in Fig. 2.7. It can be seen that each node is connected to

![](img/060e94bd0995d0022741c9074160fafb_35_0.png)

**FIGURE 2.7**
A 2D mesh of size 4 x 4 ($M_{4,4}$). Each node has at most four neighbors, i.e. deg($M_{4,4}$) = 4. The longest distance is for example between $P_{0,0}$ and $P_{3,3}$, leading to a diameter of 6. Removing all links between the second and the third column (or the second and the third row) of nodes disconnects $M_{4,4}$ into two equal-sized halves, i.e. bw($M_{4,4}$) = 4.

at most four other nodes; i.e. deg($M_{k,k}$) = 4. Thus, the degree is independent of the actual mesh size – one of our formulated desirable network properties. The longest distance between a pair of nodes occurs when traveling between the upper left and the lower right or the upper right and the lower left node. This requires traversing 2(k - 1) edges, leading to diam($M_{k,k}$) = 2(k - 1) = 2($\sqrt{n}$ - 1) – a significant improvement compared to the linear array. In order to split $M_{k,k}$ into two equal-sized unconnected halves, we need to remove at least k edges; e.g., all edges connecting the two middle rows or connecting the two middle columns. Thus, it holds that bw($M_{k,k}$) = k = $\sqrt{n}$, which is significantly larger than the bisection-width of the linear array.

A frequently used extension of the mesh is the torus. For example, a 2D torus $T_{k,k}$ extends $M_{k,k}$ by adding wrap-around edges to directly connect the left node of each row and the right node of each row as well the bottom node of each column and the top node of each column. This reduces the diameter and the bisection width by a factor of 2 compared to the 2D mesh of the same size while keeping the degree constant at 4. A 3D mesh $M_{k,k,k}$ extends the 2D mesh by another dimension. It has a degree of 6, a diameter of 3(k - 1) = 3($\sqrt[3]{n}$ - 1), and a bisection width of $k^2 = n^{2/3}$. A 3D torus further extends a 3D mesh in a similar way as in the 2D case. A 3D torus has many desirable features such as a constant degree, relatively low diameter, and a relatively high bisection width. Thus, it has been used as an interconnection network in a number of Top500 supercomputers including IBM’s Blue Gene/L and Blue Gene/P, and the Cray XT3.

If we want to further reduce the network diameter, a tree-based structure can be used. For example, in a binary tree of height of depth d, denoted as $BT_d$, the n = 2^d - 1 nodes are arranged in a complete binary tree of depth d as illustrated in Figure 2.8 for d = 3. Each node (except the root and the leaves) is connected to its parent and two children, leading to a degree of 3; i.e. deg($BT_d$) = 3. The longest distance in $BT_d$ occurs when traveling between a leaf node on the left half of the tree to one on the right half which requires going up to the root (d - 1 links) and then down again (d - 1 links); i.e. diam($BT_d$) = 2(d - 1) = 2$\log_2(n + 1)$. Thus, the degree is constant and the diameter is low (logarithmic in the number of nodes) – two desirable properties. However, the disadvantage of the binary tree

![](img/060e94bd0995d0022741c9074160fafb_36_0.png)

**FIGURE 2.8**
A binary tree of depth 3 (BT3). Each node has at most three neighbors; i.e. deg(BT3) = 3. The longest distance for example between P3 and P6, leading to a diameter of 4. Removing a single link adjacent to the root disconnects the tree into two (almost) equal-sized halves; i.e. bw(BT3) = 1.

topology is its extremely low bisection-width: by removing only a single link incident with the root, we can split the network into two disconnected components differing by node; i.e. bw($BT_d$) = 1. This drawback is addressed in fat tree network topologies by introducing more links near the top of the hierarchy; i.e., those links are fatter than links further down the hierarchy, thereby improving bisection-width. A variation of the fat tree is the hypertree network which will be discussed in an exercise in Section 2.5. Fat tree interconnection networks are used in a number of supercomputers including Tianhe-2 and the Earth Simulator.

The hypercube network of dimension d (d >= 1), denoted by Qd, can be represented as a graph with n = 2^d nodes that has each vertex labeled with a distinct bit-string of length d. Furthermore, two vertices are connected if and only if the associated bit-strings differ in exactly one bit. Fig. 2.9 shows Q4 as an example. Obviously, each node is connected to exactly d other nodes since each of the d bits of the associated bit-string can be flipped; i.e. deg(Qd) = d = $\log_2(n)$. The longest distance between two nodes occurs when the two associated bit-strings differ in every position (i.e. two bit-strings with Hamming distance d). In this case d bit-flips are required in order to transform one bit-string into the other which corresponds to traversing d links in the network; thus diam(Qd) = d = $\log_2(n)$. Removing all links between the nodes starting with label 0 and all nodes starting with 1 disconnects Qd in two equal-sized halves. Since each node labeled $0x_1...x_{n-1}$ is connected to exactly one other node starting with label 1 ($1x_1...x_{n-1}$), it holds that bw(Qd) = $2^{d-1}$ = n/2. Overall, the hypercube has the highest bisection width of the networks we have studied so far (linear in the number of nodes). Furthermore, the diameter is very low (logarithmic in the number of nodes). Its disadvantage is the non-constant degree. The number of required links per node is a (logarithmic) function of network size, making it difficult to scale up to large number of nodes. As a consequence, hypercube topologies have been used in some early message-passing machines but are not seen in current state-of-the-art supercomputers.

We summarize the properties of the discussed network topologies in Table 2.1 in terms of the number of nodes using asymptotic notation. Besides these topologies, there are many more and some of them are discussed in the exercises in Section 2.5. Furthermore, additional features and properties may be used to characterize network topologies such as maximum edge (link) length, average distance between nodes, or fault tolerance. To conclude, the design of an interconnection network is often a
