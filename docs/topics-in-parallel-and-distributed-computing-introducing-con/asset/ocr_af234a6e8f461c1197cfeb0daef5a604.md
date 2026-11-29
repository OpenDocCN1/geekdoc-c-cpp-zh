```
# Return a list of n values, whose ith value is the reduction of all
# values in the first i-1 items of x under an operation op, and
# whose 0th value is the identity ident for op. Assumes that n <= p,
# where p is the number of processors. Takes O(beta log n) time in
# parallel.
def simple_scan(x, op, ident):
    # Create a list to hold the result of the scan.
    n = len(x)
    result = [None] * n
    if n == 1:
        result[0] = ident # base case: only one value
    else:
        # Create a new list, subproblem, of half the size, rounding
        # up if n is odd.
        half = (n+1) / 2
        subproblem = [None] * half
        # Using a parallelizable for-loop, combine pairs of values
        # in x into subproblem.
        for i in range(half-1):
            subproblem[i] = op(x[2*i], x[2*i+1])
        # Need special code to handle the last one or two values in
        # x, in case n is odd.
        if n % 2 == 0:
            subproblem[half-1] = op(x[2*half-2], x[2*half-1])
        else:
            subproblem[half-1] = x[2*half-2]
        barrier()
        # Having created a subproblem of half the size, recurse on
        # it
        recursive_result = simple_scan(subproblem, op, ident)
        # Now, for even values of i, recursive_result[i/2] holds the
        # reduction of all values from x[0] through x[i-1], so
        # that's what we want result[i] to hold. For odd values of i,
        # recursive_result[(i-1)/2] holds the reduction of all values
        # from x[0] through x[i-2], so this result[i] should get the
        # combination of recursive_result[i/2] and x[i-1]. This
        # for-loop is parallelizable.
        for i in range(n):
            if i % 2 == 0:
                result[i] = recursive_result[i/2]
            else:
                result[i] = op(recursive_result[i/2], x[i-1])
        barrier()
    return result
```

# **LISTING 9.4**
The function simple_scan.