

```
// type of data stored in the
// memory region (IN)
MPI_Info info, // Object handle used for
// optimization hints (IN)
MPI_Comm comm, // Communicator (IN)
MPI_Win *win) // Window object address
// to be initialized (OUT)
```

MPI_Win_create 是一个集体调用，因此必须由通信器中的所有进程调用。每个进程可以为其通过窗口对象暴露的本地缓冲区指定不同的参数。单边通信调用需要同时指定窗口引用和目标进程的秩。只要远程内存访问符合指定的缓冲区，就不应该有问题。

The disp_unit parameter should be set to the size of the data type of the buffer. Its purpose is to simplify access to individual array elements.

disp_unit 参数应设置为缓冲区数据类型的大小。其目的是简化对单个数组元素的访问。

The MPI_Info parameter is an opaque object (an object of an unspecified type) that serves as a placeholder for (key, value) pairs that can assist MPI in optimizing the related operations. MPI provides a set of functions for setting or querying the pairs in an MPI_Info object (MPI_Info_create, MPI_Info_get, etc.). For our purposes, we can simply use the MPI_INFO_NULL symbolic constant instead.

MPI_Info 参数是一个不透明对象（一种未指定类型的对象），用作 (key, value) 对的占位符，这些键值对可以协助 MPI 优化相关操作。MPI 提供了一组用于设置或查询 MPI_Info 对象中键值对的函数（MPI_Info_create、MPI_Info_get 等）。出于我们的目的，可以简单地使用 MPI_INFO_NULL 符号常量代替。

A window object is destroyed by the call:

```
int MPI_Win_free(MPI_Win *win) // Window obj. address (IN/OUT)
```

窗口对象通过以下调用销毁：

```
int MPI_Win_free(MPI_Win *win) // Window obj. address (IN/OUT)
```

Upon a successful execution, win is set to MPI_WIN_NULL.

成功执行后，win 将被设置为 MPI_WIN_NULL。

RMA distinguishes between two types of functions: **communication** and **synchronization**. RMA suffers from the same consistency problems that are examined in Section 3.5. MPI provides a set of synchronization functions that allow the developers to implement strict or loose consistency models, as best suited for the application at hand.

RMA 区分两种类型的函数：**通信**和**同步**。RMA 存在第 3.5 节中探讨的相同一致性问题。MPI 提供了一组同步函数，允许开发人员根据手头应用程序的最佳情况实现严格或松散的一致性模型。

## 5.17.1 RMA communication functions

## 5.17.1 RMA 通信函数

RMA provides three communication functions:

- MPI_Put: copies data from the caller memory to the target memory.
- MPI_Get: copies data from the target memory to the caller memory.
- MPI_Accumulate: adds local data to the target memory.

RMA 提供三个通信函数：

- MPI_Put：将数据从调用者内存复制到目标内存。
- MPI_Get：将数据从目标内存复制到调用者内存。
- MPI_Accumulate：将本地数据添加到目标内存。

All the above functions are non-blocking: the call initiates the transfer but there is no way to know when it will be complete, other than calling the synchronization functions discussed in the next section. This behavior opens up an opportunity for optimizations, as MPI can choose to send aggregate access requests (i.e., a bunch of them together), instead of individual ones. It also opens the backdoor for programming errors due to memory corruption: a process should not access a buffer that it has exported via a window, until it is known that RMA calls have been completed.

上述所有函数都是非阻塞的：调用启动传输，但除了调用下一节讨论的同步函数外，无法知道何时完成。这种行为为优化提供了机会，因为 MPI 可以选择发送聚合访问请求（即一批一起发送），而不是单个请求。它也为由于内存损坏导致的编程错误打开了后门：进程不应访问其通过窗口导出的缓冲区，直到已知 RMA 调用已完成。

The syntax of these functions and an explanation of their parameters is given below:

这些函数的语法及其参数说明如下：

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

MPI_Accumulate 的行为与 MPI_Reduce 类似，它获取本地和远程数据，并将其归约结果存储在远程进程缓冲区中。MPI_Accumulate 允许简单实现共享计数器等功能。

An example of the use of these functions will be presented following the discussion of the synchronization functions.

这些函数的使用示例将在讨论同步函数之后介绍。

MPI-3 has added request-based versions of the above functions that return a reference to an MPI_Request structure that can be used to check when the operation is complete. These versions are only valid for use in passive target operations (see Section 5.17.2).

MPI-3 添加了上述函数的基于请求的版本，这些版本返回对 MPI_Request 结构的引用，可用于检查操作何时完成。这些版本仅适用于被动目标操作（参见第 5.17.2 节）。

## 5.17.2 RMA synchronization functions

## 5.17.2 RMA 同步函数

MPI provides two different approaches to implementing RMA, each coming with its own set(s) of functions for synchronization:

- Active target: the process having its memory accessed is actively participating in the data exchange. The time span during which a process is allowed to perform RMA communications is called exposure epoch, and it is controlled by the target process, i.e., the owner of memory exported through the window. Two sets of functions can be used in this case. Their difference lies in how the exposure epoch is set up.

