
![](img/ee6f45e0bb55740277c3dd78c38f2d88_33_0.png)

- (a) A single deep FIFO
- (b) Several virtual channel FIFOs

Figure 1.10: FIFO queue configurations.

other virtual channels, but the virtual channels which are associated with the same physical channel will compete with each other for the channel bandwidth.

When one virtual channel is blocked due to traffic contention, other virtual channels can still use the physical channel without being idle. Therefore, virtual channels can improve the network throughput substantially for heavily loaded traffic. Adding virtual channels and restricting the routing relation among some virtual channels can eliminate the circular channel dependency to avoid deadlock (Sec. 1.4). Many wormhole routing algorithms are based on virtual channels for deadlock avoidance. We will describe the channel dependency and some routing algorithms in detail in Sec. 1.4.

## 1.4. WORMHOLE ROUTING ALGORITHMS

In this section, we will give the theoretical background and definitions required to understand wormhole data routing. We then develop the routing algorithms in the following sections.

A routing algorithm decides where to send a packet according to its source, destination, and possibly local traffic conditions. An interconnection network, as defined in Sec. 1.2, is a uni-directed graph $G = (N,C)$, with vertices $N = \{n_1, n_2, \dots, n_n\}$ corresponding to the nodes and edges $C = \{c_1, c_2, \dots, c_n\}$ corresponding to the communication channels between nodes. For a channel $c_i$, the nodes $s_i$ and $d_i$ are the source and destination of $c_i$, such that source($c_i$)=$s_i$ and dest($c_i$)=$d_i$, respectively (Fig. 1.11). We have the following definitions:

### Definition 1 Routing Function $R$

A routing function $R : N \times N \rightarrow P(C)$, where $P(C)$ is the set of communication channels $C$, provides a set of alternative output channels to send a packet from the current node $n_c$ to the destination $n_d$, i.e., $R(n_c, n_d) = \{c_{o_1}, c_{o_2}, \dots, c_{o_p}\}$, where source($c_o$)=$n_c$.

A routing function defines all the permissible movements which can prevent deadlock and guarantee correct delivery according to the current position and destination. For an adaptive routing, we may have more than one possible output channel supplied by the routing function if $n_c \neq n_d$. On the other hand, for a deterministic routing, there is only one possible output channel given any pair $(n_c, n_d)$ if $n_c \neq n_d$.

### Definition 2 Local traffic $F$

Local traffic $F$ specifies the traffic conditions of the output channels in a node.

The local traffic variable $F$ may be very simple. For example, it might only indicate whether the output channel is busy or not busy. It may also be complicated. For example, we may have the traffic load of each output channel, e.g., available buffers left at the receiver, as the local traffic variable $F$.

### Definition 3 Selection function $S$

A selection function $S : P(C \times F) \rightarrow C$ considers the traffic conditions of all candidate routings to select an output channel from the set supplied by the routing function $R$.

The selection function will have effect on performance. For example, choosing a lightly loaded output to avoid traffic contention. The selection function also needs to be fair. When an output channel is the candidate of the routing function of several packets, the choice of which packet is granted to use this output channel has to be fair in order to ensure that starvation will not occur.

### Definition 4 Channel Dependency

For a given network and routing function $R$, the channel dependency graph $D = (C, E)$ is defined as: the channels $C$ are the vertices of $D$, and the edges $E$ are the pairs of channels connected by $R$: $E = \{(c_i, c_j) \mid c_i \in R(s_i, n) \text{ and } c_j \in R(d_i, n) \text{ for some destination } n \in N\}$

We call the above definition of channel dependency direct dependency because we can use $c_j$ immediately after $c_i$ to transmit data by the path $(c_i, c_j, \dots)$ to the destination $n$. The channel dependency is very important for the deadlock issue in data routing.

### Theorem 1 A routing function $R$ for a given network is deadlock-free if there is no cycle in the direct channel dependency graph $D$ 8.

Virtual channels (Sec. 1.3.3) have been used in many routing algorithms to break the cycles in the channel dependency graph to prevent deadlock. An example of deadlock avoidance by virtual channels is shown in Fig. 1.12. By adding virtual channels and restricting the routing function, for example, if a packet at node $n_0$ was coming from channel $C_3$, then it has to use channel $V_0$ instead of $C_0$ to node $n_1$, we can break the circular channel dependency as in Fig. 1.12(b).

Because of the importance of $k$-ary $n$-cube networks in the recent development of multiprocessors, we will describe some specific routing algorithms for the general $k$-ary $n$-cube networks in the following sections.

### 1.4.1. Deterministic Routing

In deterministic routing, the routing path is only dependent on the source and destination. When a packet is injected into a network, a unique path has been determined by its source and destination. In a $k$-ary $n$-cube network, the most commonly used routing algorithm

![](img/ee6f45e0bb55740277c3dd78c38f2d88_36_0.png)

