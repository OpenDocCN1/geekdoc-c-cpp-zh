

可将 MPI_Scatter 的一个潜在陷阱视为需要向通信组中的所有成员发送相同数据量的需求。但如果执行平台不是同构的呢？如果要最小化执行时间，更快的 CPU 应该被分配更大的工作负载。MPI_Scatterv 满足了这一需求，其中“v”后缀代表 vector。MPI_Scatterv 语法需要两个额外的数组作为输入，以便可以指定每个进程将获得的确切数据量。确切语法是：

```
int MPI_Scatterv(void *sendbuf,        // Address of the buffer to be sent (IN)
                 int *sendcounts,      // Array with as many elements as the communicator size; contains the number of items to send to each process (IN)
                 int *displs,          // Contains the offsets in sendbuf where each of the segments resides (IN); same array size as sendcounts.
                 MPI_Datatype sendtype, // MPI type of sendbuf elements (IN)
                 void *recvbuf,        // Address of receiving buffer (OUT)
                 int recvcount,        // Size of recvbuf (IN)
                 MPI_Datatype recvtype, // MPI type of recvbuf elements (IN)
                 int root,             // Rank of source process (IN)
                 MPI_Comm comm)        // Communicator (IN)
```

有了 MPI_Scatterv，我们就可以避免对矩阵 A 进行填充。相反，必须使用清单 5.12 中的代码。

Listing 5.12: A variation of Listing 5.11 that uses MPI_Scatterv. Only the major differences with the original code are shown.

```
// File : matrix_vector2.cpp
...
int rowsPerProcess; // size of block per MPI process
rowsPerProcess = M/N;
...
if (rank == 0) {
double *a = new double[M * N];
double *b = new double[N];
double *c = new double[N]; // result vector
...
int displs[N];
int sendcnts[N];
for(int i = 0;i<N;++i) {
displs[i] = rowsPerProcess*i;
sendcnts[i] = rowsPerProcess*M;
if(i==N-1)
sendcnts[i] = (N - (N-1)*rowsPerProcess)*N;
}
MPI_Scatterv (A, sendcnts, displs, MPI_DOUBLE, MPI_IN_PLACE, 0,
MPI_DOUBLE, 0, MPI_COMM_WORLD);
MPI_Bcast (B, N, MPI_DOUBLE, 0, MPI_COMM_WORLD);
MV (A, B, C, M, rowsPerProcess);
...
else
{
if (rank == N - 1)
rowsPerProcess = M - (N - 1) * rowsPerProcess;
MPI_Scatterv (NULL, NULL, NULL, MPI_DOUBLE, locA, M * rowsPerProcess, MPI_DOUBLE, 0, MPI_COMM_WORLD);
...
}
```

The major addition to Listing 5.11 is the calculation of the send counts and displacement arrays on lines 13–18. These parameters are not required in any other process but the root, so on line 30 all the corresponding arguments used by the receiving processes are NULL.

Finally, Listing 5.11 has one flaw: result collection is effectively a collective all-to-one operation. The details of how this can be accomplished with a single statement are discussed in the following section.

## 5.11.2 Gathering

Gathering is the exact anti-symmetric operation of scattering: it collects data from all the processes of a communicator into the destination process's repository. Similarly to scattering, MPI provides two functions accommodating uniform and variable data collection: MPI_Gather and MPI_Gatherv. Their syntax is:

```
int MPI_Gather(void *sendbuf,        // Address of the buffer to be sent. Separate in each source process. (IN)
               int sendcnt,          // The number of items to be sent from each process. (IN)
               MPI_Datatype sendtype, // MPI type of sendbuf. (IN)
               void *recvbuf,        // Address of receiving buffer (OUT)
               int recvcount,        // Significant only at the root. Reserved space in recvbuf for sending process. (IN)
               MPI_Datatype recvtype, // MPI type of recvbuf at the root. (IN)
               int root,             // Rank of destination (IN)
               MPI_Comm comm)        // Communicator (IN)
```

