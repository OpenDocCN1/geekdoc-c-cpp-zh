it is a program that is running with its own processor and memory, possibly on a distinct node in a distributed memory system:

# Listing 12.2: Program MPI_hello

```
program MPI_hello
use mpi, only: MPI_Init, MPI_Finalize
use mpi, only: MPI_Comm_rank, MPI_Comm.size, &
MPI_COMMWORLD
implicit none

integer :: me, npes, mpi_error

call MPI_Init (ierror=mpi.error)

call MPI_Comm_rank (comm=MPICOMMWORLD, rank=me, &
ierror=mpi.error)
call MPI_Comm.size (comm=MPICOMMWORLD, size=npes, &
ierror=mpi.error)
print *, 'hello, world'
- from PE', me, ', NPES =', npes

call MPI_Finalize (ierror=mpi.error)

end program MPI_hello
```

The mpi module specified in the use mpi statement is defined as part of the MPI-2 Standard. It defines named constants and function return types used within MPI. All versions of MPI are also required to have a FORTRAN 77-compatible include file called mpi.h, which defines the same values and types. MPI-2 also allows the mpi module to provide explicit interfaces for all of the MPI routines. This should always be used when possible to ensure that the compile-time checking is performed on argument lists. It also allows the use of keyword-value style actual arguments for clarity (see Rule 60). The examples shown here use such an implementation. If your version of MPI does not provide explicit interfaces, you will have to forego the use and benefits of these features in your program or write your own MPI module (see Rule 165).

The MPI_Init routine is called once at the beginning of the program, and MPI_Finalize is called once at the end of the program. These bracket the use of MPI.

To identify the number of MPI processes and allow each process to identify itself, the MPI_Comm.rank and MPI_Comm.size calls are used. The comm arguments refer to the MPI concept of 'communicators'. A communicator refers to either all of the processes, as the MPI-defined