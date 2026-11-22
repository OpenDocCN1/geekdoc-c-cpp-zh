is easy to do efficiently. However, there are serious overhead issues on any platform, as we'll see.

Denote our desired product by AB. Let's suppose for the sake of simplicity that each of the matrices to be multiplied is of dimensions n x n. Let p denote the number of "processes," such as shared-memory threads or message-passing nodes.

# 12.3.1 Multiplication on Message-Passing Systems

Sections 1.4.4 and 12.2 showed how to parallelize a matrix-vector product computation in snow, by breaking the matrix rows into tiles, and then exploiting the tiling properties of matrices. Computation of matrix-matrix products can be done in the same way. But there are more sophisticated methods available.

# 12.3.1.1 Distributed Storage

Recall the concept of breaking files into chunks, such as with the Hadoop Distributed File System. Typical algorithms for the message-passing setting assume that the matrices A and B in the product AB are stored in a distributed manner across the nodes, in a cluster, and that the product will be distributed too.

In addition to formal MapReduce settings, this situation could arise for several reasons:

+   - The application is such that it is natural for each node to possess only part of A and B.

+   - One node, say node 0, originally contains all of A and B, but in order to conserve network communication time, it sends each node only parts of those matrices.

+   - An entire matrix would not fit in the available memory at the individual nodes.

# 12.3.1.2 Fox's Algorithm

For ease of exposition, let's assume that √p evenly divides n, and partition each matrix into tiles of size √p × √p. Each matrix will be divided into m rows and m columns of blocks, where m = n / √p.