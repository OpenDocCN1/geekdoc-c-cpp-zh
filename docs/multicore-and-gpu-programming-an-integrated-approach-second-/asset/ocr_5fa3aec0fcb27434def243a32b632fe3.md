```
int MPI_Group_union(MPI_Group group1,
 MPI_Group group2,
 MPI_Group *newgrp) // Address for storing new
 // group (OUT)
```

+   From the intersection of two groups. The syntax of the MPI_Group_intersection function is the same as that of the MPI_Group_union one.

+   From the difference of two groups. The syntax of the MPI_Group_difference function is the same as that of the MPI_Group_union one.

As an example for the use of these functions, the program in Listing 5.23 separates the odd and even ranked processes into two groups. The program illustrates the use of two more accessor functions: MPI_Group_size, which returns the size of a group, and MPI_Group_rank, which returns the group rank of the calling process or MPI_UNDEFINED if the process does not belong to the group. Their syntax is identical to the communicator-related ones:

```
int MPI_Group_size(MPI_Group group, // Group structure (IN)
 int *size) // Address to store size (OUT)
```

```
int MPI_Group_rank(MPI_Group group, // Group structure (IN)
 int *rank) // Address to store rank
 // or MPI_UNDEFINED (OUT)
```

Listing 5.23: A program that splits the processes into two groups, one for the even-ranked and one for the odd-ranked.

```
// File : groupExample.cpp
...
int num, i, rank;
MPI_Group all, odd, even;
MPI_Init(&argc, &argv);
// copy all the processes in group "all"
MPI_Comm_group (MPI_COMM_WORLD, &all);
MPI_Comm_size (MPI_COMM_WORLD, &num);
MPI_Comm_rank (MPI_COMM_WORLD, &rank);
int grpN = 0; // group N (number)
int ranks[num / 2];
for (i = 0; i < num; i += 2)
 ranks[grpN++] = i;
// extract from "all" only the odd ones
MPI_Group_excl (all, grpN, ranks, &odd);
// subtract odd group from all to get the even ones
MPI_Group_difference (all, odd, &even);
// print group sizes
```