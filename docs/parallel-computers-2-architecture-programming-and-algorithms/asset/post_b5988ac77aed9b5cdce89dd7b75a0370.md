

![](img/e827a1dffa5276576313dc41ef4c7c70_290_0.png)

FIGURE 3.19 Illustration of the algorithm to fan out a single item of data to all nodes in a perfect shuffle exchange network PSE(4).

To compare the effectiveness of the network switches described, we will look at all possible configurations of a 4096 processor array. In order to do this we also need a rough estimate of the cost of a given configuration. Thus we assume a cost function C, given by the number of permutations the switch can perform, excluding the identity permutation (i.e. C = m - 1). D_k and C are evaluated in table 3.2 for the 4096 processor example.

It can be seen from table 3.2 that the PSE and PSNN networks are the most cost effective for k = 1, but that the R and NN networks improve markedly for k = 2. Beyond this the returns in the R and NN networks diminish for increasing dimensionality. The PSE and PSNN networks show no benefits from increased dimensionality until k = p, when it can be seen that no network is any better than any other. Indeed it can easily be shown, using the algebra of permutations in §3.3.3, that all four networks are equivalent; the difference in cost reflects the increased bandwidth from multiple equivalent permutations.

| 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | Binary |
| 1 | 1 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 0 | |
| 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 | Decimal |
| | | | | | | | | | | | | | | | X | Exchange |
| | | | | | | | | | | | | X | X | X | X | Shuffle |
| | | | | | | | | | | X | X | X | X | X | X | Exchange |
| | | | | | | X | X | X | X | X | X | X | X | X | X | Shuffle |
| | | | X | X | X | X | X | X | X | X | X | X | X | X | X | Exchange |
| X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | Completed |

FIGURE 3.20 A diagram showing the fan out operation using the shuffle-exchange network. The binary and decimal addresses of the processors are shown at the top of the table and the operations performed are shown on the right of the table. The crosses represent the propagation of the information from address 0.

TABLE 3.2 Maximum distance $D_{a_3}$ in a 4096 processor array. The cost function $C$ is shown in parentheses.

| k | Q | R(a3) | NN(a3) | PSE(a3) | PSNN(a3) |
|---|---|---|---|---|---|
| 1 | 4096 | 4095 (1) | 2048 (2) | 23 (3) | 17 (4) |
| 2 | 64 | 126 (2) | 64 (4) | 22 (6) | 16 (8) |
| 3 | 16 | 45 (3) | 24 (6) | 21 (9) | 15 (12) |
| 4 | 8 | 28 (4) | 16 (8) | 20 (12) | 16 (16) |
| 6 | 4 | 18 (5) | 12 (12) | 18 (18) | 12 (24) |
| 12 | 2 | 12 (6) | 12 (12) | 12 (12) | 12 (12) |

It is perhaps not too surprising that the most common network found in processor arrays is the two-dimensional NN network as in the ILLIAC IV (McNttry 1970), ICL DAP (Flanders et al 1977), Goodyear MPP (Batcher 1980), GEC GRID (Robinson and Moore 1982), NTT AAP (Kondo et al 1983), Linkoping University LIPP (Ericsson and Danielson 1983), NCR GAPP (NCR 1984) and Southampton University RPA (Jesshope et al 1986). A recent exception is the connection machine (Hillis 1985), which uses, at least at the v.l.s.i level, the limiting case of any of these networks, with k = p. This is often called the binary hypercube network or just the cube network (see figure 3.15).

One may ask why the PSE II network has not found favour, since it provides a very cost effective solution to long-range communication. There are perhaps several answers concerning both its use and implementation. Many algorithms require local communication, and usually in some nearest-neighbour form, and yet it requires 2 log2 (N - 1) iterations for the PSE network to simulate a two-dimensional NN network (Siegel 1985). To put this in perspective, this is also the maximum distance through the network. This can be easily verified by considering the fact that 0 and N are adjacent in any NN switch and yet are the farthest separated in the PSE switch. The PSNN switch overcomes some of these limitations and the two-dimensional PSNN has been considered in many paper designs; it has the two-dimensional nearest-neighbour connections used in many algorithms, but also has additional long-range communication properties. The reason that this network has not to our knowledge been used in any implementation, lies in the implementation itself.

