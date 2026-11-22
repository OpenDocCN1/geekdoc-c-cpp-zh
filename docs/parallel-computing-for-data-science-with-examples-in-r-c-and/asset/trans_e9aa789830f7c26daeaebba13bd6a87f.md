

我们接着对该线程的块调用 **rollmean()**，并将结果写入该线程的 **mas** 部分：

```
mas[1, myfirst:mylast] <-
rollmean(x[myfirst:(mylast+k-1)], k)
```

当所有线程都执行完上述行后，我们就可以合并结果了。但我们如何知道它们何时完成？这时就用到屏障了。我们调用 **barr()** 来确保所有人都完成，然后指定一个线程来合并各线程找到的结果：

```
barr() # make sure all threads have written to mas
if (myinfo$id == 1) {
  rslts [1,] <- which.max(mas[ ,])
  rslts [1,2] <- mas[1, rslts [1,1]]
}
```

## 4.8 示例：转换邻接矩阵

这里是屏障的另一个示例，这个示例更复杂，既因为计算稍微复杂一些，也因为这次我们需要 _两个_ 变量。

假设我们有一个带有邻接矩阵的图

![](img/190ef0eade46da319b6cb80785075a77_123_0.png)

例如，第1行第2列和第4行第1列的1，分别表示从顶点1到顶点2以及从顶点4到顶点1存在一条边。我们希望将其转换为一个两列的矩阵来显示这些链接，在此例中为

```
( 1 2 )
( 2 1 )
( 2 4 )
( 3 2 )
( 3 4 )
( 4 1 )
( 4 2 )
( 4 3 )
(4 2)
```

例如，最后一行中的(4,3)表示从顶点4到顶点3存在一条边，对应邻接矩阵中第4行第3列的1。

### 4.8.1 代码

这是用于此目的的Rdsm代码：

```
# inputs a graph adjacency matrix, and outputs a
# two-column matrix listing the edges emanating from
# each vertex, each row of the form (fvert,tvert),
# i.e. "from vertex" and "to vertex"
#
# arguments:
# adj: adjacency matrix
# links: edges matrix; shared, nrow(adj)^2 rows
# and 2 columns
# counts: numbers of edges found by each thread;
# shared; 1 row, length(cls) columns
#
# (i.e. 1 element per thread)
#
# in this version, the matrix links must be created
# prior to calling findlinks(); since the number of
# rows is unknown a priori, one must allow for the
# worst case, nrow(adj)^2 rows; after the run, the
# number of actual rows will be in
# counts[1,length(cls)], so that the excess
# remaining rows can be removed
findlinks <- function(adj,links,counts) {
require(parallel)
nr <- nrow(adj)
```

```
# get this thread's assigned portion of the
# rows of adj
myidxs <- getidxs(nr)
```

```
# determine where the 1s are in this thread's
# portion of adj; for each row number i in myidxs,
# an element of myout will record the column
# locations of the 1s in that row, i.e. record the
# edges out of vertex i
myout <- apply(adj[myidxs,], 1,
function(onerow) which(onerow==1))
```

```
# this thread will now form its portion of links,
# storing in tmp
tmp <- matrix(nrow=0,ncol=2)
mylstrow <- myidxs[1]
for (idx in myidxs)
tmp <- rbind(tmp,convert1row(idx,
myout[[idx-mylstrow+1]]))
```

```
# we need to know where in links to put tmp; e.g.
# if threads 1 and 2 find 12 and 5 edges, then
# thread 3's portion of links will begin at row
# 12+5+1 = 18 of links
```

```
# so, let's find cumulative edge sums, and
# place them in counts
nmyedges <-
Reduce(sum,lapply(myout,length)) # my count
me <- myinfo$id
counts[1,me] <- nmyedges
barr() # wait for all threads to write to counts
```

```
# determine where in links the portion of thread
# 1 ends; thread 2's portion of links begins
# immediately after thread 1's, etc., so we need
# cumulative sums, which we'll place in counts;
# we'll have thread 1 perform this task, though
# any thread could do it
if (me == 1) counts[1,] <- cumsum(counts[1,])
barr() # others wait for thread 1 to finish
```

```
# this thread now places tmp in its proper
# position within links
mystart <- if (me == 1) 1 else counts[1,me-1] + 1
myend <- mystart + nmyedges - 1
links[mystart:myend,] <- tmp
0 # don't do expensive return of result
}
```

```
# if, say, row 5 in adj has 1s in columns 2, 3 and 8,
# this function returns the matrix
# 5 2
# 5 3
# 5 8
```

