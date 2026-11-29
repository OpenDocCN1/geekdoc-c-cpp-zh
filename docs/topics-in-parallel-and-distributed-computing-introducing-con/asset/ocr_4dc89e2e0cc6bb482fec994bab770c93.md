| | 1 | 1 | 1 | 2 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 6 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|

How do we keep track of the partitions? We use segment bits stored in a segment list. Let us call it seg. Then seg[i] is 1 if index i begins a segment, and it is 0 otherwise. Here is what seg and the data above, let us call it x, should look like before each step above:

| index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| seg | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| x | 4 | 6 | 2 | 1 | 3 | 7 | 4 | 2 | 5 | 6 | 1 | 2 | 1 | 3 |

| seg | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| x | 2 | 1 | 3 | 2 | 1 | 2 | 1 | 3 | 4 | 4 | 6 | 7 | 5 | 6 |

| seg | 1 | 1 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 1 | 1 | 0 | 1 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| x | 1 | 1 | 1 | 2 | 2 | 2 | 3 | 3 | 4 | 4 | 5 | 6 | 6 | 7 | 7 |

We can create segmented scan operations, which are just like the regular scan operations except that they treat each segment separately. For example, in the second seg and x lists above, here is what a segmented plus-scan would produce:

| seg | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| x | 2 | 1 | 3 | 2 | 1 | 2 | 1 | 3 | 4 | 4 | 6 | 7 | 5 | 6 |
| result | 0 | 2 | 3 | 6 | 8 | 9 | 11 | 12 | 0 | 4 | 0 | 6 | 13 | 18 |

How do we implement segmented scan operations? We will see a little later that we can implement them with unsegmented scans, if we think outside the box. We will also need segmented reductions. Once we have segmented scans and reductions, we can perform quicksort.

Here is how we perform one partitioning step in parallel (refer to Figure 9.5 for a running example):

+   1. In each segment, take the first item as the pivot in that segment, and copy-scan it throughout the segment. For example, let us start with the segments shown by seg and x in Figure 9.5. The segmented copy-scan gives the list pivot in the figure.

+   2. As in the unsegmented partitioning algorithm, compute three Boolean lists: less[i] indicates whether x[i] < pivot[i]; eq[i] indicates whether x[i] = pivot[i]; and greater[i] indicates whether x[i] > pivot[i].