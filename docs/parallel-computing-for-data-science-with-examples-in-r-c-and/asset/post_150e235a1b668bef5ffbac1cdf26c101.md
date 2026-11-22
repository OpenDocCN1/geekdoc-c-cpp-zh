
will complete, by executing the request from the manager, in this case a command to run the dowork() function.

The command broadcast by the manager here tells the workers to execute dowork(n,divisors,msgsize). They will thus now be doing useful work, in the sense that they are now running the application, though they still must wait to receive their data.

Eventually the last worker will send the final list of primes back to the manager, which will receive it, and return the result to the caller:

```
lastnode <- mpi.comm.size()-1
c (2,mpi.recv.Robj(tag=0,source=lastnode))
```

Note that since the manager had removed the multiples of 2 originally, the number 2 won't be in what is received here. Yet of course 2 is indeed a prime, so we need to add it to the list.

The function mpi.comm.size() returns the communicator size, the total number of processes, including the manager. Recalling that the latter is Process 0, we see that the last worker's process number will be the communicator size minus 1. In more advanced MPI applications, we can set up several communicators, i.e., several groups of processes, rather than just one, our case here. A broadcast then means transmitting a message to all processes in that communicator.

So, what about dowork(), the function executed by the workers? First, note that worker i must receive data from worker i-1 and send data to worker i+1. Thus the worker needs to know its process ID number, or rank in MPI parlance:

```
me <- mpi.comm.rank()
```

Now the worker must decide which of the divisors it will be responsible for. This will be a standard chunking operation:

```
ld <- length(divisors)
tmp <- floor(ld / lastnode)
mystart <- (me-1) * tmp + 1
myend <- mystart + tmp - 1
if (me == lastnode) myend <- ld
mydivs <- divisors[mystart:myend]
```

An alternative would have been to use mpi.scatter(), distributing the vector divisors via a scatter operation. Since the divisors vector will be short, this approach wouldn’t give us a performance boost, but it would make the code a bit more elegant.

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
x <- x[ x %% d != 0 | x == d ]
```

## 8.6 Memory Allocation Issues

Memory allocation is a major issue, both in this application and many others, thus worth spending some extra time on here. The problem is that when a message arrives at a process, Rmpi needs to have a place to put it.

Recall that although our prime-finding code above called mpi.recv.Robj(), receiving a general R object, the more basic receive operation is mpi.recv(). If we call the latter, we must set up a buffer for it, e.g. b in

```
b <- double(100000)
```

```
b <- mpi.recv(x=b, type=2, source=5)
```

If the receive call is within a loop, the overhead of repeatedly setting up buffer space may be substantial. This of course would be remedied by moving the statement

```
b <- double(100000)
```

to a position preceding the loop.4

With mpi.recv.Robj(), this memory allocation overhead occurs “invisibly.” If the function is called from within a loop, there is potentially a reallocation at every iteration. So, while this type of receive call is more convenient, you should not be fooled into thinking there are no memory issues. Thus we may attain better efficiency from mpi.recv() than from mpi.recv.Robj(). As mentioned, the latter also suffers some slowdown from serialization.

On the other hand, if we use mpi.recv() and set the memory allocation before the loop, we must allocate enough memory for the largest message that might be received. This may be wasteful of memory, and if memory space is an issue, this is a problem that must be considered.

## 8.7 Message-Passing Performance Subtleties

In message-passing systems, even innocuous-looking operations can have lots of important subtleties. This section will present an overview.

### 8.7.1 Blocking vs. Nonblocking I/O

The call

```
mpi.send (x,type=2,tag=0,dest=8)
```

sends the data in x. But when does the call return? The answer depends on the underlying MPI implementation. In some implementations, probably most, the call returns as soon as the space x is reusable, as follows. Rmpi will call MPI, which in turn will call network-send functions in the operating system. That last step will involve copying the contents of x from one’s R

> *Even this may not be enough. R has a copy on write policy, meaning that if a vector element is changed, the memory for the vector may be reallocated. The word “may” is key here, and recent versions of R attempt to reduce the number of reallocations, but there is never any guarantee on this.

program to space in the OS, after which x is reusable. The point is that the call could return long before the data reaches the receiver.

Other implementations of MPI, though, wait until the destination process, number 8 in the example above, has received the transmitted data. The call to mpi.send() at the source process won't return until this happens.

Due to network delays, there could be a large performance difference between the two MPI implementations. There are also possible implications for deadlock (Section 8.7.2).

In fact, even with the first kind of implementation, there may be some delay. For such reasons, MPI offers nonblocking send and receive functions, for which Rmpi provides the interfaces such as mpi.isend() and mpi.irecv(). This way you can have your code get a send or receive started, do some other useful work, and then later check back to see if the action has been completed, using a function such as mpi.test().

### 8.7.2 The Dreaded Deadlock Problem

Consider code in which Processes 3 and 8 trade data:

```
me <- mpi.comm.rank()
if (me == 3) {
  mpi.send(x, type=2, tag=0, dest=8)
  mpi.recv(y, type=2, tag=0, source=8)
} else if (me == 8) {
  mpi.send(x, type=2, tag=0, dest=3)
  mpi.recv(y, type=2, tag=0, source=3)
}
```

If the MPI implementation has send operations block until the matching receive is posted, then this would create a deadlock problem, meaning that two processes are stuck, waiting for each other. Here Process 3 would start the send, but then wait for an acknowledgment from 8, while 8 would do the same and wait for 3. They would wait forever.

This arises in various other ways as well. Suppose we have the manager launch the workers via the call

```
mpi.bcast.cmd(dowork, n, divisors , msgsize)
```

This sends the command to the workers, then immediately returns. By contrast,

```
res <- mpi.remote.exec(dowork ,n ,divisors ,msgsize)
```

would make the same call at the workers, but would wait until the workers were done with their work before returning (and then assigning the results to res). Now suppose the function dowork() does a receive from the manager, and suppose we use that second call above, with mpi.remote.exec(), after which the manager does a send operation, intended to be paired with the receive ops at the workers. In this setting, we would have deadlock.

Deadlock can arise in shared-memory programming as well (Chapter 4), but the message-passing paradigm is especially susceptible to it. One must constantly beware of the possibility when writing message-passing code.

So, what are the solutions? In the example involving Processes 3 and 8 above, one could simply switch the ordering:

```
me <- mpi.comm.rank()
if (me == 3) {
  mpi.send(x,type=2,tag=0,dest=8)
  mpi.recv(y,type=2,tag=0,source=8)
} else if (me == 8) {
  mpi.recv(y,type=2,tag=0,source=3)
  mpi.send(x,type=2,tag=0,dest=3)
}
```

MPI also has a combined send-receive operation, interfaced from Rmpi via mpi.sendrecv().

Another way out of deadlock is to use the nonblocking sends and/or receives, at the cost of additional code complexity.
