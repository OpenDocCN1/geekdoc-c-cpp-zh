
![](img/ee6f45e0bb55740277c3dd78c38f2d88_20_0.png)

Figure 1.1: Linear Array and Ring

## Data Routing

Data routing is the basic function performed by a network. Different network topologies have different properties as described above, different node addressing, communication paths, and channel dependency. Therefore, we need to develop different data routing algorithms to match the topologies.

## Scalability

Ideally, the network performance should be linearly scaled with an increasing number of processors employed. For example, the network bisection width should be scaled with the network size to support sufficient communication bandwidth for the increased traffic. For a scalable network, the node degree should be constant, the network mapping should be compact, and the data routing should be identical for different size of networks.

## 1.2.2. Network Examples

In this section, we will give a brief description of some popular networks and compare their characteristics as defined in the previous section.

### Linear Array and Ring

Fig. 1.1 shows the topology of a linear array and ring. Linear arrays and rings are very simple and low-cost, but long diameter and low bisection width causes the latency to increase exponentially as the number of nodes increases, due to traffic contention.

![](img/ee6f45e0bb55740277c3dd78c38f2d88_21_0.png)

Figure 1.2: Tree Networks

### Tree

A binary tree is shown in Fig. 1.2(a). A tree is composed of a root, intermediate nodes, and leaves. Long distances between leaves on different branches and low bisection width are the main drawbacks of a tree network. Fat trees (Fig. 1.2(b)) were proposed to increase the bandwidth as we ascend from leaves to the root and then reduce traffic contention near the root. Another variation of the tree structure is the “X-tree” (Fig. 1.2(c)). In an X-tree network, all the nodes at the same level are also connected in a ring to reduce the communication across levels and the bottleneck near the tree root. All the tree structures are not only limited to binary connections. The structures can be extended to multiway trees.

### Hypercube and Cube-Connected Cycle (CCC)

In general, a hypercube is an n-cube with N = 2^n nodes. There are n dimensions with two nodes per dimension. An order n hypercube can be constructed from two order n – 1 hypercubes, but the node degree increases from n – 1 to n (Fig. 1.3(a)). The property that the node degree depends on the network size makes hypercubes unscalable. A cube-connected cycle (CCC) is a variation of hypercubes. An n-dimensional CCC is a n-cube in which each vertex is replaced by a cycle of n nodes. Therefore, an n-CCC has N = n2^n nodes, and a longer network diameter, but a constant node degree of 3. Fig. 1.3(b) shows a 3-cube topology.

![](img/ee6f45e0bb55740277c3dd78c38f2d88_22_0.png)

(a) Construct a 4-cube from two 3-cubes

(b) 3-CCC

Figure 1.3: Hypercube and CCC

### 2-D Mesh and Torus

Fig. 1.4 shows the topology of a 2-D mesh and torus. A torus is basically a mesh with wrap-around connections in each row and column to reduce the network diameter. A folded torus shown in Fig. 1.4(c) can be easily laid out without the long wrap-around connections which increase the propagation delay. 2-D meshes and tori are becoming popular due to their simplicity, regularity, scalability, and feasibility.

### k-ary n-cube

This is a very general network topology with n dimensions and k nodes per dimension. Linear arrays, rings, hypercubes, meshes, and tori all belong to this family. Several researchers have provided the results in favor of low-dimensional networks. Under the assumption of constant wire bisection width, Dally has shown that two-dimensional k-ary n-cube networks can offer the minimum latency with a linear wire delay model 4. Agarwal also showed that three or four-dimensional networks perform best under some other constraints, e.g., fixed node size, considerable switching delay, and so on'. Several new generation multiprocessors have chosen the k-ary n-cubes family as their interconnects.

### Shared Bus

A shared bus is a very simple way to connect several hosts together (Fig. 1.5(a)). A bus is usually heavily loaded, has long

![](img/ee6f45e0bb55740277c3dd78c38f2d88_23_0.png)

Figure 1.4: 2-D Mesh and Torus

![](img/ee6f45e0bb55740277c3dd78c38f2d88_23_1.png)

Figure 1.5: Bus Networks

propagation delay, and consumes more energy. Bus arbitration needs to be considered because only one processor at a time can use the bus. Therefore, the bus architecture is not very scalable, and cannot support a large number of processors. A hierarchical bus structure has been proposed to increase utilization and bandwidth, and to reduce contention (Fig. 1.5(b))10.

### Multi-stage Network

A multi-stage interconnect network (MIN) consists of more than one stage of switch elements which can be set up dynamically according to traffic requests. Processing nodes (or memory) are located at the ends of the MIN, and traffic is routed from one end

![](img/ee6f45e0bb55740277c3dd78c38f2d88_24_0.png)

![](img/ee6f45e0bb55740277c3dd78c38f2d88_24_1.png)

