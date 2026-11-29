
```python
# Return a list of n values, whose ith value is the reduction of all
# values in the first i-1 items of x under an operator op, and whose
# 0th value is the identity ident. Assumes that there are p
# processors, n > p, m = n / p, and processor i works on x[i*m]
# through x[(i*m + m-1]. Takes O(m + beta log p) time in parallel).
def scan(x, op, ident):
    # Create a list to hold the result of the scan.
    n = m * p
    result = [ident] * (m * p)

    # In parallel, perform a scan on the values in each processor's
    # portion of x, so that result[i*m + j] has the reduction of the
    # values in x[i*m] through x[i*m + j-1] and result[i*m] has the
    # identity for op. With p processors, this loop takes O(m)
    # time.
    do_in_parallel(scan_body, result, x, op, ident)

    # Create a list, prior_reductions, where prior_reductions[i]
    # will hold the reduction of all the values in processor i's
    # portion of x.
    prior_reductions = [None] * p

    # Using a parallelizable for-loop, fill in prior_reductions.
    for i in range(p):
        prior_reductions[i] = op(result[i*m + m-1], x[i*m + m-1])
    barrier()

    # Perform a scan on prior_reductions, so that processor_scan[i]
    # will hold the reduction of all values in portions of x
    # belonging to processors 0 through i-1. This call takes
    # O(beta log p) time in parallel with p processors.
    processor_scan = simple_scan(prior_reductions, op, ident)

    # In parallel, combine processor_scan with the scan values
    # already computed.
    do_in_parallel(accumulate, result, processor_scan, op)
    barrier()

    return result

# Perform one step of a scan within processor i, combining the
# (j-1)st item in processor i into the result for the jth item in
# processor i.
def scan_body(i, j, result, x, op, ident):
    if j == 0:
        result[i*m + j] = ident
    else:
        result[i*m + j] = op(result[i*m + j-1], x[i*m + j-1])

# Given the result of the scan of all processors, "add" it into the
# jth result in processor i.
def accumulate(i, j, result, prior, op):
    result[i*m + j] = op(prior[i], result[i*m + j])
```

As in the reduce function, the total parallel running time of scan works is O(m + β log p), or O(n/p + β log p).

### 9.3.3 INCLUSIVE SCANS IN PARALLEL

As claimed above, once we have the result of an exclusive scan, we can perform an inclusive scan by simply combining the result of the exclusive scan for position i with the value in x[i]. The inclusive_scan function, in Listing 9.6, calls scan to perform an exclusive scan, and then, in parallel, it combines the result of the exclusive scan with the corresponding value in x.

Because the parallel time for a call of tack_on is O(m), the inclusive_scan function takes O(m + β log p) time, just like scan.

```python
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

## 9.4 COPY-SCANS

In a copy-scan, we copy the value in x[0] to every position in the result. We will see that copy-scan is a surprisingly useful operation. For example, when partitioning for quicksort, we can use a copy-scan operation to copy the value of the pivot to all positions so that we can compare each value with the pivot in parallel. A copy-scan makes sense only as an inclusive scan, since there is no identity operator (and no reason that we would ever want to copy the value in the 0th position to everywhere except the 0th position).

### 9.4.1 COPY-SCANNING IN PARALLEL WHEN n <= p

Unlike the other scan operations that we have seen, when n <= p, we can perform a copy scan in constant parallel time, plus the time for a barrier. Why? Recall that we agreed we would design our algorithms so that two processors will not try to write into the same memory location simultaneously, but there is no reason that multiple processors cannot read from the same memory location simultaneously—as long as they all want to read the same value. And that is exactly what we want in a copy-scan. The simple_copy_scan function in Listing 9.7 runs in O(β) parallel time.

```python
# Return a list of n values, where each value is the value in x[0].
# Uses a parallelizable for-loop. Assumes that n << p, where p is
# the number of processors. Takes O(beta) time in parallel.
def simple_copy_scan(x):
    n = len(x)
    result = [None] * n

    # This loop is parallelizable and runs in O(1) time if n << p,
    # because we can read x[0] in parallel.
    for i in range(n):
        result[i] = x[0]
    barrier()

    return result
