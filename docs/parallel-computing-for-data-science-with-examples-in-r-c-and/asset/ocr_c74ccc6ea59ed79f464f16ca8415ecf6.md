Consider the node that has the responsibility for calculating block (i,j) of the product C, which it calculates as

$C_{ij} = A_{i1}B_{1j} + A_{i2}B_{2j} + ... + A_{ii}B_{ij} + ... + A_{i,m}B_{m,j}$ (12.13)

It will be convenient here (only in this section) to number rows and columns starting at 0 instead of 1, as the code uses the mod operator based on that setting. Now rearrange (12.13) with $A_{ii}$ first:

$A_{i1}B_{ij} + A_{i,i+1}B_{i+1,j} + ... + A_{i,m-1}B_{m-1,j} + A_{i0}B_{0j} + A_{i1}B_{1j} + ... + A_{i,i-1}B_{i-1,j}$ (12.14)

The algorithm is then as follows. The node which is handling the computation of $C_{ij}$ does this (in parallel with the other nodes which are working with their own values of i and j):

```
iup = i+1 mod n;
idown = i-1 mod m;
for (k = 0; k < m; k++) {
    km = (i+k) mod m;
    broadcast(A[i,km]) to all nodes handling row i of C;
    C[i,j] = C[i,j] + A[i,km]*B[km,j]
    send B[km,j] to the node handling C(idown,j]
    receive new B[km+1 mod m,j] from the node
    handling C[iup,j]
}
```

The main idea is to have the various computational nodes repeatedly exchange submatrices with each other, timed so that a node receives the submatrix it needs for its computation “just in time.”

The algorithm can be adapted in the obvious way to nonsquare matrices, etc.

# 12.3.1.3 Overhead Issues

In a cluster context, the usual overhead issues of network communication are central.