For example, the process with my_rank=1 will add one thousand elements a^x[i] and y[i] from i=N=1000 to 2N-1=1999. The process with the my_rank=p-1=9 will add elements from i=n-N=2000 to n-1=9999.

One can now appreciate the usefulness of assigning a rank ID to each process. This simple concept makes it possible to send and receive messages and share the workloads as illustrated above. Of course, before each process can execute its code for computing a part of the vector z it must receive the needed data. This can be done by one process initializing the vectors x and y and sending appropriate groups of data to all remaining processes. The computation of SAXPY is an example of data parallelism. Each process executes the same code on different data.

To implement function parallelism where several processes execute different programs ranks can be used. In the SAXPY example the block of code containing the loop will be executed by all p processes without exception. But if one process, for example the process rank 0, has to do something different than all others this could be accomplished by specifying the task as follows:

```
if (my_rank == 0)
{execute specified here task}
```

This block of code will be executed only by the process with my_rank==0. In the absence of 'if (my_rank==something)' instructions, all processes will execute the block of code {execute this task}. This technique can all be used for a case where processes have to perform several different computations required in the task-parallel algorithm. MPI is universal. It can express every kind of algorithmic parallelism.

An important concern in parallel computing is the efficiency issue. MPI often can be computationally efficient because all processes use only local memories. On the other hand, processes require network communication to place data in proper process memories in proper times. This need for moving data is called the algorithmic synchronization, and it creates the communication overhead, impacting negatively the parallel program performance. It might significantly damage performance if the program sends many short messages. The communication overhead can be reduced by grouping data for communication. By grouping data for communication created are larger user defined data types for larger messages to be sent less frequently. The benefit is avoiding the latency times.

On the negative side of the MPI evaluation score card is its inability for incremental (part by part) conversion from a serial code to an MPI parallel code that is algorithmically equivalent. This problem is attributed to the relatively high level of MPI program design. To design an MPI program, one has to modify algorithms. This work is done at an earlier stage of the parallel computing process than developing parallel codes. Algorithmic level modification usually can't be done piecewise. It has to be done all at once. In contrast, in OpenMP a programmer makes changes to sequential codes written in C or FORTRAN.

Fig. 1.2 shows the difference. The code level modification makes possible incremental conversions. In a commonly practiced conversion technique, a serial code is converted incrementally from the most compute-intensive program parts to the least compute intensive parts until the parallelized code runs sufficiently fast. For further study of MPI, the book [1] is highly recommended.