```

LISTING 9.7 The function simple_copy_scan.

### 9.4.2 COPY-SCANNING IN PARALLEL WHEN n > p

When n > p, we first perform a simple copy scan to copy the first value in processor 0 into all other processors, and then the usual loop structure copies this value throughout the list in parallel. The copy_scan function appears in Listing 9.8.

The copy_scan function takes O(β) time in parallel for the call to simple_copy_scan and then O(m + β) time in parallel for the call of do_in_parallel, for a total parallel time of O(m + β).

```python
# Return a list of n values, where each value is the value in
# x[0]. Assumes that processor i works on a[i*m] through a[i*m +
# m-1]. Assumes that there are p processors, n > p, m = n / p, and
# processor i works on x[i*m] through x[i*m + m-1]. Takes O(m +
# beta) time in parallel.
def copy_scan(x):
    # Create a list to hold the result of the scan.
    n = m * p
    result = [None] * n

    # Scan x[0] into each processor.
    copy = [None] * p
    copy[0] = x[0]
    copy = simple_copy_scan(copy)

    # Copy the result of scanning x[0] into each processor
    # throughout the processor's portion of the result.
    do_in_parallel(copy_body, result, copy)
    barrier()

    return result

# Perform one step of copying the result of a copy-scan into item j
# of the result in processor i.
def copy_body(i, j, result, copy):
    result[i*m + j] = copy[i]
```

LISTING 9.8 The functions copy_scan and copy_body.

## 9.5 PARTITIONING IN PARALLEL

Recall how quicksort relies on partitioning a list. In fact, that is really all that quicksort is: each recursive call partitions a sublist of the full list. We can parallelize quicksort by parallelizing partitioning. Scan operations are key, along with two other parallel operations, meld and permute, which we will see.

We will be using Boolean values quite a bit, but instead of True and False, it will be more convenient to use 1 and 0 instead, where 1 means True and 0 means False.

### 9.5.1 MELD OPERATIONS

A meld operation takes values from k lists, where k >= 2, and combines them into a single list, according to k Boolean lists. This operation is best illustrated with an example. Here, we meld k = 3 lists—x, y, and z—holding values, according to k Boolean lists—a, b, and c:

| index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| x | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 1 | 1 | 1 | 1 |
| y | 0 | 0 | 0 | 1 | 2 | 3 | 3 | 3 | 4 | 4 | 4 | 5 | 6 | 7 |
| b | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| a | 8 | 9 | 9 | 9 | 9 | 9 | 9 | 10 | 10 | 10 | 10 | 10 | 10 | 10 |
| c | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 |
| z | 10 | 10 | 11 | 11 | 11 | 11 | 12 | 12 | 12 | 13 | 14 | 14 | 14 | 14 |
| result | 8 | 10 | 0 | 1 | 2 | 11 | 9 | 3 | 12 | 13 | 4 | 5 | 6 | 7 |

If x[i] has a 1, then the ith position of the result gets x[i]; if b[i] has a 1, then the ith position of the result gets y[i]; and if c[i] has a 1, then the ith position of the result gets z[i]. Values of x, y, and z that go into the result are in boldface in the example above, as are the Boolean values that cause them to go there. We assume that for each position, exactly one of the Boolean lists holds a 1 in that position, as in the above example.

We can perform a meld operation in O(km + β) time in parallel. The code for the meld function is in Listing 9.9. The input to the meld function is a little complicated. It is a named lists, composed of k 2-tuples. The first item of each of the k 2-tuples is a list of n data items. The second item of each 2-tuple is a list of n 0/1 values, indicating whether the data in the corresponding position makes it into the result. So the parameter lists is a list of 2-tuples of lists! We can access the hth 2-tuple by lists[h]. We can access the data list in the hth 2-tuple by lists[h][0], and we can access the corresponding 0/1 list by lists[h][1]. And to access the data in item j of processor i in the hth list, we use lists[h][0][i * m + j]. Likewise, to access the corresponding 0/1 value, we use lists[h][1][i * m + j]. For our example above, the call would be meld([(x, a), (y, b), (z, c)]); the order of the tuples does not matter, so the call meld([(y, b), (z, c), (x, a)]) would produce the same result.

Notice that the function meld_operation, which is called for each i = 0, 1, 2, ..., p - 1 and j = 0, 1, 2, ..., m - 1, has a for-loop that runs for h = 0, 1, 2, ..., k - 1. Therefore, to fill in all m items of result in a given processor takes O(km + β) parallel time. If k is a constant (3 in the example above), then the meld operation takes O(m + β) time in parallel.
