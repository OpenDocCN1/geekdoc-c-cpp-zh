![](bbox=[0.15, 0.11, 0.85, 0.49])

FIGURE 4.3 An example of the selection from an array A using integer vectors (IV and JV): (a) the projection selection; (b) a general mapping in one and two dimensions of the array.

I, J and K are integer arrays. In general I, J and K must either be integer scalars or integer arrays which conform to the slice produced (i.e. those dimensions in which the whole range is implied). The concept of conformity is discussed in more detail later.

Selection using boolean array objects Another selection mechanism which can be applied to array objects uses conforming logical arrays or expressions. Selection is made depending on the truth value of the logical selector. Thus the ith element may be selected from a one-dimensional array by indexing it with a one-dimensional boolean array with the value 'true' in the ith element. The arrays must of course conform. Similarly the same boolean array could have been used to select either a row or column vector from a two-dimensional array or matrix. These examples are illustrated in figure 4.4.

All of the examples given above use this form of indexing as a rank-reducing selection mechanism. DAP FORTRAN (see §4.3.2) for example insists on this restriction. However it is possible, although perhaps not desirable, to extend this form of indexing so that it becomes range-reducing. In this case the boolean vector above would have a number of elements set to true, and