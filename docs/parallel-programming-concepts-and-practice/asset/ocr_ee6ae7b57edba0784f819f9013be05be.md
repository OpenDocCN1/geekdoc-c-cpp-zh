+   8.4 Additional Exercises .................................................... 309
+   References .................................................................... 312

# 8.1 WARP INTRINSICS AND ATOMIC OPERATIONS (PARALLEL REDUCTION)

Up to this point, we have used registers to exclusively store state variables such as indices or intermediate values. This section shows you how to use the enormous amount of registers per SM as data storage. Historically, registers have been designed as thread-local memory that can exclusively be manipulated in the scope of a single thread. Since 32 threads within a warp are concurrently executed in lock-step manner, one might want to share information between them. The traditional approach would employ shared memory for inter-thread communication. Starting from the Kepler generation, CUDA introduced so-called warp intrinsics to achieve the same. They offer two advantages: firstly, they communicate more efficiently and secondly we can save valuable space in shared memory which can be now used to cache other quantities. Another important technique allowing for the concurrent access of memory without race-conditions is the use of atomic operations. Throughout the rest of this section we will demonstrate both techniques in detail.

# SEGMENTED PARALLEL REDUCTION

In the following, we develop a simple algorithm for parallel reduction based on warp intrinsics. Assume you want to process a data matrix \( D_{ij} = S_j^{(i)} \) storing \( m \) one-dimensional time series of fixed length \( n \). The index \( i \) enumerates the time series and \( j \) denotes the time ticks. A popular preprocessing technique in the field of time series data mining is \( z \)-normalization which adjusts the mean and variance of each sequence

\( z(S_j^{(i)}) = \frac{S_j^{(i)} - \mu^{(i)}}{\sigma^{(i)}} \) . (8.1)

where \( \mu^{(i)} \) and \( \sigma^{(i)} \) are the individual means and standard deviations of each of the \( m \) time series. Note that a similar technique is applied during batch normalization of deep neural networks [12]. Afterwards, each time series has vanishing mean and unit variance. Z-normalization is usually applied to remove offsets and variability in amplitudes in order to allow robust classification in a subsequent phase. A traditional fine-grained parallelization approach would process one time series per thread block. The corresponding sums could be evaluated in shared memory using parallel reduction

\( \mu^{(i)} = \frac{1}{n} \sum_{j=0}^{n-1} S_j^{(i)} \text{ and } \sigma^{(i)} = \sqrt{\frac{1}{n-1} \sum_{j=0}^{n-1} (S_j^{(i)} - \mu^{(i)})^2} \) . (8.2)

Note that a coarse-grained parallelization scheme where each thread processes one time series is also conceivable. However, you would have to transpose the data matrix to guarantee coalesced memory accesses. Here, we can achieve the same without transposition. For the sake of simplicity, assume that \( n = 32 \) such that we can process all time ticks within a single warp. Our to be implemented algorithm can be split into four phases: