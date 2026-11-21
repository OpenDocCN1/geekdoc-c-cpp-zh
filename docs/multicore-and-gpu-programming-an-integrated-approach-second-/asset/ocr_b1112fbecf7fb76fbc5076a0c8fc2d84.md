![](bbox=[0.206, 0.106, 0.735, 0.382])

FIGURE 5.19
An example of the interaction between three processes when MPI_Win_lock and MPI_Win_unlock are used to establish passive target synchronization. Process A is trying to get an exclusive lock in order to modify the target's memory, while process C is trying to get a shared lock in order to read the target's memory. The slanted dashed lines represent communications, while the vertical dotted lines represent idle times.

The initial steps shown below entail the allocation of memory for the data array (line 23), the buckets (line 24), the bucket offsets (line 25), the bucket content counters (line 26), the receive counters (line 28), and the offsets for data retrieval (line 29). Lines 42-44 create and populate two process groups: one containing all the processes (all) and one containing all the processes but the calling one (allOtherGroup). These two groups are used for commencing the exposure epochs.

Also three windows are created: one for accessing the buckets (bucketWin, line 46), one for the bucket counters (entWin, line 47), and one for the unsorted, initial data arrays (dataWin, line 48).

# Listing 5.26: A parallel bucket sort implementation that uses RMA for data exchange between the processes.

```
// File : bucketsortRMA.cpp

int main (int argc, char **argv)
{
    MPI_Init (&argc, &argv);

    int rank, N;
    MPI_Comm_rank (MPI_COMM_WORLD, &rank);
    MPI_Comm_size (MPI_COMM_WORLD, &N);
    MPI_Status status;

    if (argc == 1)
```