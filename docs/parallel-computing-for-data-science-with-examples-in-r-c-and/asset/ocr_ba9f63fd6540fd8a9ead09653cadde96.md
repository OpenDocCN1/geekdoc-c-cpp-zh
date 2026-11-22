```
user system elapsed
40.459 6.144 46.885
> system.time(snowdist(c2,x,y,chunk=500))
user system elapsed
15.189 3.156 46.520
> system.time(snowdist(c4,x,y,chunk=500))
user system elapsed
15.749 3.620 34.537
```

The 2-node cluster failed to yield a speedup. The 4-node system was faster, but yielded a speedup of only about 1.36, rather than the theoretical value of 4.0.

Overhead seemed to have a major impact here, so a larger problem was investigated, with 50 variables instead of 20, and computing with up to 8 cores:

```
> genny(15000, 50)
> system.time(pdist(x,y))
user system elapsed
88.925 5.597 94.901
> system.time(snowdist(c2,x,y,chunk=500))
user system elapsed
16.973 3.832 77.563
> system.time(snowdist(c4,x,y,chunk=500))
user system elapsed
17.069 3.800 49.824
> system.time(snowdist(c8,x,y,chunk=500))
user system elapsed
15.537 3.360 32.098
```

Here even use of only two nodes produced an improvement, and cluster sizes of 4 and 8 showed further speedups.

# 3.10 The foreach Package

Yet another popular R tool for parallelizing loops is the foreach package, available from the CRAN repository of contributed code. Actually foreach is more explicitly aimed at the loops case, as seen from its name, evoking for loops.