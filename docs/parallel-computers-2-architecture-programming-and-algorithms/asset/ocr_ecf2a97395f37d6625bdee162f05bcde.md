![](bbox=[0.235, 0.105, 0.755, 0.175])

![](bbox=[0.255, 0.185, 0.645, 0.405])

FIGURE 3.13 The ring network R_11.

# (i) The ring network

This is the simplest of all networks; it consists of a ring of processors, with a unidirectional flow of information. This is illustrated in figure 3.13 and like all single-stage networks is an incomplete crossbar switch, which is defined as:

```
R = {i, x_p}.
```

# (ii) Nearest-neighbour networks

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