
```python
# Meld k 2-tuples together on p processors with m items per
# processor. lists is a list of k lists. Each of these 2-tuples
# consists of two lists. The first list contains data to be melded,
# and the second list has a 1 if the data in the corresponding
# position of the first list is to be melded, and 0 otherwise.
# Assumes that there are p processors, n > p, m = n / p, and
# processor i works on x[i*m] through x[i*m + m-1]. Takes O(mk +
# beta) time in parallel with p processors.
def meld(lists):
    n = m * p
    result = [None] * n
    k = len(lists)
    do_in_parallel(meld_operation, result, lists, k, m)
    barrier()
    return result

# Operation to store into the jth item of the result in processor i.
# Goes through all k 0/1 lists, and when it finds a 1 in the jth
# item of processor i, puts the data in the jth item of processor i
# into the result.
def meld_operation(i, j, result, lists, k, m):
    for h in range(k):
        if lists[h][1][i*m + j] == 1:
            result[i*m + j] = lists[h][0][i*m + j]
```

### LISTING 9.9 The meld function.

## 9.5.2 PERMUTE OPERATIONS

A permute operation takes two lists—say, perm and x—and it produces a list result such that result[perm[i]] gets the value of x[i]. We assume that the perm list is a permutation (i.e., a rearrangement of the indices 0, 1, 2,..., n - 1, so what we are really doing is permuting the values in the list x according to the indices in perm: perm[i] gives the index in result that x[i] goes to. For example, here is a permute operation that uses the result of melding in the previous example as the perm list:

| index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| perm | 8 | 10 | 0 | 1 | 2 | 11 | 9 | 3 | 12 | 13 | 4 | 5 | 6 | 7 |
| x | 4 | 6 | 2 | 1 | 3 | 7 | 4 | 2 | 5 | 6 | 1 | 2 | 1 | 3 |
| result | 2 | 1 | 3 | 2 | 1 | 2 | 1 | 3 | 4 | 4 | 6 | 7 | 5 | 6 |

For example, because perm[0] is 8, the value 4 in x[0] appears in result[8]. Similarly, because perm[1] is 10, the value of x[1], which is 6, appears in result[10]. And because perm[4] is 2, the 3 in x[4] appears in result[2].

Listing 9.10 shows the Python code for the permute function. The permute operation runs in O(m + beta) time in parallel.

```python
# Permute the list x according to the indices in the list perm. Copy
# x[i] into the result[j]th position of the result. Assumes that
# there are p processors. n > p, m = n / p, and processor i works on
# x[i*m] through x[i*m + m-1]. Takes O(m + beta) time in parallel.
def permute(x, perm):
    n = m * p
    result = [None] * n
    do_in_parallel(permute_body, result, perm, x, m)
    barrier()
    return result

# Perform one step of permuting. Copies the value of x in the jth
# position of processor i into the index given by the jth position
# of processor i of perm.
def permute_body(i, j, result, perm, x, m):
    result[perm[i*m + j]] = x[i*m + j]
```

### LISTING 9.10 The functions for permute and permute_body.

## 9.5.3 PARTITIONING

Now we can see how to partition in parallel. One difference from how to partition in the quicksort code that you have probably seen before is that we use the first item, not the last, as the pivot. Another difference is that we will make three partitions, in order from left to right: items less than the pivot, items equal to the pivot, and items greater than the pivot. Sequential quicksort would recurse on only the left and right partitions, not the middle partition, but when we work in parallel, it is easiest to recurse on all three partitions. We will show how to partition by example, using the list x from the previous example.

We will refer to performing operations “in parallel.” That will mean “in as parallel a fashion as possible,” typically taking parallel time O(m + beta log p) to reduce or scan, and parallel time O(m + beta) to copy-scan, permute, or meld a constant number of lists.

Here is how to partition in parallel (refer to Figure 9.4 for a running example):

- 1. Copy-scan x[0] into a new list pivot, so that pivot[i] equals x[0] for all i. That way, we can compare all positions of x with the pivot in parallel.

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
| x | 4 | 6 | 2 | 1 | 3 | 7 | 4 | 2 | 5 | 6 | 1 | 2 | 1 | 3 |
| pivot | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 4 |
| less | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 1 | 1 |
| eq | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| greater | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 |
| less_scan | 0 | 0 | 0 | 1 | 2 | 3 | 3 | 3 | 4 | 4 | 4 | 5 | 6 | 7 |
| eq_scan | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 2 | 2 | 2 | 2 | 2 | 2 | 2 |
| greater_scan | 0 | 0 | 1 | 1 | 1 | 1 | 2 | 2 | 2 | 3 | 4 | 4 | 4 | 4 |
| less_red | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 |
| eq_red | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 |
| eq_perm | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 10 | 10 | 10 | 10 | 10 | 10 | 10 |
| greater_perm | 10 | 10 | 11 | 11 | 11 | 11 | 12 | 12 | 12 | 13 | 14 | 14 | 14 | 14 |
| perm | 8 | 10 | 0 | 1 | 2 | 11 | 9 | 3 | 12 | 13 | 4 | 5 | 6 | 7 |
| partitioned x | 2 | 1 | 3 | 2 | 1 | 2 | 1 | 3 | 4 | 4 | 6 | 7 | 5 | 6 |

### FIGURE 9.4 The steps in parallel partitioning.

- 2. In parallel, compute three Boolean lists: `less[i]` indicates whether `x[i] < pivot[i]`; `eq[i]` indicates whether `x[i] == pivot[i]`; and `greater[i]` indicates whether `x[i] > pivot[i]`.

- 3. Perform a plus-scan on each of less, eq, and greater, and perform a plus-reduction on less and eq. Call the scan results less_scan, eq_scan, and greater_scan. Store the reduction results in less_red[0] and eq_red[0] (because we are going to copy-scan them). At this point, if x[i] is less than x[0] (the pivot), then less_scan[i] has the index of where we want to permute x[i]. If x[i] equals the pivot, then eq_scan[i] has the index of where we want to permute x[i], but within the set of items equal to the pivot. And if x[i] is greater than the pivot, then greater_scan[i] has the index of where we want to permute x[i], but within the set of items greater than the pivot.

- 4. Copy-scan less_red and eq_red. Add the result of copy-scanning less_red into eq_scan, item by item, giving eq_perm. Add the sum of the results of copy-scanning less_red and eq_red into greater_scan, item by item, giving greater_perm. Now if x[i] equals the pivot, then eq_perm[i] has the index of where we want to permute x[i] within the entire list, and if x[i] is greater than the pivot, then greater_perm[i] has the index of where we want to permute x[i] within the entire list.

- 5. Meld the lists less_scan, eq_perm, and greater_perm, using the Boolean lists less, eq, and greater. Call the resulting list perm, and this gives the index where each value of x[i] should go.

- 6. Permute the list $x$ according to the indices in $perm$. The resulting list has the list $x$ partitioned around the pivot $x[0]$. In the example, indices 0 through 7 of the partitioned list hold values of $x$ that are less than the pivot 4; indices 8 and 9 hold values of $x$ that equal the pivot 4; and indices 10 through 13 hold values of $x$ that are greater than the pivot 4. Thus, we have successfully partitioned the list $x$.

## 9.5.4 ANALYSIS

Let us add up the costs of the steps:

| Step | | Parallel time |
|---|---|---|
| 1. | Copy-scan the pivot | $O(m + \beta)$ |
| 2. | Compute $less$, $eq$, and $greater$ | $O(m + \beta)$ |
| 3. | Plus-scan on $less$, $eq$, and $greater$ | $O(m + \beta \log p)$ |
| | Plus-reduce $less$ and $eq$ | $O(m + \beta \log p)$ |
| 4. | Copy-scan $less\_red$ and $eq\_red$ | $O(m + \beta)$ |
| | Compute $eq\_perm$ and $greater\_perm$ | $O(m + \beta)$ |
| 5. | Meld | $O(m + \beta)$ |
| 6. | Permute | $O(m + \beta)$ |

The total cost of partitioning is dominated by the most "expensive" steps, which are steps 3 and 4. Thus, we can partition in parallel in only $O(m + \beta \log p)$ time.

## 9.6 PARALLEL QUICKSORT

Although partitioning is the key step in quicksort, partitioning just once is not enough. In quicksort, we have to partition at each step of the recursion, except for the base cases. One way to think of quicksort running in parallel on a list is to repeatedly partition the partitions until each partition contains only items with the same value.

For example, suppose that the initial list contains values. Here, the vertical bars

```
| 4 6 2 1 3 7 4 2 5 6 1 2 1 3 |
```

demarcate the start and end of the list, which is initially one big partition. If we partition around the pivot value 4, we get the following partitions. Next, partition

```
| 2 1 3 3 2 1 2 1 3 | 4 4 | 6 7 5 6 |
```

around the pivot value 2 in the first partition, around the pivot value 4 in the second partition, and around the pivot value 6 in the third partition. We get these partitions. At this point, every partition consists of only one value, and we have finished: the entire list has been sorted.
