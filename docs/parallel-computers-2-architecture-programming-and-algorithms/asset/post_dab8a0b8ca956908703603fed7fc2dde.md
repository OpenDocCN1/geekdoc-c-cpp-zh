
![](img/e827a1dffa5276576313dc41ef4c7c70_284_0.png)

![](img/e827a1dffa5276576313dc41ef4c7c70_284_1.png)

FIGURE 3.13 The ring network R_11.

### (i) The ring network

This is the simplest of all networks; it consists of a ring of processors, with a unidirectional flow of information. This is illustrated in figure 3.13 and like all single-stage networks is an incomplete crossbar switch, which is defined as:

```
R = {i, x_p}.
```

### (ii) Nearest-neighbour networks

This is a simple extension of the ring network, which allows a bidirectional flow of information. It is illustrated in figure 3.14 and defined as:

```
NN = {x_p^{-i}, i, x_p}.
```

This network is simple and cheap to construct but is not very suitable for a large number of processors. However, it may be generalised to more than one dimension. For example, if P = Q^k and Q = 2^k, then the k-dimensional nearest-neighbour network can be defined as follows:

```
NN_{(k)} = {x_1 q_0 x_1^{-k} x_0^i q_1 i, x_k q_0 x_k^{-k} q_k for l = 1, ..., k}.
```

The ICL DAP uses this switching network with k = 2 and q = 6.

```
S_DAP = {x_12 x_21 x_6^{-1} x_1^{-6} x_2^{-6} x_1^{-1} x_6^{-1} x_6^{-1} x_12 x_12 x_6 x_12 x_6^{-1}}.
```

The permutations here can be considered as shifting north, south, east and west over a two-dimensional grid, with wraparound at the edges. The

![](img/e827a1dffa5276576313dc41ef4c7c70_285_0.png)

![](img/e827a1dffa5276576313dc41ef4c7c70_285_1.png)

FIGURE 3.14 The nearest-neighbour network NN_4.

ILLIAC IV also has a two-dimensional nearest-neighbour switching network, with q = 3, although here the periodicity is defined somewhat differently:

```
S_{IV} = \{ \alpha_{i(0)} \sigma_3^{-1}, \sigma_3^3 \alpha_{i(6)}, \alpha_{i(6)}, i \in \sigma_{i(0)} \sigma_3^2 \alpha_{i(3)} \sigma_3^{-6} \}.
```

It is interesting to note what happens when we take the limiting case of the nearest-neighbour network, with k = p = log_2 P. Here q = 1 and from (3.27a)

```
NN_{(p)} = \{ \epsilon_{i(p)} : i \text{ for } l = 1, \dots, k \}.
```

This describes the binary hypercube, whose structure consists of a hypercube of p dimensions with two processors per side. This is illustrated in figure 3.15 for p = 3, where it can be seen that the kth exchange is equivalent to exchanging information across the kth plane of symmetry (k = 1 plane shown).

### (iii) Perfect shuffle networks

The perfect shuffle has had strong support as a permutation on which to base a switching network (Stone 1971, Lang and Stone 1976, Lang 1976). The perfect shuffle switch is defined below and illustrated in figure 3.16:

```
\text{PS} = \{ \sigma_{(p)}^{-1}, i, \sigma_{(p)} \}.
```

It can be seen that this is not a very satisfactory switch, as it leaves four disconnected subsets of processors. Because of this the perfect shuffle exchange

![](img/e827a1dffa5276576313dc41ef4c7c70_286_0.png)

FIGURE 3.15 Illustration of the binary hypercube with eight nodes. The first plane of symmetry is shown.

![](img/e827a1dffa5276576313dc41ef4c7c70_286_1.png)

![](img/e827a1dffa5276576313dc41ef4c7c70_286_2.png)

FIGURE 3.16 Perfect shuffle network PS_17.

(Stone 1971) and perfect shuffle nearest-neighbour networks (Grosch 1979) have been proposed. These are defined below and are illustrated in figure 3.17 for N = 8.

```
PSE = {σ_{1p}^{-1}, i, ε_{1(1)} σ_{1p}},
```

![](img/e827a1dffa5276576313dc41ef4c7c70_287_0.png)

![](img/e827a1dffa5276576313dc41ef4c7c70_287_1.png)

FIGURE 3.17 Perfect shuffle exchange PSE(11) and perfect shuffle nearest-neighbour PSNN(11) networks; broken lines convert PSE(11) to PSNN(11).

PSNN = {σ(ρ₁), α₁ρ₁, i, x₁(ρₚ), σ(p)}.

