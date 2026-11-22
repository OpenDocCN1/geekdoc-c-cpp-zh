
![](img/e827a1dffa5276576313dc41ef4c7c70_526_0.png)

FIGURE 5.18 The selection of the best algorithm for calculating m fast Fourier transforms each of length n, on a computer with natural parallelism approximately m or n, for which the A + B scheme is the best method for calculating a single transform (see figure 5.17). The best serial FFT is applied in parallel to the transforms, MULTFT, or the A + B scheme is applied sequentially, (A + B)seq. In this case a single curve applies for all values of $n^{1/2}$, and divides the regions of the (n, m) plane in which either the MULTFT or (A + B)seq scheme has the better performance. The open circles are interpolated from the measured results of Temperton (1979b) on the CRAY-1.

The full curve in figure 5.18 is a plot of equation (5.101a) and shows the region of the (n, m) plane in which either the MULTFT or the (A + B)seq scheme has the superior performance. We note that equation (5.101a) is independent of $n^{1/2}$ and a single curve applies for all computers. We conclude, roughly speaking, that if the number of systems to be transformed exceeds one tenth of the length of the systems, then it is advantageous to use the best serial algorithm on all systems in parallel, rather than the best parallel algorithm on each system in sequence. Temperton (1979b) compared the actual performance of two FORTRAN codes on the CRAY-1 for algorithms comparable to MULTFT and the (A + B)seq scheme. His measurements are shown as the open circles and the broken line. The trend of Temperton's measurements agrees with the predictions of the simple theory given above, and would be in absolute agreement if the predicted speed of MULTFT relative to the (A + B)seq scheme were increased by a factor between two and three. Such relative behaviour might be expected because the MULTFT algorithm has much simpler indexing than the (A + B)seq scheme (the increment of the innermost vectorised loop over the m systems is always unity) and memory is therefore accessed in the most favourable fashion.

Figure 5.19 is a similar comparison between MULTFT and the sequential application of the PARAFT algorithm. It is for use when we conclude from figure 5.17 that PARAFT is the best algorithm for performing a single transform. The following limiting values may be useful:

$$m = \begin{cases} 0.625n, & n \ll n_{1/2} \\ 0.454n_{1/2}, & n = n_{1/2} \end{cases} \quad (5.102a) \quad (5.102b)$$

and for large n a limiting value of m is reached
$$m = 1.67n_{1/2}, \quad n \gg n_{1/2} \quad (5.102c)$$

## 5.5.5 Routing considerations

The above performance comparisons have been made on the assumption that routing delays (see §5.1.4) do not make an important contribution to

![](img/e827a1dffa5276576313dc41ef4c7c70_527_0.png)

FIGURE 5.19 The selection of the best algorithm for calculating m fast Fourier transforms each of length n, on a computer with a natural parallelism of approximately n or m, and for which the PARAFT algorithm is the best method of calculating a single transform (see figure 5.17). PARAFT is applied sequentially to the m transforms, PARAFT_seq. The curve shows the boundary in the $(n/n_{1/2}, m/n_{1/2})$ plane between regions in which either the MULTFT or PARAFT_seq method has the better performance.

the execution time. Such delays only affect the performance of processor arrays on which the PARAFT algorithm is most likely to be the best from the point of view of arithmetic operations (see figure 5.17). We will therefore consider the routing problem for this algorithm. The routing delay will obviously depend on the connectivity pattern between the processors of the array. We will therefore consider a general class of such processor connections, which includes most of the processor arrays that have been manufactured. The treatment here follows that of Jesshope (1980a) who gives a comprehensive analysis of the implementation of fast radix-2 transforms on processor arrays. Further results on routing and transpositions in processor arrays are given by Jesshope (1980b, c). In addition to the above, Nassimi and Sahni (1980) consider the implementation of bit-reversal and the perfect shuffle.

Let us consider a processor array with P processors, arranged in a cartesian k-dimensional array with Q processors in each coordinate direction, then

