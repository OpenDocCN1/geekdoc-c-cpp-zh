
For example, the process with my_rank=1 will add one thousand elements a*x[i] and y[i] from i=N=1000 to 2N-1=1999. The process with the my_rank=p-1=9 will add elements from i=n-N=2000 to n-1=9999.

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

- 1. Mathematical model.
- 2. Computational model.
- 3. Numerical algorithm and parallel conversion: MPI
- 4. Serial code and parallel modification: OpenMP
- 5. Computer runs.

Figure 1.2: The computer solution process. OpenMP will be discussed in the next section.

## 1.1.2. OpenMP

OpenMP is a shared address space computer application programming interface (API). It contains a number of compiler directives that instruct C/C++ or FORTRAN “OpenMP aware” compilers to execute certain instructions in parallel and distribute the workload among multiple parallel threads. Shared address space computers fall into two major groups: centralized memory multiprocessors, also called Symmetric Multi-Processors (SMP) as shown in Fig. 1.3, and Distributed Shared Memory (DSM) multiprocessors whose common representative is the cache coherent Non Uniform Memory Access architecture (ccNUMA) shown in Fig. 1.4.

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_17_0.png)

Figure 1.3: The bus based SMP multiprocessor.

SMP computers are also called Uniform Memory Access (UMA). They were the first commercially successful shared memory computers and they still remain popular. Their main advantage is uniform memory access. Unfortunately for large numbers of processors, the bus becomes overloaded and performance deteriorates. For this reason, the bus-based SMP architectures are limited to about 32 or 64 processors. Beyond these sizes, single address memory has to be physically distributed. Every processor has a chunk of the single address space.

Both architectures have single address space and can be programmed by using OpenMP. OpenMP parallel programs are executed by multiple independent threads

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_18_0.png)

Figure 1.4: ccNUMA with cache coherent interconnect.

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_18_1.png)

Figure 1.5: The threads' access to data.

The programmer can explicitly define data that are shared and data that are private. Private data can be accessed only by the thread owning these data. The flow of OpenMP computation is shown in Fig. 1.6. One thread, the master thread, runs continuously from the beginning to the end of the program execution. The worker threads are created for the duration of parallel regions and then are terminated.

When a programmer inserts a proper compiler directive, the system creates a team of worker threads and distributes workload among them. This operation point is called the fork. After forking, the program enters a parallel region where parallel processing is done. After all threads finish their work, the program worker threads cease to exist or are redeployed while the master thread continues its work. The event of returning to the master thread is called the join. The fork and join technique may look like a simple and easy way for parallelizing sequential codes, but the

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_19_0.png)

Figure 1.6: The fork and join OpenMP code flow.

reader should not be deceived. There are several difficulties that will be described and discussed shortly. First of all, how to find whether several tasks can be run in parallel?

In order for any group of computational tasks to be correctly executed in parallel, they have to be independent. That means that the result of the computation does not depend on the order of task execution. Formally, two programs or parts of programs are independent if they satisfy the Bernstein conditions shown in 1.1.

\( I_i \cap O_i = 0 \)
\( I_i \cap O_j = 0 \)
\( O_i \cap O_j = 0 \)
(1.1)

Bernstein's conditions for task independence.

Letters _I_ and _O_ signify input and output. The \(\cap\) symbol means the intersection of two sets that belong to task _i_ or _j_. In practice, determining if some group of tasks can be executed in parallel has to be done by the programmer and may not be very easy. To discuss other shared memory computing issues, consider a very simple programming task. Suppose the dot product of two large vectors **x** and **y** whose number of components is _n_ is calculated. The sequential computation would be accomplished by a simple C loop

```
double dp = 0;
for(int i=0; i<n; i++)
    dp += x[i]*y[i];
```

Inserting, in front of the above for-loop, the OpenMP directive for parallelizing the loop and declaring shared and private variables leads to:

```
1   double dp = 0;
2   #pragma omp parallel for shared(x,y,dp) private(i)
3   for(int i=0; i<n; i++)
4       dp += x[i]*y[i];
```

Unfortunately, this solution would encounter a serious difficulty in computing dp by this code. The difficulty arises because the computation of dp+=x[i]*y[i] is not atomic. This means that more threads than one may attempt to update the value of dp simultaneously. If this happens, the value of dp will depend on the timing of individual threads' operations. This situation is called the data race. The difficulty can be removed in two ways.

One way is by using the OpenMP critical construct #pragma omp critical in front of the statement dp+=x[i]*y[i]; The directive critical forces threads to update dp one at a time. In this way, the updating relation dp+=x[i]*y[i] becomes atomic and is executed correctly. That means every thread executes this operation alone and completely without interference of other threads. With this addition, the code becomes:

```
1   double dp = 0;
2   #pragma omp parallel for shared(x,y,dp) private(i)
3   for(int i=0; i<n; i++)
4       #pragma omp critical
5           dp += x[i]*y[i];
```

In general, the block of code following the critical construct is computed by one thread at a time. In our case, the critical block is just one line of code dp+=x[i]*y[i];. The second way for fixing the problem is by using the clause reduction that ensures adding correctly all partial results of the dot product. Below is a correct fragment of code for computing dp with the reduction clause.

```
1   double dp = 0;
2   #pragma omp parallel for reduction(+:dp) shared(x,y) private(i)
3   for(int i=0; i<n; i++)
4       dp += x[i]*y[i];
```

Use of the critical construct amounts to serializing the computation of the critical region, the block of code following the critical construct. For this reason, large critical regions degrade program performance and ought to be avoided. Using the reduction clause is more efficient and preferable. The reader may have noticed that the loop counter variable i is declared private, so each thread updates its loop counter independently without interference. In addition to the parallelizing construct parallel for that applies to C for-loops, there is a more general section construct that parallelizes independent sections of code. The section construct makes it possible to apply OpenMP to task parallelism where several threads can compute different sections of a code. For computing two parallel sections, the code structure is:
