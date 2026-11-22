| S = 1 / ((1-P) + P/N) | S(P) = P - α(P - 1) |
|---|---|
| S is the speedup<br>P is the fraction of code that will be made parallel<br>N is the number of processors<br><br>**Amdahl's Law** | S is the speedup<br>P is the number of processors<br>α is the non-parallelized part of the program<br><br>**Gustafson's Law** |

FIGURE 1-8: Two laws for calculating speedup

Gustafson says "...speedup should be measured by scaling the problem to the number of processors not by fixing the problem size." [Gustafson, John L., "Reevaluating Amdahl's Law." Communications of the ACM, Volume 31, 1988]

Amdahl focused on the best speedup that could be obtained on a given problem size. Gustafson, on the other hand, contended that the problem size grows to match the resources available.

Amdahl's Law is sometimes used to paint a pessimistic picture of parallelism. Gustafson is far more optimistic, recognizing that programs grow to take up all resources available to them. Whether you use Gustafson's or Amdahl's Law, two things are true:

+   - The more code you remove from the serial part and make parallel, the better speedup you will achieve when executing code on modern multi-core architecture.

+   - The best parallel methods scale by solving bigger problems.

# Predicting Scalability

Scalability is an observation of the speedup of a program as the number of cores is increased. A scalable program is one that responds well to an increased number of cores. A perfectly scalable program runs twice as fast on a 4-core machine than on a 2-core machine, and runs four times faster on an 8-core machine. In practice, it is rare to achieve perfect scalability.

You can forecast the scalability of the code by increasing the number of cores in the speedup calculation and plotting the trend. Figure 1-9 shows the same code as in the previous section, with calculations for 1 to 6 cores. The reading at zero cores represents the original serial code.

The Work with no overhead line represents the speedup values without the overhead element being added to the equation.

The Large work with overhead and the Small work with overhead lines represent the speedup values taking into account the synchronization overhead.

As shown in the Work with no overhead line, the speedup flattens when there are four or more cores. The reason for this is that when the `for` loop is parallelized, the number of loops is shared among the available cores. Because the code has only four loops, a maximum of four `work()` functions can be called in parallel.