
in memory between Hadoop runs. This is a serious problem, for instance, with iterative or even multi-pass algorithms.

The Spark package now being developed aims to remedy many of Hadoop's shortcomings. Early reports indicate some drastic speed improvements, while retaining the ability to read HDFS files, and continuing to have fault tolerance features.

## 9.3 R Interfaces to MapReduce Systems

Given the widespread usage of Hadoop, a number of R interfaces have been developed. The most popular is probably rmr, developed by Revolution Analytics, and RHIPE, written by Saptarshi Guha as part of his PhD dissertation. An R interface package, sparkr, is available.

## 9.4 An Alternative: “Snowdoop”

So, what does Hadoop really give us? The two main features are (a) distributed data access and (b) an efficient distributed file sort. Hadoop works well for many applications, but a realization developed that Hadoop can be very slow, and very limited in available data operations.

Both of those shortcomings are addressed to a large extent by the new kid on the block, Spark. Spark is apparently much faster than Hadoop, sometimes dramatically so, due to strong caching ability and a wider variety of available operations. Recently distributedR has also been released, again with the goal of using R on voluminous data sets, and there is also the more established pbdR.

But even Spark suffers a very practical problem, shared by the others mentioned above. All of these systems are complicated. There is a considerable amount of configuration to do, worsened by dependence on infrastructure software such as Java or MPI, and in some cases by interface software such as rJava. Some of this requires systems knowledge that many R users may lack. And once they do get these systems set up, they may be required to design algorithms with world views quite different from R, even though they are coding in R.

So, do we really need all that complicated machinery? Hadoop and Spark provide efficient distributed sort operations, but if one's application does not depend on sorting, we have a cost-benefit issue here.

Here is an alternative, which I call “Snowdoop”: One simply does one’s own chunking of files into distributed mini-files, and then uses Snow or some other general R tool on those files.

## 9.4.1 Example: Snowdoop Word Count

Let’s use as our example word count, the “Hello World” of MapReduce. As noted earlier, word count determines which words are in a text file, and calculates frequency counts for each distinct word:

```
# each node executes this function
wordcount <- function(basename, ndigs) {
  fname <- filechunkname(basename, ndigs)
  words <- scan(fname, what="")
  tally(words, words, length, simplify=FALSE)
}
```

### manager

```
fullwordcount <- function(cls, basename, ndigs) {
  setclsinfo(cls) # give workers ID numbers, etc.
  counts <-
    clusterCall(cls, wordcount, basename, ndigs)
  addlistssum <- function(lst1, lst2)
    addlists(lst1, lst2, sum)
  Reduce(addlistssum, counts)
}
```

The above code makes use of the following routines, which are general and are used in many “Snowdoop” applications. These and other Snowdoop utilities are included in my partools package (Section 3.5). Here are the call forms:

```
# give each cluster node an ID, in a global
# partoolsenv$myid; number of workers in
# partoolsenv$ncls; at each worker,
# load partools and set the R search path to
# that of the manager
setclsinfo(cls)
```

```
# "add" R lists lst1, lst2, applying the operation
# 'add' to elements in common, copying non-null others
addlists(lst1, lst2, add)
```

```
# form the file name basename.i, where i is the ID
# of this node unless nodenum is specified
filechunkname (basename, ndigs , nodenum=NULL)
```

All pure R! No Java, no configuration. Indeed, it's worthwhile comparing to the word count example in the sparkr distribution. There we see calls to sparkr functions such as flatMap(), reduceByKey() and collect(). But the reduceByKey() function is pretty much the same as R's tried and true tapply(). The collect() function is more or less our Snowdoop library function addlists(). So, again, there is no need to resort to Spark, Hadoop, Java and so on; we just use ordinary R.

We are achieving the parallel-read advantage of Hadoop and Spark, 2 while avoiding the Hadoop/Spark configuration headaches and while staying with the familiar R programming paradigm. In many cases, this should be a highly beneficial tradeoff for us.

Of course, this approach lacks the fault tolerance feature of Hadoop and Spark, which can be quite advantageous. And as of this writing, it is not yet clear how well this scales, e.g. how well the parallel package works with very large numbers of nodes. But Snowdoop is an attractive approach for many applications.

## 9.4.2 Example: Snowdoop k-Means Clustering

Let's look again at the k-means clustering example of Section 4.9.

```
# k-means clustering , using Snowdoop

# arguments:
#
# xname: name of chunked data (typical read in
# # earlier from chunked file
# nitrs: number of iterations to perform
# nclus: number of clusters to form
# ctrs: the matrix of initial centroids

# assumes:
#
# setclsinfo already called
# a cluster will never become empty
```

2 Note that neither Hadoop, Spark nor Snowdoop will achieve full parallel reading if the file chunks are all on the same disk.

```r
kmeans <- function(cls,xname,nitrs,ctrs) {
addlistssum <-
function(lst1,lst2) addlists(lst1,lst2,sum)
for (i in 1:nitrs) {
# for each data point, find the nearest centroid,
# and tabulate: at each worker and for each
# centroid, we compute a vector whose first
# component is the count of the number of
# data points whose nearest centroid is that
# centroid, and whose remaining portion
# is the sum of all such data points
tmp <- clusterCall(cls,findnrst,xname,ctrs)
# sum over all workers
tmp <- Reduce(addlistssum,tmp)
# compute new centroids
for (i in 1:nrow(ctrs)) {
tmp1 <- tmp[[as.character(i)]]
ctrs[i,] <- (1/tmp1[1]) * tmp1[-1]
}
}
ctrs
}
```

```r
findnrst <- function(xname,ctrs) {
require(pdist)
x <- get(xname)
dsts <- matrix(pdist(x,ctrs)@dist,ncol=nrow(x))
# dsts[,i] now has the distances from row i of x
# to the centroids
nrst <- apply(dsts,2,which.min)
# nrst[i] tells us the index of the centroid
# closest to row i of x
mysum <- function(idxs,mxy)
c(length(idxs),colSums(x[idxs,,drop=F]))
tmp <- tapply(1:nrow(x),nrst,mysum,x)
}
```

```r
test <- function(cls) {
m <- matrix(c(4,1,4,6,3,2,6,6),ncol=2)
formrowchunks(cls,m,"m")
initc <- rbind(c(2,2),c(3,5))
kmeans(cls,"m",1,initc)
}
```

## 9.4. AN ALTERNATIVE: “SNOWDOOP”

So again, we are using chunked files as in Hadoop, but writing ordinary R code, e.g. **apply()** and **Reduce()**. But most important, the data at each worker persists across iterations. In Hadoop, it would be reread from disk at each iteration, and in Spark, we'd need to request caching, but here it comes for free, no special effort needed.

## Chapter 10

## Parallel Sorting and Merging

One of the most common types of computation is sorting, the main subject of this chapter. A related topic is *merging*, meaning to combine two sorted vectors into one large sorted vector.

Sorting is not an embarrassingly parallel operation (Section 2.11). Accordingly, many different types of parallel sorts have been invented. We'll cover some introductory material here.

### 10.1 The Elusive Goal of Optimality

There is a vast literature on sorting methods, including for parallel computing. But the “best” one depends somewhat on the nature of the data, thus on the nature of the application, and even more on the nature of the computing platform. What works well on a multicore machine, for instance, may do poorly on a GPU.

Entire books have been written on this topic. Here, though, we briefly discuss some general approaches, and then note some excellent libraries to draw upon. In particular, the Thrust and **Rth** libraries (Chapter 7) will play a prominent role.
