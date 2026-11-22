Our set of choices is further narrowed by the fact that **multicore** runs only on Unix-family (e.g., Linux and Mac) platforms, not Windows. Accordingly, at this early point in the book, we will focus on **snow**.

# ## 1.4.3 Meaning of “snow” in This Book

As noted, an old contributed package for R, **snow**, was later made part of the R base, in the latter’s **parallel** package (with slight modifications). We will make frequent use of this part of that package, so we need a short name for it. “The portion of **parallel** adapted from **snow**” would be anything but short. So, we’ll just call it **snow**.

# ## 1.4.4 Introduction to snow

Here is the overview of how **snow** operates: All four of the popular packages cited above, including **snow**, typically employ a _scatter/gather_ paradigm: We have multiple instances of R running at the same time, either on several machines in a cluster, or on a multicore machine. We’ll refer to one of the instances as the _manager_, with the rest being _workers_. The parallel computation then proceeds as follows:

+   * scatter: The manager breaks the desired computation into chunks, and sends (“scatters”) the chunks to the workers.
+   * chunk computation: The workers then do computation on each chunk, and send the results back to the manager.
+   * gather: The manager receives (“gathers”) those results, and combines them to solve the original problem.

In our mutual-outlink example here, each chunk would consist of some values of `i` in the outer `for` loop in Listing 1.4.1. In other words, each worker would determine the total count of mutual outlinks for this worker’s assigned values of `i`, and then return that count to the manager. The latter would collect these counts, sum them to form the grand total, and then obtain the average by dividing by the number of node pairs, n(n-1)/2.

# ## 1.4.5 Mutual Outlinks Problem, Solution 1

Here’s our first cut at the mutual outlinks problem: