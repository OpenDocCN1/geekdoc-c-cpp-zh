```
# (could also use quantile() here)
k <- floor(nsamp / ncores)
if (me > 1) mylo <- samp[(me-1) * k + 1]
if (me < ncores) myhi <- samp[me * k]
if (me == 1) myx <- x[x <= myhi] else
if (me == ncores) myx <- x[x > mylo] else
myx <- x[x > mylo & x <= myhi]
# this thread now sorts its assigned group
sort(myx)
}
res <- mclapply(1:ncores ,dowork,mc.cores=ncores)
# string the results together
c(unlist(res))
}
```

```
test <- function(n, ncores) {
x <- runif(n)
mcbsort(x,ncores=ncores ,nsamp=1000)
}
```

This is a straightforward implementation of Bucket Sort; see the comments for details.

However, one should feel intuitively that this is not the best we can do. We'll do some timings shortly.

# 10.4 Example: Quicksort in OpenMP

```
// OpenMP example program:
// quicksort; not necessarily efficient
// exchange the elements pointed to by yi and yj
void swap(int *yi, int *yj)
{ int tmp = *yi;
*yi = *yj;
*yj = tmp;
}
// consider the section of x from x[low] to x[high],
// comparing each element to the pivot, x[low]; keep
// shuffling this section of x until, for some m,
// all the elements to the left of x[m] are <= the,
```