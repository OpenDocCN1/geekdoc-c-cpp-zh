![](bbox=[0.28, 0.11, 0.71, 0.33])

FIGURE 9.11 Performance of the Jacobi parallelization with blocking and nonblocking communications on a system with 64 cores. Matrix dimensions are 4096 x 4096 and error threshold is 0.1.

# 9.7 DERIVED DATATYPES (MATRIX MULTIPLICATION WITH SUBMATRIX SCATTERING)

As we have seen in the previous sections, all communication routines (both point-to-point and collective) have arguments of the class MPI::Datatype to specify the type of the data. Up to now we have always used predefined MPI types such as MPI::INT or MPI::FLOAT, which allows us to send data of the same type that are contiguous in memory.

However, what happens if we want to send data that are noncontiguous in memory? Should we create one message for each contiguous block (with the performance drawback of sending several small messages)? What happens in the case that we want to send data of a different type? Using the predefined datatypes as building blocks, MPI allows programmers to define their own derived types using a series of MPI methods.

There are three kinds of derived datatypes in MPI. The methods are part of any class that extends MPI::Datatype:

+   - MPI::Datatype Create_contiguous(int count). It creates a new datatype defined as count contiguous elements of another existing type.
+   - MPI::Datatype Create_vector(int count, int blocklength, int stride). It can be used to reference equally-spaced, fixed-sized blocks of data. Each block is simply a concatenation of blocklength elements of the old datatype and the spacing stride between blocks is a multiple of the extent of the old datatype to skip. The number of blocks in the datatype is specified by count.
+   - MPI::Datatype Create_struct(int count, const int array_of_blocklengths[], const MPI::Aint array_of_displacements[],