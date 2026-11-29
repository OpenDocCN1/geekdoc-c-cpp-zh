Gustafson's Law tells us what has been confirmed by benchmarking tests of large High Performance parallel computations' the parallel speedup increases with decreasing s where s is the Gustafson serial fraction defined in formula B.4. The fraction s is smaller for larger problem sizes. So, for large problems the speedup approaches p. What has been considered so far is a simple bimodal case where the program runs either sequentially or in parallel on p processors. A more general case considered by [7] is when we deal with an algorithm that has several components whose sizes measured in flops are different and they are executed with variable flop rates.

Assume that the component Pi of size Ni Flops is processed at the rate Ri. All parts are executed consecutively in some order. The bimodal computing is a special case for i=2. In the general case, the average flop rate can be calculated from the equation B.8.

```
R_{Average} = \frac{N}{\sum_i \frac{N_i}{R_i}} (B.8)
```

where

```
N = \sum_{i=1}^n N_i (B.9)
```

# General performance estimation.

Both Amdahl's Law and Gustafson's Law do not take into account communication in parallel computation. Several attempts have been made to include communication into the parallel computing performance analysis. One of them is by Karp-Flatt [3], who established an experimental method for detecting and analyzing impacts of communication on parallel computing performance. A sketch of the Karp-Flatt method is presented below. Recall that the total parallel time for parallel program execution is:

```
T_{Tot}(n, p) = T_{1s} + \frac{T_{1p}}{p} + T_{comm} (B.10)
```

And T1 = T1s + T1p. A serial fraction measuring total sequential time including communication is:

```
e = \frac{(T_{1s} + T_{comm})}{T_1} (B.11)
```

Recall that speedup has been defined as

```
S_p = \frac{T_1}{T_{Tot}} (B.12)
```