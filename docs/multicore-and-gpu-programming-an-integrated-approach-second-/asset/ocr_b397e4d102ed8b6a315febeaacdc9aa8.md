Derived datatypes must be declared individually/locally in all the processes that will employ them.

Two of the most commonly used functions for creating derived datatypes are MPI_Type_vector and MPI_Type_create_struct. The first one comes handy for extracting blocks of data from single- or multi-dimensional arrays of a single datatype, in the form of a vector. The second one is the most generic available functions, allowing the use of blocks made of different datatypes. Their syntax is the following:

```
int MPI_Type_vector(int count, // Number of blocks
 int blocklength, // Size of each block (IN)
 int stride, // number of items (IN)
 // between the start of
 // successive blocks (IN)
 MPI_Datatype old_type, // MPI datatype of each
 // item (IN)
 MPI_Datatype *new_p) // Placeholder for the
 // derived datatype (OUT)
```

```
int MPI_Type_create_struct(int count, // Number of blocks
 // making up structure.
 // It is also the size
 // of the three array
 // parameters that
 // follow next. (IN)
 int blocklen[], // number of elements
 // per block (IN)
 MPI_Aint displ[], // Offset of each
 // block in bytes (IN)
 MPI_Datatype types[], // Type of elements
 // in each block (IN)
 MPI_Datatype *newt) // Address for storing
 // the derived type(OUT)
```

Each specification of a derived datatype must be followed by a call to the MPI_Type_commit function for having MPI store the specification internally. Once a datatype is committed, it can be used repeatedly in communication functions. MPI_Type_commit takes just a single parameter which is a reference to the MPI_Datatype object:

```
int MPI_Type_commit(MPI_Datatype *datatype) // Reference to derived
 // datatype. (IN)
```

As an example for the use of MPI_type_vector, we will consider the problem of dense matrix to matrix multiplication, i.e., multiplying a K x M matrix A by an M x L matrix B. A parallel solution can be easily designed by applying the geometric data decomposition paradigm (see Section 2.3.3). Among the variety of ways we can partition the data, in this example we will use a 2D decomposition of the result matrix