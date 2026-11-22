```
for (i in 1:(nr-1)) {
    for (j in (i+1):nr) {
        for (k in 1:nc)
            tot <- tot + links[i,k] * links[j,k]
    }
    tot / nr
}
```

The original `for` loop with index `i` has now been replaced by `foreach` and `%dopar%`:

```
foreach(i = 1:(nr-1)) %dopar% {
```

The user needs to also specify the platform to run on, the `backend` in `foreach` parlance. This can be `snow`, `multicore` or various other parallel software systems. This is the flexibility alluded to above—one can use the same code on different platforms.

To see how this works, here is a function that performs a speed test of the above code:

```
simfe <- function(nr, nc, ncores) {
    require(doMC)
    registerDoMC(cores=ncores)
    links <- matrix(sample(0:1, (nr*nc), replace=TRUE),
                    nrow=nr)
    print(system.time(mutoutfe(links)))
}
```

Here we've chosen to use the `multicore` backend. The package `doMC` is designed for this purpose. We call `registerDoMC()` to set up a call to `multicore` with the desired number of cores, and then when `foreach` within `mutoutfe()` runs, it uses that `multicore` platform.

Let's see how well it works:

```
> simfe(500,500,2)
user system elapsed
17.392 0.036 17.663
> simfe(500,500,4)
user system elapsed
52.900 0.176 13.578
> simfe(500,500,8)
user system elapsed
62.488 0.352 7.408
```