$$P = Q^k \tag{5.103a}$$

and, in accordance with normal practice, we take Q to be a power of 2

$$Q = 2^a, \quad q = 1, 2, \dots \tag{5.103b}$$

Each processor has access to data in its own memory and that of its immediate neighbours in each coordinate direction. Note, in particular, that diagonal connections are not present. For the case $q \geqslant 2$ this connectivity pattern requires 2k connections to each processor and kP data paths for the whole array, if we assume that a data path can be used for transferring data in either direction. For the case $q = 1$ the above counts are halved. At the edges of the array the processors are connected in a periodic sense in each dimension. If $l$ represents the coordinate direction and $i_l$ the coordinate in the $l$th direction, periodicity means that all coordinates are interpreted mod Q†, hence

$$0 \leqslant i_l \leqslant Q-1, \quad l = 1, 2, \dots, k \tag{5.104a}$$

† mod is short for modulo.

and nearest-neighbour connectivity means that processors are connected if their coordinates differ by ±1 in one, and only one, coordinate direction.

We wish to use the above k-dimensional array as a store for a one-dimensional array $\{f_i, i = 1, \dots, n\}$ of data to be transformed. To avoid complication we shall assume that the number of processors equals the number of data. Numbering the processors sequentially along the 1st, 2nd to the $k$th dimension we have the correspondence

$$i = i_1 + i_2 Q + i_3 Q^2 + \dots + i_k Q^{k-1} \tag{5.104b}$$

and nearest-neighbour connectivity means that processor $i$ is connected to:

$$(i \pm 1) \mod Q, (i \pm Q) \mod Q^2, \dots, (i \pm Q^{k-1}) \mod Q^k \tag{5.104c}$$

Computers that fall into the above class of connectivity are:

- (a) ILLIAC IV $P = 64, k = 2, Q = 8$, and processor $i$ connects with $(i \pm 1, i \pm 8) \mod 64$. Note that although the internal connections are two-dimensional, the edge connections treat the array as a periodic one-dimensional structure. For this reason the machine is not strictly speaking in the class;
- (b) ICL DAP $P = 4096, k = 2, Q = 64, q = 6$, and processor $i$ connects with $(i \pm 1) \mod 64, (i \pm 64) \mod 4096$;
- (c) HYPERCUBE (binary) $P = 16, k = 4, Q = 2, q = 1$, and processor $i$ connects with $(i \pm 1) \mod 2, (i \pm 2) \mod 4, (i \pm 4) \mod 8, (i \pm 8) \mod 16$.

We see that the problem of providing $kP$ data paths limits the dimensionality of practical arrays to two when the number of processors is large. The highest level of connectivity is given by the Hypercube (Millard 1975) which takes $Q = 2, 3$ or $4$ and $k=4$. Computers that do *not* fall into the above class are those that provide diagonal connections within the network, for example CLIP at University College, London (Duff 1978, 1980a, 1980b) that provides connections to the nearest eight processors in a two-dimensional array, whereas our definition only allows connections to the nearest four processors.

In the PARAFT algorithm the routing takes place entirely in the DO 20 loop of figure 5.16 in which a partial reordering takes place at every stage. In the first and third statements, values of $\mathbf{F}$ separated by N2L1 = $n/2^{l+1}$ are shifted to lie under each other. A similar shift and negation takes place in the second and fourth statement. If we take the case of the Cooley-Tukey algorithm without reordering, the PARAFT algorithm can be simplified and rephrased as follows:

For $l = 0, 1, \dots, \log_2(n) - 1$ do (5.105a)

- (a) Disable even groups of $n/2^{l+1}$ processors and multiply by a prestored array of phase factors.
- (b) Route all data $n/2^{l+1}$ nodes through the linear connectivity network modulo $2n/2^{l+1}$ and store in a temporary workspace. If no cyclic connections exist in the network modulo $2n/2^{l+1}$, then this step must be performed in two masked steps, routing the odd and even groups of $n/2^{l+1}$ elements in opposite directions.
