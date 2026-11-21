```
int root, // in the buffer (IN)
MPI_Comm comm // Rank of source process (IN)
// Communicator (IN)
)
```

Equipped with MPI_Bcast, we can provide the same functionality as Listing 5.9, with the code shown in Listing 5.10.

# Listing 5.10: Broadcasting using the MPI_Bcast function.

```
// File: broadcast2.c
...
if (rank == 0) {
    double data;
    scanf("%lf", &data);
    MPI_Bcast(&data, 1, MPI_DOUBLE, 0, MPI_COMM_WORLD);
} else {
    double data;
    MPI_Bcast(&data, 1, MPI_DOUBLE, 0, MPI_COMM_WORLD);
    printf("Node #%i received %lf\n", rank, data);
}
```

Lines 6 and 9 in Listing 5.10 are identical, as this is a requirement for the use of MPI_Bcast. Having common or compatible parameters is actually a requirement for using any of the collective MPI operations.

MPI collective operations have distinct traits in comparison to regular point-to-point operations. These are:

+   Operations are not distinguished by a tag. They apply universally to all the nodes of a communicator. If multiple operations are used, they will be executed in the order they are called.

+   The calls must be identical for all participating processes, regardless if they are sources or sinks.

The parameters used must be identical, or at least “compatible.” Compatibility has a different meaning for input and output message-related parameters, depending on whether they are used in the source or the destination nodes. The typical rules, unless stated otherwise in the MPI documentation, are:

+   Input parameters, source nodes: The type and number of items (if arrays are used) must be identical.

+   Input parameters, destination nodes: These are ignored. If pointers are expected, a null reference can be used instead.

+   Output parameters, source nodes: These are ignored. If pointers are expected, a null reference can be used instead.

+   Output parameters, destination nodes: The type and number of items (if arrays are used) must be identical.

A deviation from the above may cause a call to fail (best case) or produce erroneous results (worst case).