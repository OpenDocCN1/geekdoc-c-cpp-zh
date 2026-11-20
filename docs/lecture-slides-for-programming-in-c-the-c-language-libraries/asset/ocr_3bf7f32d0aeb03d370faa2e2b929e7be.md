+   - suppose that cache has size $M$ with block size $B$ and $N = M/B$ entries
+   - cache is said to be tall if $N > c'B$ for some sufficiently large constant $c' \ge 1$; otherwise, said to be short
+   - essentially, tall property ensures that $N$ exceeds $B$ by large enough margin that any (possibly non-contiguous) data of size $D$ is guaranteed to fit in cache if $D \le M$
+   - that is, if size of some data does not exceed cache size, then that data must fit in cache
+   - this is not the case for short caches
+   - for example, $n \times n$ block of elements inside larger array stored in row-major order with $n^2 < M$ will not necessarily fit in cache

![](bbox=[0.25, 0.69, 0.75, 0.91])