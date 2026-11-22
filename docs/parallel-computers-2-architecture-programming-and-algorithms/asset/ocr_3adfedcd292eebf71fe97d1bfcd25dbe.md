the execution time. Such delays only affect the performance of processor arrays on which the PARAFT algorithm is most likely to be the best from the point of view of arithmetic operations (see figure 5.17). We will therefore consider the routing problem for this algorithm. The routing delay will obviously depend on the connectivity pattern between the processors of the array. We will therefore consider a general class of such processor connections, which includes most of the processor arrays that have been manufactured. The treatment here follows that of Jesshope (1980a) who gives a comprehensive analysis of the implementation of fast radix-2 transforms on processor arrays. Further results on routing and transpositions in processor arrays are given by Jesshope (1980b, c). In addition to the above, Nassimi and Sahni (1980) consider the implementation of bit-reversal and the perfect shuffle.

Let us consider a processor array with P processors, arranged in a cartesian k-dimensional array with Q processors in each coordinate direction, then

```
$P = Q^k$ (5.103a)
```

and, in accordance with normal practice, we take Q to be a power of 2

```
$Q = 2^a, \quad q = 1, 2, \dots .$ (5.103b)
```

Each processor has access to data in its own memory and that of its immediate neighbours in each coordinate direction. Note, in particular, that diagonal connections are not present. For the case q >= 2 this connectivity pattern requires 2k connections to each processor and kP data paths for the whole array, if we assume that a data path can be used for transferring data in either direction. For the case q = 1 the above counts are halved. At the edges of the array the processors are connected in a periodic sense in each dimension. If l represents the coordinate direction and i_l the coordinate in the lth direction, periodicity means that all coordinates are interpreted mod Q†, hence

```
$0 \leqslant i_l \leqslant Q-1, \quad l = 1, 2, \dots, k,$ (5.104a)
```

and nearest-neighbour connectivity means that processors are connected if their coordinates differ by ±1 in one, and only one, coordinate direction.

We wish to use the above k-dimensional array as a store for a one-dimensional array {f_i, i = 1, ..., n} of data to be transformed. To avoid complication we shall assume that the number of processors equals the number of data. Numbering the processors sequentially along the 1st, 2nd to the kth dimension we have the correspondence

```
$i = i_1 + i_2 Q + i_3 Q^2 + \dots + i_k Q^{k-1},$ (5.104b)
```

† mod is short for modulo.