- Passive target: only the process performing the get, put, or accumulate operation(s) is controlling the proceedings. Similarly to the active target case, all RMA communications have to take place within a time span identified as access epoch. This time period is controlled by the origin process, i.e., the one controlling the operations.

MPI 提供两种不同的 RMA 实现方法，每种方法都有自己的一组（或几组）用于同步的函数：

- 主动目标：其内存被访问的进程积极参与数据交换。允许进程执行 RMA 通信的时间段称为暴露时期（exposure epoch），由目标进程控制，即通过窗口导出内存的所有者。在这种情况下可以使用两组函数。它们的区别在于暴露时期的设置方式。

- 被动目标：仅执行 get、put 或 accumulate 操作的进程控制整个过程。与主动目标情况类似，所有 RMA 通信都必须在称为访问时期（access epoch）的时间段内进行。该时间段由源进程控制，即控制操作的进程。

The epochs (exposure for the target and access for the origin) essentially mark periods of time where changes are allowed in the shared memory of the target process, and any attempt to use the data by the target process may result in incoherent results. The end of an epoch marks the application of all pending/requested changes and the implied permission to start using the data at the target process.

时期（目标的暴露时期和源的访问时期）本质上标记了允许更改目标进程共享内存的时间段，目标进程任何试图使用数据的行为都可能导致结果不一致。时期的结束标志着所有挂起/请求的更改被应用，并隐含允许在目标进程开始使用数据。

When exactly communications take place during an epoch is not specified by the MPI standard, leaving room for optimizations by the MPI implementations. The only certain thing is that when an epoch is closed, the corresponding calls (e.g., MPI_Win_complete, MPI_Win_fence, etc.) will return when any modifications made to the window data are committed, both at the target processes and at any local copies that may be privately kept by MPI at the origin processes.

MPI 标准未指定时期内通信的确切发生时间，为 MPI 实现的优化留出了空间。唯一确定的是，当时期关闭时，相应的调用（例如 MPI_Win_complete、MPI_Win_fence 等）将在窗口数据的任何修改在目标进程以及源进程中 MPI 可能私下保存的任何本地副本上提交后返回。

- 1. MPI_Win_fence: this function is used for active target RMA. The access epoch in the origin process and the exposure epoch in the target process are started and

![](img/3bb2d26f75394d1c5a3c31f11b290faf_331_0.png)

FIGURE 5.17 An example of the interaction between two processes when MPI_Win_fence is used to establish and terminate an epoch. The slanted dashed lines represent communications. The vertical dotted lines represent idle times.

completed by a call to MPI_Win_fence. MPI_Win_fence is similar to MPI_Barrier in the sense that all the processes in a communicator used to create a window must call it. The syntax is the following:

- 1. MPI_Win_fence：此函数用于主动目标 RMA。源进程中的访问时期和目标进程中的暴露时期启动和

![](img/3bb2d26f75394d1c5a3c31f11b290faf_331_0.png)

图 5.17 当使用 MPI_Win_fence 建立和终止时期时，两个进程之间交互的示例。斜线虚线表示通信。垂直点线表示空闲时间。

完成由调用 MPI_Win_fence 完成。MPI_Win_fence 类似于 MPI_Barrier，因为用于创建窗口的通信器中的所有进程都必须调用它。语法如下：

```
int MPI_Win_fence(int assert, MPI_Win win)
// Assertion flags, used for optimization (IN)
// Window object handle (IN)
```

The assert parameter, which is also found in other synchronization functions, is a bitwise OR of symbolic constants that represent conditions (assertions) that could be taken into consideration in streamlining the communications taking place during synchronization. A value of 0 can be safely used in the place of the assert flag, which indicates that no condition is guaranteed.

assert 参数（也出现在其他同步函数中）是符号常量的按位或，这些符号常量表示在同步期间优化通信时可以考虑的条件（断言）。值 0 可以安全地用作 assert 标志，表示不保证任何条件。

The MPI standard declares that the MPI_Win_fence call both ends the preceding epoch and starts a new epoch, so a sequence of MPI_Win_fence, MPI_Put, MPI_Win_fence, MPI_Get, MPI_Win_fence is possible. In general, MPI_Win_fence calls should enclose RMA communication calls.

MPI 标准声明 MPI_Win_fence 调用既结束前一个时期又启动一个新时期，因此可能出现 MPI_Win_fence、MPI_Put、MPI_Win_fence、MPI_Get、MPI_Win_fence 这样的序列。通常，MPI_Win_fence 调用应围绕 RMA 通信调用。

During an access epoch, a process P may access any of the remote memory blocks exported via the window, and any other process may access P's own local memory block. This kind of synchronization is best suited for applications that exhibit interleaved periods of computation and global data exchange. An example of the interaction taking place in this case is shown in Fig. 5.17.

在访问时期期间，进程 P 可以访问通过窗口导出的任何远程内存块，任何其他进程都可以访问 P 的本地内存块。这种同步最适合计算和全局数据交换交替出现的应用程序。此情况下发生的交互示例如图 5.17 所示。

Because MPI_Win_fence is a collective operation, it suffers from high synchronization costs.

由于 MPI_Win_fence 是集体操作，它承受着高同步开销。

