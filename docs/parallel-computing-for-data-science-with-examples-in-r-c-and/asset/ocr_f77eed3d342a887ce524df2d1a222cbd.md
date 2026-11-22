program to space in the OS, after which x is reusable. The point is that the call could return long before the data reaches the receiver.

Other implementations of MPI, though, wait until the destination process, number 8 in the example above, has received the transmitted data. The call to mpi.send() at the source process won't return until this happens.

Due to network delays, there could be a large performance difference between the two MPI implementations. There are also possible implications for deadlock (Section 8.7.2).

In fact, even with the first kind of implementation, there may be some delay. For such reasons, MPI offers nonblocking send and receive functions, for which Rmpi provides the interfaces such as mpi.isend() and mpi.irecv(). This way you can have your code get a send or receive started, do some other useful work, and then later check back to see if the action has been completed, using a function such as mpi.test().

# 8.7.2 The Dreaded Deadlock Problem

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