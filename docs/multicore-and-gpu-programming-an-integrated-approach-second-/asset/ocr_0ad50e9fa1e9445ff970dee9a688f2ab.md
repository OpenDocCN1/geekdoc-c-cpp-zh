```
int rank, N;
MPI_Comm_rank (MPI_COMM_WORLD, &rank);
MPI_Comm_size (MPI_COMM_WORLD, &N);
MPI_Status status;
if (argc == 1)
{
    if (rank == 0)
    cerr << "Usage " << argv[0] << " filetoload\n";
    exit (1);
}
MPI_File f;
MPI_File_open (MPI_COMM_WORLD, argv[1], MPI_MODE_RDONLY, &
MPI_INFO_NULL, &f);
MPI_Datatype filetype;
int sizes = N * BLOCKSIZE, subsizes = BLOCKSIZE, starts = 0;
MPI_Type_create_subarray (1, &sizes, &subsizes, &starts, &
MPI_ORDER_C, MPI_INT, &filetype);
MPI_File_set_view (f, rank * BLOCKSIZE * sizeof (int), MPI_INT, &
filetype, "native", MPI_INFO_NULL); / * MPI_INT is the type
```

Lines 25-29 above constitute the first major difference with Listing 5.27. A derived datatype is created for establishing a filetype for opened file. The MPI_Type_create_subarray function is useful for extracting a portion of a multi-dimensional array. Its syntax is:

```
int MPI_Type_create_subarray(
    int ndims, // Number of array dimensions (IN)
    int sizes[], // Size of each dimension (IN)
    int subsizes[], // Number of elements to extract from each dimension (IN)
    int starts[], // Starting offsets in each dimension (IN)
    int order, // Array storage order (IN)
    MPI_Datatype oldtype, // Array storage datatype (IN)
    MPI_Datatype *newtype) // Address for storing the derived datatype (OUT)
)
```

This array storage order can be set to one of MPI_ORDER_C or MPI_ORDER_FORTRAN. This is significant only for 2D or higher dimensional arrays.

By creating a subarray type of BLOCKSIZE elements from a 1D array N times as big as that (line 27) and by setting the byte offset to start reading from the file to rank*BLOCKSIZE*sizeof(int) (line 29), each process is made to read a different block of data. Fig. 5.22 illustrates the resulting effect.

Although the amount of data each process will read can be computed a priori, in the remaining of the code we use type vector<int> object for having a dynamically grown data repository, as the data are read one block at a time.