```
convert1row <- function(rownum, colswith1s) {
if (is.null(colswith1s)) return(NULL)
cbind(rownum,colswith1s) # use recycling
}
```

```
test <- function(cls) {
require(Rdsm)
mgrinit (cls)
mgrmakevar(cls ,"x",6,6)
mgrmakevar(cls ,"links",36,2)
mgrmakevar(cls ,"counts",1,length(cls))
x[,] <- matrix(sample(0:1,36,replace=T),ncol=6)
clusterExport(cls ,"findlinks")
clusterExport(cls ,"convert1row")
clusterEvalQ(cls ,findlinks(x,links,counts))
print(links[1:counts[1,length(cls)],])
}
```

这里的分工涉及将邻接矩阵的不同行块分配给不同的Rdsm线程。我们先像之前一样对行进行分区，然后确定该线程行块中1的位置：

```
myidxs <- getidxs(nr)
myout <- apply(adj[myidxs,] ,1 ,function(rw) which(rw==1))
```

R列表 myout 将按行列出该线程行块中所有1的列号。请记住，我们的最终输出矩阵 links 将对每个这样的1占据一行，因此 myout 中的信息非常有用。

对于给定行，它使用该信息的方式如下：

```
convert1row <- function(rownum, colswith1s) {
  if (is.null(colswith1s)) return(NULL)
  cbind(rownum, colswith1s) # use recycling
}
```

该函数返回一个最终将进入 links 的块，具体是 adj 中对应行 rownum 的块。为我们给定线程形成所有此类块的代码是

```
tmp <- matrix(nrow=0,ncol=2)
mylstrow <- myidxs[1]
for (idx in myidxs) tmp <-
  rbind(tmp, convert1row(idx, myout[[idx-mylstrow+1]]))
```

请注意，这里的代码需要认识到，adj 中行号 idx 的信息存储在 myout 的第 idx - mylstrow + 1 个元素中。

既然该线程已计算出其 links 部分，就必须将其放置在那里。但为了做到这一点，该线程必须知道在 links 中从哪里开始写入。为此，该线程需要知道它之前的线程找到了多少个1。例如，如果线程1找到八个1，线程2找到三个，那么线程3必须从 links 的第 8 + 3 + 1 = 12 行开始写入。因此，我们需要为每个线程找到1的总计数（跨越该线程的所有行），

```
nmyedges <- Reduce(sum, lapply(myout, length))
```

然后需要计算累积和并共享它们。为此，我们将（例如）让线程1找到这些和，并将它们放在我们的共享变量 counts 中：

```
me <- myinfo$id
counts[1,me] <- nmyedges
barr()
if (me == 1) {
  counts[1,] <- cumsum(counts[1,])
}
barr()
```

请注意线程1前后的屏障调用。第一个调用是必要的，因为在所有单独计数都准备好之前，线程1无法开始计算累积和。然后我们需要第二个屏障，因为所有线程都将使用这些累积和，我们需要确保这些和首先准备好。这些是屏障使用的典型示例。

既然我们的线程知道在 links 中的哪里写入其结果，就可以继续了：

```
mystart <- if (me == 1) 1 else counts[1,me-1] + 1
myend <- mystart + nmyedges - 1
links[mystart:myend, ] <- tmp
```

### 4.8.2 内存过度分配

上面的一个问题是，必须为 links 矩阵分配足以应对最坏情况的空间，从而浪费空间和执行时间。问题在于，我们事先不知道我们的“输出”（在此例中为数组 links）的大小。在上面的小示例中，邻接矩阵的大小为4x4，而边矩阵为7x2。我们知道边矩阵的列数将是2，但行数 _事先_ 未知。

请注意，用户可以在调用返回后通过检查 counts[1,length(cls)] 来确定 links 中“真实”行的数量，如测试代码所示。可以将“真实”行复制到另一个矩阵中，然后释放大矩阵。

另一种方法是推迟分配，直到我们知道 links 矩阵需要多大，这将在计算 counts 中的累积和后得知。然后我们可以让线程1直接调用 bigmemory 而不是使用 mgrmakevar() 来创建共享矩阵 links。为了分发该矩阵的共享内存键，线程1会将 bigmemory 描述符保存到文件中，然后让其他线程通过从文件加载来访问 links。

实际上，这个问题在并行处理应用中很常见。我们将在第5.4.2节中再次讨论它。

### 4.8.3 时序实验

为了对比，这是代码的串行版本：

```
> getlinksnonpar
function(a, links) {
nr <- nrow(a)
```

