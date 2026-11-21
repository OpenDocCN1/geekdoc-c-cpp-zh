![](bbox=[0.32, 0.11, 0.68, 0.4])

FIGURE 5.17 An example of the interaction between two processes when MPI_Win_fence is used to establish and terminate an epoch. The slanted dashed lines represent communications. The vertical dotted lines represent idle times.

completed by a call to MPI_Win_fence. MPI_Win_fence is similar to MPI_Barrier in the sense that all the processes in a communicator used to create a window must call it. The syntax is the following:

```
```c
int MPI_Win_fence(int assert, MPI_Win win)
// Assertion flags , used for
// optimization (IN)
MPI_Win win)
// Window object handle (IN)
```
```

The assert parameter, which is also found in other synchronization functions, is a bitwise OR of symbolic constants that represent conditions (assertions) that could be taken into consideration in streamlining the communications taking place during synchronization. A value of 0 can be safely used in the place of the assert flag, which indicates that no condition is guaranteed.

The MPI standard declares that the MPI_Win_fence call both ends the preceding epoch and starts a new epoch, so a sequence of MPI_Win_fence, MPI_Put, MPI_Win_fence, MPI_Get, MPI_Win_fence is possible. In general, MPI_Win_fence calls should enclose RMA communication calls.

During an access epoch, a process P may access any of the remote memory blocks exported via the window, and any other process may access P's own local memory block. This kind of synchronization is best suited for applications that exhibit interleaved periods of computation and global data exchange. An example of the interaction taking place in this case is shown in Fig. 5.17.

Because MPI_Win_fence is a collective operation, it suffers from high synchronization costs.