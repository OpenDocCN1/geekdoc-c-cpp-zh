```
```cpp
// step 4
// apply quicksort to the local bucket
int localBucketSize = recvOff[N - 1] + toRecv[N - 1];
sort(data.get(), data.get()+localBucketSize);
MPI_Win_unlock (rank, dataWin);    // data array is available ->
                                   again
```
```

Finally, the root process gathers the sizes of the individual buckets (line 102) and calculates the offsets where each one will have to be copied (lines 103-108). Line 102 holds the only collective function remnant of the original Listing 5.18. The reason is just simplicity. Replacing collective communication functions with RMA operations tends to enlarge the code as a direct comparison to Listing 5.18 can reveal.

Once the bucket sizes are known to the root process, it can start to lock each individual bucket (line 115) before copying the remote, sorted subarray to its proper place in its local memory (line 116). The passive target RMA is terminated by line 117.

```
```cpp
// step 5
MPI_Gather (&localBucketSize, 1, MPI_INT, toRecv.get(), 1, MPI_INT <-
           0, MPI_COMM_WORLD);
if (rank == 0)
{
    recvOff[0] = 0;
    for (int i = 1; i < N; i++)
        recvOff[i] = recvOff[i - 1] + toRecv[i - 1];
}
// replacing MPI_Gather (data, localBucketSize, MPI_INT, data, <-
toRecv, recvOff, MPI_INT, 0, MPI_COMM_WORLD);
if (rank == 0)
{
    for (int i = 1; i < N; i++)
    {
        MPI_Win_lock (MPI_LOCK_EXCLUSIVE, i, 0, dataWin);    // ->
        gain access to remote data array
        MPI_Get (&(data[recvOff[i]]), toRecv[i], MPI_INT, i, 0, <-
        toRecv[i], MPI_INT, dataWin);
        MPI_Win_unlock (i, dataWin);    // release lock to remote ->
        data array
    }
}
// print results
if (rank == 0)
{
    for (int i = 0; i < N; i++)
        cout << data[i] << " ";
    cout << endl;
}
```
```