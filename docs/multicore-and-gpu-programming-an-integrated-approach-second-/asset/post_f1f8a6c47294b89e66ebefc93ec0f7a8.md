
```
// type of data stored in the
// memory region (IN)
MPI_Info info, // Object handle used for
// optimization hints (IN)
MPI_Comm comm, // Communicator (IN)
MPI_Win *win) // Window object address
// to be initialized (OUT)
```

MPI_Win_create is a collective call, so it must be called by all processes in a communicator. Each process may specify different parameters for its own local buffer that is exposed via the window object. One-sided communication calls require the specification of both the window reference and the target's rank. As long as remote memory accesses fit into the prescribed buffer, there should be no problem.

The disp_unit parameter should be set to the size of the data type of the buffer. Its purpose is to simplify access to individual array elements.

The MPI_Info parameter is an opaque object (an object of an unspecified type) that serves as a placeholder for (key, value) pairs that can assist MPI in optimizing the related operations. MPI provides a set of functions for setting or querying the pairs in an MPI_Info object (MPI_Info_create, MPI_Info_get, etc.). For our purposes, we can simply use the MPI_INFO_NULL symbolic constant instead.

A window object is destroyed by the call:

```
int MPI_Win_free(MPI_Win *win) // Window obj. address (IN/OUT)
```

Upon a successful execution, win is set to MPI_WIN_NULL.

RMA distinguishes between two types of functions: **communication** and **synchronization**. RMA suffers from the same consistency problems that are examined in Section 3.5. MPI provides a set of synchronization functions that allow the developers to implement strict or loose consistency models, as best suited for the application at hand.

## 5.17.1 RMA communication functions

RMA provides three communication functions:

- MPI_Put: copies data from the caller memory to the target memory.
- MPI_Get: copies data from the target memory to the caller memory.
- MPI_Accumulate: adds local data to the target memory.

All the above functions are non-blocking: the call initiates the transfer but there is no way to know when it will be complete, other than calling the synchronization functions discussed in the next section. This behavior opens up an opportunity for optimizations, as MPI can choose to send aggregate access requests (i.e., a bunch of them together), instead of individual ones. It also opens the backdoor for programming errors due to memory corruption: a process should not access a buffer that it has exported via a window, until it is known that RMA calls have been completed.

The syntax of these functions and an explanation of their parameters is given below:

```
int MPI_Get(void
    *origin_addr, // Address of buffer to store retrieved data (OUT)
    int origin_count, // Buffer size in number of items (IN)
    MPI_Datatype origin_dtype, // *origin_addr datatype (IN)
    int target_rank, // Rank of process to read from (IN)
    MPI_Aint target_disp, // Displacement/array index to start getting data from (IN)
    int target_count, // Displacement is in datatype units (IN)
    MPI_Datatype target_dtype, // *target_addr datatype to retrieve (IN)
    MPI_Win win) // Buffer address is inferred from the window (IN)
    // Window object (IN)
```

```
int MPI_Put(void
    *origin_addr, // Address of data to be sent (IN)
    int origin_count, // Buffer size in number of items (IN)
    MPI_Datatype origin_dtype, // *origin_addr datatype (IN)
    int target_rank, // Rank of process to send data to (IN)
    MPI_Aint target_disp, // Displacement/array index to start putting data in (IN)
    int target_count, // Storage size in number of items (IN)
    MPI_Datatype target_dtype, // Target buffer datatype (IN)
    MPI_Win win) // Actual address is inferred from the window (IN)
    // Window object handle (IN)
```

```
int MPI_Accumulate(void
    *origin_addr, // Buffer address of data to be sent (IN)
    int origin_count, // Buffer size in number of items (IN)
    MPI_Datatype origin_type, // *origin_addr type (IN)
    int target_rank, // Rank of process to send data to (IN)
    MPI_Aint target_disp, // Starting array index in dest. process (IN)
    int target_count, // Actual target address is inferred from the window (IN)
    MPI_Datatype target_type, // Target buffer datatype (IN)
    MPI_Op op, // Reduction operation (IN)
    // Symbolic constant, same as in MPI_Reduce (IN)
    MPI_Win win) // Window object handle (IN)
```

MPI_Accumulate behaves in a similar manner to MPI_Reduce, taking local and remote data and storing their reduction in the remote process buffer. MPI_Accumulate allows the simple implementation of shared counters, among other things.

An example of the use of these functions will be presented following the discussion of the synchronization functions.

MPI-3 has added request-based versions of the above functions that return a reference to an MPI_Request structure that can be used to check when the operation is complete. These versions are only valid for use in passive target operations (see Section 5.17.2).

## 5.17.2 RMA synchronization functions

MPI provides two different approaches to implementing RMA, each coming with its own set(s) of functions for synchronization:

- Active target: the process having its memory accessed is actively participating in the data exchange. The time span during which a process is allowed to perform RMA communications is called exposure epoch, and it is controlled by the target process, i.e., the owner of memory exported through the window. Two sets of functions can be used in this case. Their difference lies in how the exposure epoch is set up.

- Passive target: only the process performing the get, put, or accumulate operation(s) is controlling the proceedings. Similarly to the active target case, all RMA communications have to take place within a time span identified as access epoch. This time period is controlled by the origin process, i.e., the one controlling the operations.

The epochs (exposure for the target and access for the origin) essentially mark periods of time where changes are allowed in the shared memory of the target process, and any attempt to use the data by the target process may result in incoherent results. The end of an epoch marks the application of all pending/requested changes and the implied permission to start using the data at the target process.

When exactly communications take place during an epoch is not specified by the MPI standard, leaving room for optimizations by the MPI implementations. The only certain thing is that when an epoch is closed, the corresponding calls (e.g., MPI_Win_complete, MPI_Win_fence, etc.) will return when any modifications made to the window data are committed, both at the target processes and at any local copies that may be privately kept by MPI at the origin processes.

- 1. MPI_Win_fence: this function is used for active target RMA. The access epoch in the origin process and the exposure epoch in the target process are started and

![](img/3bb2d26f75394d1c5a3c31f11b290faf_331_0.png)

FIGURE 5.17 An example of the interaction between two processes when MPI_Win_fence is used to establish and terminate an epoch. The slanted dashed lines represent communications. The vertical dotted lines represent idle times.

completed by a call to MPI_Win_fence. MPI_Win_fence is similar to MPI_Barrier in the sense that all the processes in a communicator used to create a window must call it. The syntax is the following:

```
int MPI_Win_fence(int assert, MPI_Win win)
// Assertion flags, used for optimization (IN)
// Window object handle (IN)
```

The assert parameter, which is also found in other synchronization functions, is a bitwise OR of symbolic constants that represent conditions (assertions) that could be taken into consideration in streamlining the communications taking place during synchronization. A value of 0 can be safely used in the place of the assert flag, which indicates that no condition is guaranteed.

The MPI standard declares that the MPI_Win_fence call both ends the preceding epoch and starts a new epoch, so a sequence of MPI_Win_fence, MPI_Put, MPI_Win_fence, MPI_Get, MPI_Win_fence is possible. In general, MPI_Win_fence calls should enclose RMA communication calls.

During an access epoch, a process P may access any of the remote memory blocks exported via the window, and any other process may access P's own local memory block. This kind of synchronization is best suited for applications that exhibit interleaved periods of computation and global data exchange. An example of the interaction taking place in this case is shown in Fig. 5.17.

Because MPI_Win_fence is a collective operation, it suffers from high synchronization costs.
