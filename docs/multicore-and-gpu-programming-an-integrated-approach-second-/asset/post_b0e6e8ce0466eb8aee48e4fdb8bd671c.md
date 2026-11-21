
sort is governed by the recurrence relation

\( C(M) = \begin{cases} M + B \cdot C(\frac{M}{B}) & \text{if } M > 1 \\ 0 & \text{if } M = 1 \end{cases} \) (5.4)

as each bucket is expected to get the same amount of items \(\frac{M}{B}\) and each bucket is to be subsequently recursively sorted. It can be easily shown that \(C(M) = M \cdot log_B(M)\), making the complexity asymptotically approach a linear one as the number of buckets increases.

What makes bucket sort particularly interesting among sorting algorithms is that it can be easily parallelized by applying the geometric data decomposition pattern (see Section 2.3.3). The required steps which amount to assigning one bucket per process are 10:

- 1. Split the input data into \(N\) groups and distribute (scatter) them to the processes.
- 2. Each process scans and separates the \(\frac{M}{N}\) data into \(N\) buckets.
- 3. Processes exchange the data that are supposed to be handled by other processes (all-to-all scatter).
- 4. Each process sorts its part of the data, using any sorting algorithm.
- 5. Sorted data are collected using a gather operation.

A sample implementation of this algorithm is shown in Listing 5.18.

The inner workings of Listing 5.18 can be more easily comprehended via the simple tracing example shown in Fig. 5.11, where nine integers in the range [1,9] are sorted.

## Listing 5.18: A parallel implementation of bucket sort in MPI, using collective communications. Once the buckets are split, they are sorted using quicksort.

```cpp
// File : bucketsort.cpp
...
int rank, N;
MPI_Comm_rank( MPI_COMM_WORLD, &rank);
MPI_Comm_size( MPI_COMM_WORLD, &N);
MPI_Status status;
...
if (argc == 1)
{
    if (rank == 0)
    cerr << "Usage: " << argv[0] << " number_of_items\n";
}
exit (1);
}
}
int N = atoi (argv[1]);
int maxitemsPerBucket = ceil (1.0 * M / N); // used in case M is not evenly divided by N
int deliveredItems;
int bucketRange = ceil (1.0 * (MAX - MIN) / N);
unique_ptr<int[]> data = make_unique<int[]>(N * maxitemsPerBucket);
// array allocation exceeds M to allow easy scattering
unique_ptr<int[]> buckets = make_unique<int[]>(N * maxitemsPerBucket);
unique_ptr<int[]> bucketOffset = make_unique<int[]>(N); // where
unique_ptr<int[]> inBucket = make_unique<int[]>(N); // how many
unique_ptr<int[]> toRecv = make_unique<int[]>(N); // counts how many items will be received from each process
unique_ptr<int[]> recvOff = make_unique<int[]>(N); // offsets for sent data
if (rank == 0)
initData (MIN, MAX, data, N);
// initialize bucket counters and offsets
for (int i = 0; i < N; i++)
{
    inBucket[i] = 0;
    bucketOffset[i] = i * maxitemsPerBucket;
}
// step 1
MPI_Scatter (data.get(), maxitemsPerBucket, MPI_INT, data.get(), maxitemsPerBucket, MPI_INT, 0, MPI_COMM_WORLD);
deliveredItems = (rank == N - 1) ? (M - (N - 1) * maxitemsPerBucket : maxitemsPerBucket;
// step 2
// split into buckets
for (int i = 0; i < deliveredItems; i++)
{
    int idx = (data[i] - MIN) / bucketRange;
    int off = bucketOffset[idx] + inBucket[idx];
    buckets[off] = data[i];
    inBucket[idx]++;
}
// step 3
// start by gathering the counts of data the other processes will send
MPI_Alltoall (inBucket.get(), 1, MPI_INT, toRecv.get(), 1, MPI_INT, MPI_COMM_WORLD);

recvOff[0] = 0;
for (int i = 1; i < N; i++)
recvOff[i] = recvOff[i - 1] + toRecv[i - 1];

MPI_Alltoallv (buckets.get(), inBucket.get(), bucketOffset.get(), MPI_INT, data.get(), toRecv.get(), recvOff.get(), MPI_INT, MPI_COMM_WORLD);

// step 4
// apply quicksort to the local bucket
int localBucketSize = recvOff[N - 1] + toRecv[N - 1];
sort(data.get(), data.get()+localBucketSize);

// step 5
MPI_Gather (&localBucketSize, 1, MPI_INT, toRecv.get(), 1, MPI_INT, 0, MPI_COMM_WORLD);
if (rank == 0)
{
recvOff[0] = 0;
for (int i = 1; i < N; i++)
recvOff[i] = recvOff[i - 1] + toRecv[i - 1];
}

MPI_Gatherv (data.get(), localBucketSize, MPI_INT, data.get(), toRecv.get(), recvOff.get(), MPI_INT, 0, MPI_COMM_WORLD);

// print results
if (rank == 0)
{
for (int i = 0; i < M; i++)
cout << data[i] << " ";
cout << endl;
}
```

