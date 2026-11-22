short, this approach wouldn’t give us a performance boost, but it would make the code a bit more elegant.

The heart of dowork() is a large repeat loop, in which the worker repeatedly receives data from its predecessor.

```
msg <- mpi.recv.Robj( tag=0, source=pred )
```

does the necessary “crossing out,”

```
sieveout <- dosieve( msg, mydivs )
```

and sends the result to its successor worker,

```
mpi.send.Robj( sieveout , tag=0, dest=succ )
```

In the case of the final worker, it accumulates its “crossing out” results in a vector out,

```
sieveout <- dosieve( msg, mydivs )
out <- c( out, sieveout )
```

which it sends to the manager, Process 0, at the end:

```
mpi.send.Robj( out , tag=0, dest=0 )
```

The “crossing out” function, dosieve() is straightforward, but note that we do try to make good use of vectorization:

```
x <- x[ x %% d != 0 | x === d ]
```

# 8.6 Memory Allocation Issues

Memory allocation is a major issue, both in this application and many others, thus worth spending some extra time on here. The problem is that when a message arrives at a process, Rmpi needs to have a place to put it.

Recall that although our prime-finding code above called mpi.recv.Robj(), receiving a general R object, the more basic receive operation is mpi.recv(). If we call the latter, we must set up a buffer for it, e.g. b in

```
b <- double(100000)
```

```
b <- mpi.recv(x=b, type=2, source=5)
```