Both of these switches can be generalised to more than one dimension, as for the nearest-neighbour switch. However in the limiting case k = p, both are equivalent to the binary hypercube.

## 3.3.5 Some properties of single-stage networks

Single-stage networks or switches can be used iteratively to simulate a connection network. By iteration we mean that after one pass through the switch, the output at a given processor will be passed on as input to the same or another switch setting. Thus, for a given network, it is important to know how many iterations will be required to establish a mapping. This may affect the speed of the computation, especially if a large number of iterations are required.

To compare the networks discussed above, we introduce the concept of distance through the network. For example, the distance between two nodes i and j in the network is defined as the number of iterations required to establish the mapping i → j. Having defined this we introduce two distance measures, which are a function of a given network and which give an indication of the effectiveness of the network. These measures were first

defined by Jesshope (1980b,c) and have been used to establish timing estimates for the manipulation of data in processor arrays (Jesshope 1980a,c). A more complete study of the simulation of one network by another can be found in Siegel (1985).

### (i) Maximum distance measure

The maximum distance measure D_ab, for a k-dimensional network, gives the maximum distance between any two nodes in the network. It gives a measure of the effectiveness of the network for problems which involve global communication. In one dimension of an R switch, the processor that is farthest from processor i is processor i - 1 and for the NN switch it is processor i + N/2. An inductive argument is given by Jesshope (1980b), which affirms the scaling by k as given in table 3.1. For the perfect shuffle networks it is simpler to consider the binary representation of the address of the nodes. Thus for the PSE switch, node i = {b_q, b_{q-1}, ..., b_1} is most distant from node j = {b_q, b_q, ..., b_1}. This mapping can therefore be performed in q - 1 perfect shuffles (shift bits left) and q first-order exchanges (complement first bit). For the PSNN switch, the nodes which are most distant are i and i + j, where j = {1 0 1 0 1 ...}. This again requires q - 1 perfect shuffles but only q/2 shifts (add one to i). The maximum distance in the PS switch is of course infinity. All of these results are summarised in table 3.1.

### (ii) Fan out, fan in measure

The fan out, fan in measure gives a measure of the distance required to propagate one piece of information to all nodes in the network, or its inverse, the reduction (collection) of information. This is an important measure for many divide and conquer algorithms (see Chapter 5). This mapping will require a number of parallel permutations (possibly under boolean control). For example, in one dimension of the NN or R switch, an algorithm to perform this is given in figure 3.18. It can be seen that the total number of shift permutations for one dimension is Q - 1 = 1 + 2 + 4 + ... + Q/2. For

![](img/e827a1dffa5276576313dc41ef4c7c70_289_0.png)

FIGURE 3.18 Illustration of the algorithm to fan out a single item of data to all nodes in a ring $R_{11}$, or nearest-neighbour network $NN_{13}$.

the PSE and PSNN networks, however, the algorithm is best considered in terms of the binary representation of the address or identifier of each processor. The algorithm is illustrated schematically in figure 3.19, showing data being propagated to all processors from processor number 0. Consider first the PSE network: the shuffle and exchange permutations are described in §3.3.2 by equations (3.11) and (3.12). These equations complement the least significant bit of the address of a processor and perform a circular left shift on the address of a processor respectively. Thus the problem can be more easily specified as one of generating the addresses of all processors from the source address by complementing the least significant bit of the address and left-circular-shifting the bits of the address.

An intuitive lower bound can be derived for the number of steps that are required to complete this operation. With the operations that are available, the address that is 'farthest' from the source address is that which is its complement. To complement an n-bit address requires n complement operations (least significant bit only) and n - 1 shift operations, giving a total of 2n - 1 operations. Figure 3.19 illustrates that by suitable masking all addresses can be generated while complementing the source address.

Implementing this algorithm on the PSE network, only one half of the exchanging data is ever actually used, either the left shift or right shift, depending on the parity of the source of the data. Therefore, exactly the same algorithm can be used in the PSNN network. The odd and even masked exchanges can be simulated in the same time using the left or right shifts of the NN network. The algorithm is illustrated in a different form in figure 3.20 and the above results for the fan out process are summarised in table 3.1.

TABLE 3.1 Properties of single-stage networks.

| Property | R_k(i) | NN_k(i) | PS_k(i) | PSE_k(i) | PSNN_k(i) |
|---|---|---|---|---|---|
| Maximum distance D_ab(i) | k(Q - 1) | kQ/2 | ∞ | k(2q - 1) | k(q + [q/2] - 1) |
| Fan out F_k(i) | k(Q - 1) | k(Q - 1) | ∞ | k(2q - 1) | k(2q - 1) |
