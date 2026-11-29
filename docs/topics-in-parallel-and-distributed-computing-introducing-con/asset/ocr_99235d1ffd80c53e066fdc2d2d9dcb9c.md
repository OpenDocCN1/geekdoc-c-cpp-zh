As in the reduce function, the total parallel running time of scan works is O(m + β log p), or O(n/p + β log p).

# 9.3.3 INCLUSIVE SCANS IN PARALLEL

As claimed above, once we have the result of an exclusive scan, we can perform an inclusive scan by simply combining the result of the exclusive scan for position i with the value in x[i]. The inclusive_scan function, in Listing 9.6, calls scan to perform an exclusive scan, and then, in parallel, it combines the result of the exclusive scan with the corresponding value in x.

Because the parallel time for a call of tack_on is O(m), the inclusive_scan function takes O(m + β log p) time, just like scan.

```
# Inclusive scan version of scan. Returns a list of n values, whose
# ith value is the reduction of all values in the first i items of a
# under an operator op, and whose 0th value is the identity ident.
# Assumes that there are p processors, n > p, m = n / p, and
# processor i works on x[i*m through x[i*m + m-1]. Takes O(m + beta
# log p) time in parallel.
def inclusive_scan(x, op, ident):
    result = scan(x, op, ident)
    do_in_parallel(tack_on, result, x, op)
    barrier()
    return result

# Perform one step of turning an exclusive scan into an inclusive
# scan. Given the result of an exclusive scan in the jth item of
# result, processor i "adds" in the jth item of the original list x
# being scanned.
def tack_on(i, j, result, x, op):
    result[i*m + j] = op(result[i*m + j], x[i*m + j])
```

LISTING 9.6 The functions inclusive_scan and tack_on.

# 9.4 COPY-SCANS

In a copy-scan, we copy the value in x[0] to every position in the result. We will see that copy-scan is a surprisingly useful operation. For example, when partitioning for quicksort, we can use a copy-scan operation to copy the value of the pivot to all positions so that we can compare each value with the pivot in parallel. A copy-scan