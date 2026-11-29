we ran them sequentially. For example, if each iteration of a parallelizable for-loop takes constant time, then the for-loop takes constant time when run in parallel. If that for-loop is operating on a list of n items, then in order for all iterations to run in parallel, we must have n ≤ p. On the other hand, if n > p, then a parallelizable for-loop has to work on n/p items per processor, so that the best we could hope for from the parallelizable for-loop would be O(n/p) time (or, equivalently, O(m) time).

Let us make this idea more concrete. Suppose we have three lists, a, b, and c, each of length p, and we want to add the corresponding items of a and b into the corresponding item of c. Here is a simple for-loop that does the job:

```
for i in range(p):
    c[i] = a[i] + b[i]
```

This for-loop is parallelizable, since each iteration has no effect on other iterations. Thus, because each iteration takes constant time, if we have p processors, then this for-loop runs in constant time—that is, O(1) time—in parallel.

Now suppose that each of the lists a, b, and c has n items, where n > p, so that m > 1. Then here are nested for-loops that add the corresponding items of a and b into the corresponding item of c:

```
# This outer for-loop is parallelizable.
for i in range(p):
    # This inner for-loop is not parallelizable.
    for j in range(m):
        c[i*m + j] = a[i*m + j] + b[i*m + j]
```

The idea here is that processor 0 is responsible for the m indices 0 to m-1, processor 1 is responsible for the m indices m to 2m-1, processor 2 is responsible for the m indices 2m to 3m-1, and so on. More generally, processor i, for i = 0, 1, 2, ..., p-1, is responsible for the m indices im, im+1, im+2, ..., im+(m-1). We can parallelize the outer for-loop, so that each processor performs its m = n/p iterations of the inner for-loop in parallel with the other processors, but these m iterations of the inner for-loop run sequentially on the processor. Since each iteration of the inner for-loop takes constant time, this computation runs in O(m) time in parallel.

# 9.1.2 BARRIERS

Many parallel computations get to a point where no processor should proceed until all processors have arrived at the same point. By analogy, think of what happens when several people dine together at a restaurant: nobody starts the next course until everyone has finished the current course. When all processors need to arrive at the same point in a parallel computation, we call that a barrier. We will assume that we have a function barrier, which takes no parameters, and returns only once all processors have called it.