![](img/ee6f45e0bb55740277c3dd78c38f2d88_36_1.png)

- (a) Adding virtual channels $V_0$ and $V_1$
- (b) Virtual channel dependency

Figure 1.12: Deadlock avoidance by adding virtual channels. $V_0$ is used instead of $C_0$ when $C_3$ is the previous channel.

is the e-cube algorithm, i.e., dimension-order routing algorithm⁷. The dimension-order routing algorithm has been implemented in most wormhole router designs due to its simplicity and low cost. In the dimension-order routing algorithm, messages are routed in a strictly ascending order of dimensions. Each packet is routed in one dimension at a time: it takes hops in dim0 (if any), then in dim1 (if any), and so on until it reaches its destination. Therefore, there is only a pre-determined path between any pair of source and destination nodes. If there is no wrap-around connection in each dimension, then the dimension-order routing is deadlock-free because only lower dimensional channels can wait for higher dimensional channels, but higher dimensional channels do not wait for any lower dimensional channel. Channels in the same dimension will not have circular wait since there are no wrap-around connections in all dimensions. So there is never a cycle in its channel dependency.

However, if there are wrap-around connections, then deadlock may occur potentially. Dally has developed a deadlock-free routing algorithm for $k$-ary $n$-cubes with wrap-around connections by adding virtual channels⁷. Each physical channel is divided into two virtual channels: lower and upper channels. A packet generated in a source node starts from a lower channel in the lowest dimension on its path to the destination. The packet continues in the lower channels until it goes through the wrap-around connection if necessary. It jumps to upper channels after it takes the wrap-around connection. The packet returns to lower channels when it is routed to a higher dimension.

### Theorem 2 In a $k$-ary $n$-cube with wrap-around connections, two virtual channels per physical link can provide deadlock-free dimension-order routing.

Proof: We label each virtual channel as $c_{(a_0, a_1, \dots, a_{n-1}), dir, dim, vc}$, where $(a_0, a_1, \dots, a_{n-1})$ is the coordinate of the source node of this link, $dir$ is the virtual channel direction (+ or -), $dim$ is the current dimension (from 0 to $n-1$), and $vc$ indicates it is a lower ($vc=0$) or upper ($vc=1$) virtual channel. Then we can assign a value $V$ to each virtual channel based on its label:

```
V(c_{(a_0, a_1, \dots, a_{n-1}), dir, dim, vc}) = 
\begin{cases} 
2k \cdot (dim-1) + k + vc + a_{dim} & \text{if } dir = + \\
2k \cdot (dim-1) + k + vc + (k-1-a_{dim}) & \text{if } dir = - 
\end{cases} (1.4)
```

The channel dependency of the dimension-order routing function $R$ have the following possible relations:

- $(c_{(a_0, a_1, \dots, a_{dim}+1, \dots, a_{n-1}), +, dim, 0}, c_{(a_0, a_1, \dots, a_{dim}+1, \dots, a_{n-1}), +, dim, 0})$
- $(c_{(a_0, a_1, \dots, a_{dim}=k-1, \dots, a_{n-1}), -, dim, 0}, c_{(a_0, a_1, \dots, a_{dim}=0, \dots, a_{n-1}), -, dim, 1})$
- $(c_{(a_0, a_1, \dots, a_{dim}, \dots, a_{n-1}), -, dim, 0}, c_{(a_0, a_1, \dots, a_{dim}-1, \dots, a_{n-1}), -, dim, 0})$
- $(c_{(a_0, a_1, \dots, a_{dim}=0, \dots, a_{n-1}), -, dim, 0}, c_{(a_0, a_1, \dots, a_{dim}=k-1, \dots, a_{n-1}), -, dim, 1})$
- $(c_{(a_0, a_1, \dots, a_{dim}=k-1, \dots, a_{n-1}), +, dim, 1}, c_{(a_0, a_1, \dots, a_{dim}+1, \dots, a_{n-1}), +, dim, 0})$
- $(c_{(a_0, a_1, \dots, a_{dim}, \dots, a_{n-1}), +, dim, 1}, c_{(a_0, a_1, \dots, a_{dim}+1, \dots, a_{n-1}), +, dim, 1})$
- $(c_{(a_0, a_1, \dots, a_{dim}=k-1, \dots, a_{n-1}), +, dim, 1}, c_{(a_0, a_1, \dots, a_{dim}=0, \dots, a_{n-1}), +, dim, 0})$

Based on the assignment by Eq. 1.4, all the channel dependency only increases the virtual channel value $V$ when a packet travels from the source to destination. Therefore, there is no cycle in the channel dependency graph, and it is deadlock-free.

Fig. 1.13 shows examples of the dimension-order routing in a 2-D torus. For the path (3,1) → (0,1) → (0,0) → (0,3), the virtual channel values $V$ defined by Eq. 1.4 are 3 → 10 → 11, i.e., in a strictly ascending order. Because the maximum distance between the source and
