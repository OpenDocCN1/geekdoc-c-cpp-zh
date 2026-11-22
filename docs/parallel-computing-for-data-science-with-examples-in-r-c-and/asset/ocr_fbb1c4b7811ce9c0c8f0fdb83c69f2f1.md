```
```r
maxburst <- function(x,k,mas,rslts) {
  require(Rdsm)
  require(zoo)
  # determine this thread's chunk of x
  n <- length(x)
  myidxs <- getidxs(n-k+1)
  myfirst <- myidxs[1]
  mylast <- myidxs[length(myidxs)]
  mas[1,myfirst:mylast] <-
    rollmean(x[myfirst:(mylast+k-1)],k)
  # make sure all threads have written to mas
  barr()
  # one thread must do wrapup, say thread 1
  if (myinfo$id == 1) {
    rslts[1,] <- which.max(mas[,])
    rslts[1,2] <- mas[1,rslts[1,1]]
  }
}
```
```

```
```r
test <- function(cls) {
  require(Rdsm)
  mgrinit(cls)
  mgrmakevar(cls,"mas",1,9)
  mgrmakevar(cls,"rslts",1,2)
  x <- c(5,7,6,20,4,14,11,12,15,17)
  clusterExport(cls,"maxburst")
  clusterExport(cls,"x")
  clusterEvalQ(cls,maxburst(x,2,mas,rslts))
  print(rslts[,]) # not print(rslts)!
}
```
```

The division of labor here involves assigning different chunks of the data to different Rdsm threads. To determine the chunks, we could call snow's splitIndices() as before, but actually Rdsm provides a simpler wrapper for that, getidxs(), which we've called here, to determine where this thread's chunk begins and ends:

```
```r
n <- length(x)
myidxs <- getidxs(n-k+1)
myfirst <- myidxs[1]
mylast <- myidxs[length(myidxs)]
```
```