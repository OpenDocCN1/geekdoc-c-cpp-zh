![](bbox=[0.2, 0.11, 0.63, 0.36])

FIGURE 9.4 Speedup of the multi-threaded mergesort of Listing 9.11 over quicksort. Data consisted of type int arrays, sized at 10^7 and 10^8 elements. Displayed data points were averaged over 10 runs.

An important observation is that our parallel mergesort does not differ in the total number of comparisons performed from a plain-vanilla mergesort. The first phase where quicksort is required \( M \frac{N}{M} \lg \frac{N}{M} = N \lg \frac{N}{M} \) comparisons, while the reduction phase requires \( \sum_{i=1}^{\lg M} 2^i \frac{N}{2^i} \lg \frac{N}{2^i} = N \lg(M) \) comparisons in the worst case. The two combined account for a total of \( N \lg(\frac{N}{M}) + N \lg(M) = N \lg(N) \) comparisons. This means that the performance gain observed is the result of the parallel execution and does not stem from a fundamental change in the algorithmic approach. Naturally, linear-complexity sorting algorithms like bucket sort could form the basis for extracting much better performance if they are properly formulated for parallel execution.

Comparing the map-reduce Qt implementation with the OpenMP-based mergesort implementation of Section 8.13 reveals that the extra effort involved in the development of the Qt version paid off. For the map-reduce version we used \( M = 256 \) blocks based on the previous tests. The measured speedup curves are shown in Fig. 9.5. The performance difference is attributed to the fact that the map-reduce algorithm is a “hybrid” one with quicksort providing a better utilization of the 32 MiB of L3 cache per CCX of the 3900X CPU, for the first phase of the algorithm.

# 9.4.6 A case study: multi-threaded image matching

The problem of finding among a set of images a subset that best matches a target image is a typically computationally expensive problem that would benefit from parallel execution. In this section, it serves to exemplify the expressive power of the map/reduce/filter formulation.