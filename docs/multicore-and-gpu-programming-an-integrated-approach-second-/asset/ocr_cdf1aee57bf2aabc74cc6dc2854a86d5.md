```
void apply_changes(int *pic, int rows, int cols,
 PartStrc *changes, int numChanges)
{
 int i;
 for(i=0;i<numChanges;i++)
 pic[changes[i].y * cols + changes[i].x] = -1;
}
```

Parallelizing the sequential program comes down to figuring out how to partition
the problem's data. These can be partitioned space-wise or particle-wise. In the for-
mer approach, each MPI process is responsible for a disjoint part of the 2D grid and
whatever lies within it. The decomposition can be made in a regular and homoge-
neous way (i.e., all processes take an equal share of the rows13 of the grid) if the
participating nodes are homogeneous, but it is complicated by the need to exert special
care on the particles “living” on boundary rows, e.g., right on the edge of the
grid’s division lines.

The alternative of splitting the particles produces a smaller challenge. In the case
of a homogenous platform, the particles can be evenly split among the available
processes:

```
// File : dla_mpi.c
int rank, num;
MPI_Init(&argc, &argv);
MPI_Comm_rank (MPI_COMM_WORLD, &rank);
MPI_Comm_size (MPI_COMM_WORLD, &num);
...
int particlesPerNode = particles / num;
if (rank == num - 1) // assign remaining particles in
// case they cannot be split evenly
particlesPerNode = particles - particlesPerNode * (num - 1);
```

Still, the processes have to maintain a copy of the state of the aggregate formation,
implicitly mandating a barrier at the end of each iteration. During this synchronization
phase, each process must communicate to all the others any changes it did
to the aggregate. Using point-to-point communications in an N-process communicator
would require each process to execute 2(N − 1) individual send and receive operations
for a grand total of 2N2 − N operations per iteration!

A faster solution is to use collective communications. Because the changes need
to propagate to all processes, a natural choice is the MPI_Allgather function, which
can be completed in ⌈log2(N)⌉ steps. The only complication is that the number of
changes is not the same in all processes, which prompts the use of the MPI_Allgath-
erv alternative. MPI_Allgatherv allows each process to contribute a different size
part to the collection being assembled and communicated.