links, in this case

```
( 1 2 )
( 2 1 )
( 2 4 )
( 3 2 )
( 3 4 )
( 4 1 )
( 4 2 )
( 4 3 )
(4.2)
```

For instance, the (4,3) in the last row means there is an edge from vertex 4 to 3, corresponding to the 1 in row 4, column 3 of the adjacency matrix.

# 4.8.1 The Code

Here is Rds m code for this:

```
# inputs a graph adjacency matrix, and outputs a
# two-column matrix listing the edges emanating from
# each vertex, each row of the form (fvert,tvert),
# i.e. "from vertex" and "to vertex"
#
# arguments:
# adj: adjacency matrix
# links: edges matrix; shared, nrow(adj)^2 rows
# and 2 columns
# counts: numbers of edges found by each thread;
# shared; 1 row, length(cls) columns
#
# (i.e. 1 element per thread)
#
# in this version, the matrix links must be created
# prior to calling findlinks(); since the number of
# rows is unknown a priori, one must allow for the
# worst case, nrow(adj)^2 rows; after the run, the
# number of actual rows will be in
# counts[1,length(cls)], so that the excess
# remaining rows can be removed
findlinks <- function(adj,links,counts) {
require(parallel)
nr <- nrow(adj)
```