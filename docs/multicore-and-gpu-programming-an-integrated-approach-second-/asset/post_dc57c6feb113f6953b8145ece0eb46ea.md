
Of course in order for multiple threads to populate or read a partitioned message, we must have an MPI implementation that supports being called by multiple threads. As discussed in Section 5.19, we must have MPI_Init_thread return MPI_THREAD_SERIALIZED or merely MPI_THREAD_MULTIPLE. However, having this support available is not a prerequisite.

The partitioned communications API is based on MPI_Request objects and operates in a similar way to persistent communications: there is a creation phase, multiple send initiations and/or delivery checks, a completion phase, and a cleanup phase.

The sender creation phase is performed by calling the MPI_Psend_init function:

```
int MPI_Psend_init(void *buf,
int partnum,
MPI_Count count,
MPI_Datatype datatype,
int dest,
int tag,
MPI_Comm comm,
MPI_Info info,
MPI_Request *req)
// Address of data buffer (IN)
// Number of partitions. Must be
// a non-negative number (IN)
// Data items per partition (IN)
// "buf" elements datatype (IN)
// Destination proc. rank (IN)
// Message type label (IN)
// Communicator identifier (IN)
// Info handle (IN)
// Handle for comm. request
// Handle (IN/OUT)
```

The returned MPI_Request handle is used for identification processes in subsequent steps. The initialization has to be done by just one thread if multiple ones are going to be involved in setting the message contents.

Once a partition is ready to be sent, the corresponding thread can call MPI_Pready or one of the related functions:

```
int MPI_Pready(int partitionNum,
MPI_Request *req)
// Ready partition number (IN)
// Comm. request handle (IN/OUT)
//
// Equivalent to calling MPI_Pready in a loop
int MPI_Pready_range(int partlow,
int parthigh,
MPI_Request *req)
// Smallest ready partition
// number (IN)
// Largest ready partition
// number (IN)
// Comm. request handle (IN/OUT)
//
int MPI_Pready_list(int num,
int partsNo[],
MPI_Request *req)
// Size of partsNo array (IN)
// Array of partition numbers
// that are ready(IN)
// Comm. request handle (IN/OUT)
```

The actual sending is done by calling MPI_Start or MPI_Startall, as with persistent communications. The call to MPI_Start can be done as soon as MPI_Psend_init returns, or even after a bunch of partitions are declared ready.

As with persistent communications, the complete message transfer can be queried via MPI_Wait and/or MPI_Test.

On the receiving process, a partitioned communication is set up by calling MPI_Precv_init:

```
int MPI_Precv_init(void *buf, // Address of data buffer (IN)
int partnum, // Number of partitions. Must be
// non-negative)(IN)
MPI_Count count, // Number of items per partition (IN)
MPI_Datatype datatype, // "buf" elements datatype (IN)
int source, // Rank of source process. (IN)
int tag, // Message type label (IN)
MPI_Comm comm, // Communicator identifier (IN)
MPI_Info info, // Info handle (IN)
MPI_Request *req) // Comm. request handle (IN/OUT)
```

The message can start to be received once MPI_Start is called. Testing if a partition has been delivered is the purpose of the non-blocking MPI_Parrived function:

```
int MPI_Parrived(MPI_Request *req, // Comm. request handle (IN/OUT)
int *partnum, // Partition to be tested (IN)
int *flag) // Set to true/false to indicate
// delivery status (IN/OUT)
```

Again a communication is completed when MPI_Wait is invoked or MPI_Test returns true.

The cleanup for both the sender and receiver processes is a matter of calling MPI_Request_free (see Section 5.12).

An example of the sequence of function calls involved is shown in Fig. 5.13.

## 5.15 Communicating objects

MPI communication functions cater for the communication of arrays of primitive data types via their second parameter. However, it is frequently desirable to be able to communicate structures or objects. One can of course break up the structures that need to be communicated into individual elements or arrays of elements and then proceed to perform a series of send operations. This is a viable but costly and counterproductive approach. From a software engineering perspective, breaking data encapsulation, among other things, complicates the code and thus it does not constitute a recommended solution.

From a cost perspective, it is well known that multiple communication operations result in a higher overall communication cost than it would have been if one operation was used to carry the same amount of data. The culprit lies in what is sometimes referred to as the startup latency or just latency. This more or less fixed cost incorporates the activation of multiple OS layers, the network interface, etc. So, while the actual over-the-wire times may be identical, the accumulation of the extra latencies penalizes this approach.

![](img/3bb2d26f75394d1c5a3c31f11b290faf_311_0.png)

FIGURE 5.13 Example of partitioned communication sequences for the sender and receiver processes. The numbers of threads on the two sides do not have to match.

A quick hack could be something like this:

```
const int N = ...;
typedef struct Point
{
    int x;
    int y;
    int color;
};
Point Image[N];
...
MPI_Send(image, N*sizeof(Point), MPI_BYTE, dest, tag, MPI_COMM_WORLD);
```

But this solution would not work all the time. It is a viable option only if the execution platform is homogeneous, i.e., all the machines use the same data representation. This requirement extends to the compiler optimizations used to compile the executables, in case an MPMD approach is employed. The reason is the alignment of structures in memory which may change based on the optimization level, as extra padding may be used.

![](img/3bb2d26f75394d1c5a3c31f11b290faf_312_0.png)

FIGURE 5.14 Two possible memory layouts for the array of structures shown on the left: one for a 32-bit architecture (where type long int is 4 bytes long) and one for a 64-bit architecture (where type long int is 8 bytes long). By default, the GNU C compiler uses padding to ensure that all access to memory is aligned at 4-byte boundaries, for x86 binaries.

MPI provides two mechanisms that can be used to communicate structures between heterogeneous machines:

- creating MPI derived datatypes,
- packing/unpacking data.

Both are preferable to the hack presented above, in that they ensure the validity of the program even if it was to run on a different platform. Anticipating change is always a prudent thing to do.

### 5.15.1 Derived datatypes

Fig. 5.14 displays the memory layouts of the same data structure when used in a 32-bit and a 64-bit program. There are differences in the size of the individual data members of the structure and naturally their relative location in regard to the beginning of the structure (different offsets). Consequently, if MPI were to be able to transfer and translate an instance of a structure from one machine to another, it would need all the information listed below:

- The number and types of all the data members/fields.
- The relative offset of the fields from the beginning of the structure (where to deposit data).
- The total memory occupied by a structure, including any padding necessary to align it to specific boundaries. This is needed so that arrays of structures can be communicated.

MPI provides a variety of functions for creating “derived” or general datatypes. A general datatype is an opaque object that is capable of describing all the above information. Once a derived datatype is defined, a reference to this object can be used in any communication function that requires a datatype specification parameter.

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

As an example for the use of MPI_Type_vector, we will consider the problem of dense matrix to matrix multiplication, i.e., multiplying a K x M matrix A by an M x L matrix B. A parallel solution can be easily designed by applying the geometric data decomposition paradigm (see Section 2.3.3). Among the variety of ways we can partition the data, in this example we will use a 2D decomposition of the result matrix
