and mpi.recv.Robj(), rather than mpi.send() and mpi.recv(). The latter two would be more efficient, as the former two perform serialize/un-serialize operations (Section 2.10), thus slowing things down, and are also slower in terms of memory allocation (Section 8.6). Nevertheless, Rmpi is such a rich, complex package that it is best to introduce it in a simple manner, hence our use of the somewhat slower functions.

# 8.5.6 Analysis of the Code

So, let's look at the code. First, a bit of housekeeping. Just as with snow, we need to send the workers the functions they'll use:

```
mpi.bcast.Robj2slave(dowork)
mpi.bcast.Robj2slave(dosieve)
```

"Robj" of course stands for "R object," so we can send anything, in this case sending functions. This is an illustration of a nice feature of Rmpi over MPI.

Next, we get the ball rolling, by having the manager send data to the first worker.

```
odds <- seq(from=3,to=n,by=2)
nodd <- length(odds)
startmsg <- seq(from=1,to=nodd,by=msgsize)
for (s in startmsg) {
rng <- s:min(s+msgsize-1,nodd)
mpi.send.Robj(odds[rng],tag=0,dest=1)
}
mpi.send.Robj(NA,tag=0,dest=1)
```

Remember, our prime finding algorithm consists of first eliminating multiples of 2, then of 3 and so on. Here the manager takes that first step, eliminating the even numbers.

Note the fact that the for loop implements our plan for the manager to send out the odd numbers in chunks, rather than all at once. This is crucial to parallelisation. If we don't use the advanced (and difficult) technique of nonblocking I/O (Section 8.7.1), then sending out the entire vector odds, and acting similarly at the workers, would give us no parallelism at all; we would have only one worker doing "crossing out" at a time. By sending data in chunks, we can keep everyone busy at once, as soon as the pipeline fills.