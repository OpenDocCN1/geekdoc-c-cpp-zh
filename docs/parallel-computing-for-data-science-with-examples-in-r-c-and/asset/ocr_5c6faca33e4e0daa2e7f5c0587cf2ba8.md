The package has the user set up a **for** loop, as in serial code, but then use the **foreach()** function instead of **for()**. One must also make one more small change, adding an operator, **%dopar%**, but that's all the user must do to parallelize his/her serial code.

Thus **foreach** has a very appealing simplicity. However, in some cases, this simplicity can mask major opportunities for achieving speedup, as will be seen in the example in the next section.

# 3.10.1 Example: Mutual Outlinks Problem

Here is foreach code for the mutual outlinks problem.

```
mutoutfe <- function(links) {
  require(foreach)
  nr <- nrow(links)
  nc <- ncol(links)
  tot = 0
  foreach (i = 1:(nr-1)) %dopar% {
    for (j in (i+1):nr) {
      for (k in 1:nc)
        tot <- tot + links[i,k] * links[j,k]
    }
  }
  tot / nr
}
```

```
simfe <- function(nr, nc, ncores) {
  require(doMC)  # loads 'parallel' too
  cls <- makeCluster(ncores)
  registerMC(cores=ncores)
  nrows <- matrix(sample(0:1,(nr*nc),replace=TRUE),
                  nrow=nr)
  print(system.time(mutoutfe(links)))
}
```

The function **mutoutfe()** above is an adaptation of the serial algorithm back in Chapter 1:

```
mutoutser <- function(links) {
  nr <- nrow(links)
  nc <- ncol(links)
  tot = 0
```