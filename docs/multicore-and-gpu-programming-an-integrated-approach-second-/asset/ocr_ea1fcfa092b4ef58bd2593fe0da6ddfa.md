```
```
printf ("Process %i with local rank %i received %s\n", rank, <-
localRank, mess);
// free up memory
MPI_Group_free (&all);
MPI_Group_free (&odd);
MPI_Group_free (&even);
. . .
```
```

The groups that are created on lines 21 and 23 are used to create two intracommunicators on lines 25 and 26. These communicators are valid only in the processes that are their members, and that is why their deallocation is inside the if-else structure of lines 30-44. The deallocation takes place via the MPI_Comm_free function (lines 35 and 43), but the actual cleaning up of the memory takes place only after all pending communications are completed. In contrast, the deallocation of the groups takes place in all the nodes (lines 49-51).

The approach used in Listing 5.24 is the most generic in the sense that very complex criteria can be used to separate the processes into groups and communicators. In the case of simple rules, a shorter path to follow is to use MPI_Comm_split. With this function we can transform Listing 5.24 into the following:

# Listing 5.25: A program that splits MPI_COMM_WORLD into two intracommunicators based on whether their rank is even or odd. Broadcasting is performed within each of the two communicators.

```
```
// File : commExampleSplit.cpp

int num, i, rank, localRank;
char mess[11];

MPI_Init (&argc, &argv);
MPI_Comm_size (MPI_COMM_WORLD, &num);
MPI_Comm_rank (MPI_COMM_WORLD, &rank);

MPI_Comm_split(MPI_COMM_WORLD, rank%2, rank/2, &newComm);

if (rank == 0) // root of even group
    strep (mess, "EVEN GROUP");
else if(rank == 1) // root of odd group
    strep (mess, "ODD GROUP");

MPI_Bcast (mess, 11, MPI_CHAR, 0, newComm);
MPI_Comm_rank (newComm, &localRank);
MPI_Comm_free(&newComm); // free communicator in processes where<-
it is valid

printf ("Process %i with local rank %i received %s\n", rank, <-
localRank, mess);
. . .
```
```