to the other. Different switch fabrics and interstage connections have been proposed for different MINs^9,21. Some examples are the Omega (or Shuffle-Exchange), Butterfly, Baseline networks, etc. (Fig. 1.6). We should note that some multi-stage networks are actually equivalent, for instance, Fig. 1.6 (a) is equivalent to (b) with some nodes in the middle stage re-ordered. All the paths in a MIN have the same latency, so the designer cannot take advantage of data locality in most applications.

### Crossbar

A crossbar switch is an interconnection in which each input is connected to each output through a path that contains a single switching node (Fig. 1.7). It offers the least traffic contention, but has the highest complexity. The cost is proportional to N^2 where N is the network size. Because of the high cost, the crossbar network is not very scalable in a large system.

| Network | size | diameter | bisection width | number of links | node deg | symmetry |
|---|---|---|---|---|---|---|
| Linear array | N | N - 1 | 1 | N - 1 | 2 | No |
| Ring | N | [N/2] | 1 | N | 2 | Yes |
| Binary tree | N = 2^n - 1 | 2(n - 1) | 1 | N - 1 | 3 | No |
| Hypercube | N = 2^n | n | 2^{n-1} | nN/2 | n | Yes |
| CCC | N = n2^n | 2n - 1 + [n/2] | 2^{n-1} | 3N/2 | 3 | Yes |
| 2-D Mesh | N = k^2 | 2(k - 1) | k | 2(N - k) | 4 | No |
| 2-D Torus | N = k^2 | 2[k/2] | 2k | 2N | 4 | Yes |
| k-ary n-cube | N = k^n | n[k/2] | 2k^{n-1} | nN | 2n | Yes |
| Shared Bus | N | 1 | 1 | 1 | 1 | Yes |
| Omega | N procs (N lg N)/2 sw | lg N + 1 | N/2 | N(lg N + 1) | 4 | No |
| Crossbar | N proc N^2 sw | 2 | N | N | 2 | Yes |

Table 1.1: Summary of network properties

Table 1.1 provides a summary of network characteristics, showing the relation between those properties and network size for different network topologies. Table 1.2 surveys the topologies used in some parallel systems. Most of the recent multiprocessor systems have chosen the low dimensional k-ary n-cube as the network interconnection because of their scalability for high bandwidth, regularity for easier data routing, and simplicity for efficient implementation.

## 1.2.3. Network Category

Networks also can be categorized based on interconnection status or node functionality. A network interconnection can be either static or dynamic. Static networks such as meshes and k-ary n-cubes have all their connections fixed without changing during execution. On the other hand, dynamic networks may change their channel configuration during the running time depending on data routing requirement, for example, multi-stage networks.

A network can also be either direct or indirect. In a direct network,

| Machine | Year | Topology | Remarks |
|---|---|---|---|
| CMU/C-mmp | 1972 | Crossbar | 16 processors × 16 memory. |
| Caltech/Cosmic Cube | 1983 | Hypercube | 64 nodes connected in a binary 6-cube. |
| Intel/iPSC | 1985 | Hypercube | 7 I/O ports form a 7-dim hypercube. |
| IBM/RP3 | 1985 | Omega | 512 processors. The interconnect consists of 2 networks. A network with 128 ports (4 levels of 4 × 4) and a combining network with 64 ports (6 levels of 2 × 2). |
| TMC/CM-2 | 1987 | Hypercube | CM-2 is made of 8 subcubes. Each subcube contains 16 matrix boards. A matrix board has 512 processors. |
| Cray/Y-MP | 1988 | Multi-stage Crossbar | 8 processors and 256 memory modules connected by 4 × 4 and 8 × 8 switches and 1 × 8 demux. |
| BBN/Butterfly | 1989 | Butterfly | A 3-stage 512 × 512 butterfly network constructed by 8 × 8 switches. |
| TMC/CM-5 | 1991 | Fat tree | 32 to 1024 processors (max. 16384 proc) bisection width of 1024 nodes is 5GB/s |
| KSR-1 | 1991 | Fat tree | 2 levels of ALLCACHE Engine hierarchy with the fat tree topology. Eng:0 has bandwidth 1GB/s, Eng:1 has 1, 2, or 4GB/s link bandwidth: 175MB/s full duplex max bisection width: 5.6GB/s |
| Intel/Paragon | 1991 | 2-D Mesh | 16 clusters (4 × 4 mesh) |
| Stanford/DASH | 1992 | 2-D Mesh | Each cluster has 4 PEs May extend to 512 clusters |
| MIT/J-Machine | 1992 | 3-D Mesh | 1024-node (8 × 8 × 16). Max. addressing limit: 65536 nodes (32 × 32 × 64) |
| Caltech/Mosaic C | 1992 | 2-D Mesh | 64 Mosaic chips are packaged in an 8 × 8 array on the circuit board. These boards can construct arbitrarily large 2-D arrays of nodes |
| Cray/T3D | 1993 | 3-D Torus | 2048 processors with peak 300 Gflops |