```
int MPI_Gatherv(void *sendbuf,     // Address of the buffer to be sent. Separate in each source process. (IN)
                int sendcnt,       // The number of items to be sent from each process. (IN)
                MPI_Datatype sendtype, // MPI type of sendbuf elements. (IN)
                void *recvbuf,     // Address of receiving buffer (OUT)
                int *recvcnts,     // Significant only at the root. How many items to get from each source. (IN)
                int *displs,       // Significant only at the root. Location offsets in recvbuf of sources. (IN)
                MPI_Datatype recvtype, // MPI type of recvbuf elements at the root.
                int root,          // Rank of destination
                MPI_Comm comm)     // Communicator (IN)
```

Adopting Listing 5.12 to use gathering instead of point-to-point communications is straightforward. Given the need to treat the last process in the communicator differently, even during the result collection phase, MPI_Gatherv is deemed more suitable for the circumstances.

In Listing 5.13, we are reusing the sending counts (sendcnts) and displacements arrays (displs) for specifying MPI_Gatherv will collect data from the processes.

## Listing 5.13: Modifications to Listing 5.12 so that MPI_Gatherv can be used to collect the matrix-vector product.

```
// File : matrix_vector3.cpp
int rowsPerProcess;        // size of block per MPI process
rowsPerProcess = M/N;
if (rank == 0) {
    MV( A, B, C, M, rowsPerProcess);
    for(int i=0;i<N;i++) {
        sendcnts[i] = rowsPerProcess;
        displs[i] = i*rowsPerProcess;
        if(i==N-1)
            sendcnts[i] = M - (N-1)*rowsPerProcess;
    }
}
MPI_Gatherv(C, rowsPerProcess, MPI_DOUBLE, C, sendcnts, displs, MPI_DOUBLE, 0, MPI_COMM_WORLD);
```

```
// print out C
...
}
else
{
...
MPI_Scatterv (NULL, NULL, NULL, MPI_DOUBLE, locA, M * rowsPerProcess, MPI_DOUBLE, 0, MPI_COMM_WORLD);
...
MPI_Bcast (B, N, MPI_DOUBLE, 0, MPI_COMM_WORLD);
MV (locA, B, partC, M, rowsPerProcess);
...
MPI_Gatherv(partC, rowsPerProcess, MPI_DOUBLE, NULL, NULL, NULL, MPI_DOUBLE, 0, MPI_COMM_WORLD);
...
}
...
```

## 5.11.3 Reduction

An operation that is frequently taking place in the processing of large collections of data is *reduction*: selecting, extracting, or deriving one or a subset of data items. Some of the simplest examples include summation and finding the minimum or maximum of a set of items.

As an example of reduction, let us consider an MPI version of the multi-threaded function integration program presented in Section 3.7.2. Instead of dynamically assigning parts of the input range and focusing on how to terminate the program, we can do a static uniform partitioning and assign \(\frac{1}{N}\) of the input range to each process, where \(N\) is the number of processes. Effectively we switch our focus from problem data distribution, to result collection.

The shared static variable *result* of the `IntegCalc` class of Listing 3.15 is no longer available in our distributed-memory platform. In order to be able to accumulate the final result, the root could use point-to-point communication to collect the individual partial results and add them up in a \(\Theta(N)\) time complexity operation. However, this process can be sped up considerably by having pairs of processes sum up their results in successive steps as shown in Fig. 5.7. As illustrated, \(N\) does not have to be a power of 2 to be able to use this *tournament tree* pattern to solve the problem in \(\Theta(\lceil lg N \rceil)\).

The mechanics of how the tree in Fig. 5.7 is constructed are revealed if the binary representation of the process ranks are taken into consideration. The communications taking place in Fig. 5.7 are depicted using a different visualization technique in Fig. 5.8.

The reduction operation is taking place over \(\lceil lg N \rceil\) steps, one step for each of the bits required to represent the process ranks. During step \(i\), the \(i\)th bit of a process is examined. If it is 1, it sends its partial sum to the process with the same ID as itself, but with the \(i\)th bit reset. Subsequently, it takes no action. These steps can be more concisely expressed as the code in Listing 5.14.

