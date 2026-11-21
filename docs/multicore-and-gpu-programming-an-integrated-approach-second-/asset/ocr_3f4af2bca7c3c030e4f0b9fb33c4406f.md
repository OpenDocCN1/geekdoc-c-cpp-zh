The alltoOtherGroup MPI_Group variable is used to control which processes are granted access rights in the exposure epoch or are to be accessed in the access epoch. These epochs end (line 80 for access and line 81 for exposure) after all counters are retrieved by the loop of lines 77-79.

The loop of lines 83-85 is then used to calculate where each of the to-be-retrieved buckets should be stored in local memory.

```
// step 3
// start by gathering the counts of data the other processes will
receiving MPI_Alltoall (inBucket, 1, MPI_INT, toRecv, 1, ...
MPI_INT, MPI_COMM_WORLD);
toRecv [rank] = inBucket[rank];
MPI_Win_post (alltoOtherGroup, 0, cntWin);
MPI_Win_start (alltoOtherGroup, 0, cntWin);
for (int i = 0; i < N; i++)
if (i != rank)
MPI_Get (&toRecv[i] + 1, 1, MPI_INT, i, rank, 1, MPI_INT, ...
cntWin);
MPI_Win_complete (cntWin);
MPI_Win_wait (cntWin);
recvOff[0] = 0;
for (int i = 1; i < N; i++)
recvOff[i] = recvOff[i - 1] + toRecv[i - 1];
```

The remote buckets are then retrieved by starting a new exposure epoch for all the processes (line 87). The use of the all MPI_Group allows for simpler code in the loop of lines 89-90, as there is no need for a special code that distinguishes between local and remote bucket arrays. MPI_Get can be used even for copying the local bucket to the appropriate offset of the data array.

The last step before sorting the individual buckets in their respective processes is to lock the dataWin window (line 94), so that the root process will have to wait for the sorting to complete before starting to copy the buckets to its memory.

```
// replacing MPI_Alltoallv (buckets, inBucket, bucketOffset, ...
MPI_INT, data, toRecv, recvOff, MPI_INT, MPI_COMM_WORLD);
MPI_Win_post (all, 0, bucketWin);
MPI_Win_start (all, 0, bucketWin);
for (int i = 0; i < N; i++)
MPI_Get (&(data[recvOff[i]]), toRecv[i], MPI_INT, i, ...
bucketOffset[rank], toRecv[i], MPI_INT, bucketWin);
MPI_Win_complete (bucketWin);
MPI_Win_wait (bucketWin);
MPI_Win_lock (MPI_LOCK_EXCLUSIVE, rank, 0, dataWin); // limit ...
access to data array until it is sorted
```

The sorting can be done with STL's sort algorithm (line 98) before unlocking the dataWin window (line 100).