The five steps identified above for our parallel bucket sort are clearly marked in code. The following discussion fills in the implementation details:

- Bucket sort is not an in-place algorithm. A separate buffer is required for holding the data while they are being distributed to buckets. Each bucket should have enough space allocated for it to be able to hold the complete input data. Because the M data are uniformly scattered to our N processes (line 41), each process must allocate M / N bucket space. Buckets are allocated as a single array (buckets). The beginning of each individual bucket within the single array and the number of items it contains are the job of arrays bucketOffset and inBucket,

| PC Step | Variable | Process 0 | Process 1 | Process 2 |
|---------|----------|-----------|-----------|-----------|
| 34 | data | 2 7 3 8 | 7 6 9 1 4 | |
| 1 | data | 2 7 3 8 | 7 6 9 1 4 | 8 7 6 9 1 4 |
| 55 | buckets | 2 3 | 7 | 0 1 2 6 8 7 1 4 9 |
| 2 | inBucket | 2 0 1 | 0 1 2 | 1 1 1 |
| 57 | toRecv | 2 0 1 | 0 1 1 | 1 2 1 |
| 61 | recvOff | 0 2 2 | 0 0 1 | 0 1 3 |
| 65 | data | 2 3 1 | 6 4 | 7 8 7 9 |
| 69 | data | 1 2 3 | 4 6 | 7 7 8 9 |
| 70 | toRecv | 3 2 4 | | |
| 77 | recvOff | 0 3 5 | | |
| 80 | data | 1 2 3 4 6 7 7 8 9 | | |

FIGURE 5.11 A trace of the parallel bucket sort of Listing 5.18 upon sorting nine integers using three processes. PC stands for Program Counter and it represents the next line of code in Listing 5.18 to be executed. Time runs from top to bottom. The corresponding steps and the variables that are affected by them in each process are shown.

respectively. The former may seem redundant, as a bucket's offset is a matter of a simple calculation (line 37), but it is actually required for calling MPI_Alltoallv (line 61).

- Processes exchange the data that belong to other buckets with their respective “owner” processes. In this case, an all-to-all scatter would be the ideal candidate for minimizing the communication overhead. Because there is typically a non-uniform distribution of the data in the buckets, using MPI_Alltoall would require the transmission of dummy data and it would result in a non-contiguous storage of data in each process.

To overcome this problem, the processes initially exchange the number of data that they intend to send to the other ones (line 56). With this information, each process calculates the offsets where the incoming data will be stored (lines 57-59) and proceeds to use MPI_Alltoallv for the exchange (line 61). This results in contiguous data storage in the data array that can then be sorted (line 66).

- A similar problem with the data exchange of step 3 exists for the gathering of the data to the root process. The root initially collects the amount of data each process will submit using MPI_Gatherv (line 69). Appropriate receive offsets can then be calculated (lines 70–75), prior to using MPI_Gatherv (line 77) to complete the parallel sorting operation.

## 5.11.6 All-to-all reduction

The all-to-all reduction operation has no difference from the reduction discussed in Section 5.11.3, other than the fact that all participating processes get a copy of the reduction result and not just the root. The syntax of the MPI_Allreduce function reflects this feature by the removal of the "root" parameter:

```cpp
int MPI_Allreduce(void *sendbuf, /* Address of the buffer to be sent. Separate in each source process. (IN) */
                  void *recvbuf, /* Address of receiving buffer (OUT). Significant in all proc. */
                  int count, /* Number of elements to send */
                  MPI_Datatype datatype, /* MPI type of sendbuf and recvbuf elements (IN) */
                  MPI_Op op, /* Symbolic constant identifying the type of reduction to be performed (IN) */
                  MPI_Comm comm /* Communicator (IN) */)
```

Similar to the all-to-all gathering operation, an all-to-all reduction can be accomplished by using the butterfly communication pattern. The only difference with the scheme discussed in Section 5.11.3 is that between steps/stages of the algorithm, reduction is performed on the so far received data. In that respect, butterfly-based, all-to-all reduction requires a much smaller amount of data to be communicated overall.

An example of the use of the all-to-all reduction operation would be a parallel genetic algorithm. Genetic algorithms are heuristic optimization techniques that describe possible solutions to an optimization problem as a population of "individuals", each solution modeled as an individual. This population "evolves" over several iterations (called generations) by applying changes to the individuals inspired by biology: crossover and mutation. The best individuals of a population are selected to survive into the next generation of the algorithm.

A parallel genetic algorithm could be designed around the partitioning of the population (data decomposition), whereas each node/process evolves a subset of the individuals. The best individuals can be selected and used for the next generation by employing an all-to-all reduction.

## 5.11.7 Global synchronization

Some algorithms, like Jacobi's method for solving a system of linear equations, require that data are collected and updated prior to continuing with the next iteration. This data collection and synchronization step can be done via the MPI_Alltoall function or some other form of collective operation. If no data need to be exchanged though, synchronization can be accomplished by the MPI_Barrier function.

MPI_Barrier receives as a parameter a communicator:

```cpp
int MPI_Barrier( MPI_Comm comm )
```
