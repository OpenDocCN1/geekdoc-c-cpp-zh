```
}
x
}
```

```
# serial prime finder; can be used to generate
# divisor list
serprime <- function(n) {
  nums <- 1:n
  # all in nums assumed prime until shown otherwise
  prime <- rep(1,n)
  maxdiv <- ceiling (sqrt (n))
  for (d in 2:maxdiv) {
    # don't bother dividing by nonprimes
    if (prime[d]) {
      # try divisor d on numbers not yet
      # found nonprime
      prime[prime != 0 & nums > d & nums %% d == 0] <-
        0
    }
  }
  nums[prime != 0 & nums >= 2 ]
}
```

# 8.5.3 Timing Example

Let's try the case n = 1000000. The serial code took time 424.592 seconds.

Let's try it in parallel on a network of PCs, for first two, then three and then four workers. with various values of msgsize. The results are shown in Table 8.1.

The parallel version was indeed faster than the serial one. This was partly due to parallelism and partly to the fact that the parallel version is more efficient, since the serial algorithm does more total crossouts. A fairer comparison might be a recursive version of serprime(), which would reduce the number of crossouts. But there are other important facets of the timing numbers.

First, as expected, using more workers produced more speed, at least in the range tried here. Note, though, that the speedup was not linear. The best time for three workers was only 30% better than that for two workers, compared to a "perfect" speedup of 50%. Using four workers instead of two yields only a 53% gain. Second, we see that msgsize is an important factor, explained in the next section.