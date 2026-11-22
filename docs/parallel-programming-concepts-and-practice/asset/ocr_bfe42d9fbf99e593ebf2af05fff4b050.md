![](bbox=[0.285, 0.118, 0.695, 0.453])

# FIGURE 10.4 Behavior of UPC++ to access shared arrays.

We use vector update (sometimes called AXPY) in this section as the example to show how to exploit global address space to distribute data and workload among threads. This numerical routine receives as input two vectors x and y of length n, as well as a scalar value α, and it updates all the elements i of vector y (0 ≤ i < n) as follows:

```
for (i=0; i<n; i++) y[i] = alpha * x[i] + y[i];
```

As the computation cost of each element / is the same, the workload can be distributed among threads so that each one processes the same number of elements. Even though different types of distribution could be used, it is important to maximize memory affinity. For example, consider a block-cyclic distribution where each block has two elements and the vector length is a multiple of two. Fig. 10.5 illustrates an example with three threads, arrays of length 10, and each thread computing the elements with affinity.

As previously mentioned, UPC++ shared arrays are useful structures to represent distributed data, as blocks are allocated into different memory parts. Listing 10.3 shows the initialization of the shared arrays used for the AXPY routine. This code starts with the initialization of the UPC++ environment (Line 6), the extraction of the number of threads and the id (Lines 7 and 8), and the parameter checking (Lines 10 to 35). The two shared arrays are created in Lines 38 and 39 by specifying that blocks have two floats (in the template) and the total size of the array (in parenthesis) is n, previously received as parameter. In the loop between Lines 47 and 52 each thread initializes the elements with affinity within the arrays.