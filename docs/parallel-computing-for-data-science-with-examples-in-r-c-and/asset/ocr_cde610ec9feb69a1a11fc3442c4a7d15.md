= FALSE on an eight-node snow cluster.

| chunksize | snowapri() | snowapri1() |
|---|---|---|
| 1 | 39.81 | 63.67 |
| 10 | 7.54 | 6.16 |
| 15 | 6.83 | 4.60 |
| 20 | 6.74 | 3.39 |
| 25 | 7.08 | 3.13 |

Aside from an odd increase in the nonchunked case, there was a marked improvement. But that's more: Since the times still seemed to be decreasing at chunksize = 25, I tried some larger sizes:

| chunksize | snowapri1() |
|---|---|
| 50 | 1.632 |
| 75 | 1.026 |
| 150 | 0.726 |
| 200 | 0.633 |
| 350 | 0.683 |
| 500 | 0.831 |

So not only did it help to precompute \(X'X\) and \(X'Y\) in terms of improving corresponding earlier times, it also enables much better exploitation of chunking.

The reader might wonder whether it would pay to parallelize those computations, i.e., of \(X'X\) and \(X'Y\). The answer is no for the problem sizes seen above; the time for serial computation of those two matrices is already quite small, so overhead would produce a net loss of speed. However, it may be worthwhile on much larger problems.

# ## 3.7 Introducing Another Tool: multicore

As explained in Section 1.4.2, the **parallel** package was formed from two contributed R packages, **snow** and **multicore**. Now that we've seen how the former works, let's take a look at the latter. (Note that just as we have been using **snow** as a shorthand for “the portion of the **parallel** package that was adapted from **snow**,” we'll do the same for **multicore**.)

As the name implies, **multicore** must be run on a multicore machine. Also, it's restricted to Unix-family operating systems, notably Linux and the