Unlike the NN networks, networks based on the perfect shuffle permutation cannot be partitioned. If you slice a NN(1) network in half, it can be connected by only two wires; even a divided NN(2) network requires only N^1/2. What is more important, each half of the NN network will also function as an NN network of reduced size. However, if any network containing the perfect shuffle permutation is divided in two, then N/2 wires are required to connect each half and neither half has any function on its own. There are three implications to this: the first is in design, as if the network cannot be partitioned, then it must be designed as a whole, there being little regularity to submodules; the second is related and concerns reliability, this is achieved through redundancy, but with no regularity, which is very expensive; the third concerns the number of wires between submodules, for in modern system wires are more expensive and detrimental to performance than logic gates. All three issues are increasingly important in the current era of v.l.s.i devices (see Chapter 6).

### 3.3.6 Multistage networks

In some situations it is required to connect one set of resources to another, so that any member of one set may access every member of the other set. One such example is found when providing switching between processors and memory banks, as in figure 3.1, where we wish to create a full access, shared-memory, multiprocessor system. Here it may be required that a given processor needs access to every memory bank in the system. To provide such access a full connection network is required.

We have already met the full crossbar network (figure 3.8), which is a full connection network, and also encountered its major disadvantage—that the number of gates required to implement it grows as the square of the number of inputs. To put this in perspective, consider it as an alternative to the single-stage networks considered in the previous section to connect 4096 processors. This would require at least 16 million transistors but probably many times more than this for a switch of reasonable performance. The two-dimensional NN switch on the other hand could be implemented in a mere 25 000 transistors.

Multistage networks can also provide a cheaper alternative to the complete crossbar switch, when a full connection network is required. These networks are based on a number of interconnected crossbar switches, the most common being built up from the 2 x 2 crossbar switch. This switch is illustrated in figure 3.21 and can generate two permutations and a further two broadcast mappings.

If one bit is used to control this switch then only the permutations in figure 3.21(a, b) will be selected. Using an array of N/2 such switches we can define the kth-order exchange switch, a single-stage network, which requires N/2 control bits as:

E_{(k)} = {ε_{(a,b)}} = σ_{(k)}E_{(1)}σ_{(k)}^{-1}. (3.29)

![](img/e827a1dffa5276576313dc41ef4c7c70_293_0.png)

FIGURE 3.21 2 x 2 switching element and mappings.

![](img/e827a1dffa5276576313dc41ef4c7c70_294_0.png)

![](img/e827a1dffa5276576313dc41ef4c7c70_294_1.png)

FIGURE 3.22 Benes network: (a) reduction of an N by N crossbar switch to two N/2 by N/2 crossbar switches and two exchange switches; (b) binary Benes network with full reduction and simplification (N = 8).

Alternatively if two control bits are used for each 2 x 2 crossbar, then all four mappings in figure 3.21 can be generated. Thus we can extend equation (3.29) to give the kth-order generalised exchange switch, which requires N control bits:

$$GE_k = \{e_k, 1_{kq}, u_{kq}, i_k\} = \sigma_k GE_1 \sigma_k^{-1}.$$ (3.30)

Here $1_{kq}$ and $u_{kq}$ are the upper and lower broadcast mappings which are defined by:

$$l_{kq}(x) = \{b_{kq}, ..., b_{k+1}, 1, b_{k-1}, ..., b_1\},$$ $$u_{kq}(x) = \{b_{kq}, ..., b_{k+1}, 0, b_{k-1}, ..., b_1\}.$$

#### (i) Connection networks

It was shown by Benes (1965) that the complete $N \times N$ crossbar switch could be reduced to two $N/2 \times N/2$ crossbar switches together with two N-input

