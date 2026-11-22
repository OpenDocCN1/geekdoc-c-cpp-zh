The major drawback of this implementation is the quadratic memory consumption of the cost matrix M. Assume we want to concurrently query a float-valued time series of length n = 128 against m = 2^20 time series then we have to allocate sizeof(float) * (n + 1)^2 ≈ 65 GB of memory. Fortunately, we can modify the quadratic memory algorithm to only use linear memory occupying sizeof(float) * 2 * (n + 1) ≈ 1 GB which easily fits into the RAM of a GPU. This can be achieved as follows. The relaxation of a cell M[i, j] only depends on two cells (diagonal and above) from the previous row and on one cell (left) in the same row. Thus it is sufficient to store merely two rows each of length n + 1 and subsequently interleave them using a cyclic indexing scheme.

```
```cpp
1 template <
2 typename index_t,
3 typename value_t> __host__...
4 value_t dtw(
5 value_t * query, // pointer to query
6 value_t * subject, // pointer to subject
7 index_t num_features) // number of time ticks (n)
8
9 // allocate two rows of the penalty matrix of shape 2 x (n+1)
10 const index_t lane = num_features+1;
11 value_t * penalty = new value_t[2*lane];
12
13 // Initialization is slightly different to the quadratic case
14 for (index_t index = 0; index < lane; index++)
15 penalty[index+1] = INFINITY;
16 penalty[0] = 0;
17
18 // traverse the graph in topologically sorted order
19 for (index_t row = 1; row < lane; ++) {
20 // here we have to compute cyclic indices {0,1,0,1,0,...}
21 const value_t q_value = query[row-1];
22 const index_t target_row = row & 1;
23 const index_t source_row = itarget_row;
24 // this is crucial to reset the zero from row zero to inf
25 if (row == 2)
26 penalty[target_row*lane] = INFINITY;
27
28 // now everything as usual
29 for (index_t col = 1; col < lane; col++) {
30 // cyclic indices for the score matrix
31 const value_t diag = penalty[source_row*lane+col-1];
32 const value_t abve = penalty[source_row*lane+col];
33 const value_t left = penalty[target_row*lane+col-1];
34 penalty[target_row*lane+col] = min(diag, abve, left) + q_value;
35 // traditional indices for the time series
36 const value_t t_residue = q_value-subject[col-1];
37
38 // relax the cell
39 penalty[target_row*lane+col] = residue+residue +
40
```
```