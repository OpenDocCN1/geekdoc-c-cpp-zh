
![](img/3bb2d26f75394d1c5a3c31f11b290faf_946_0.png)

FIGURE 11.17 An illustration of the optimum N-port, single-installment, block-type computation, configuration for block-cipher encryption.

is insignificant relative to the massive I/O costs incurred, and for this reason it can be safely ignored.

As the I/O for both the distribution and collection phases is done in parallel, we can apply the analysis of Section 11.3.3.1 and Eqs. (11.12) and (11.13). The reasoning is that the bulk of the communications concerns I/O operations done in parallel, and thus, the sequence of events matches the one shown in Fig. 11.17. Adapting Eqs. (11.12) and (11.13) to our particular problem means setting the parameters as follows: \(a = 1, c = 1, l_i = L\). Also given that there is no master node as far as the I/O is concerned, so that node 0 in our setting is the equivalent of worker 1 in Eqs. (11.12) and (11.13), we can simplify them to

```
(11.12) \(\Rightarrow part_i = part_0 \frac{2 \cdot l + p_0}{2 \cdot l + p_i} \frac{p_0 e_0 - p_i e_i}{L(2 \cdot l + p_i)} \quad (11.47)\)
```

and

```
(11.13) \(\Rightarrow part_0 = \frac{1 + \sum_{j=0}^{N-1} \frac{p_j e_j - p_0 e_0}{L(2l + p_j)}}{(2 \cdot l + p_0) \sum_{j=0}^{N-1} \frac{1}{(2 \cdot l + p_j)}} - 1 \quad (11.48)\)
```

It should be noted that \(l\), as measured by the ping-pong process *on the same host*, corresponds essentially to a memory-to-memory copy. This is sufficient for our testing/benchmarking purposes, as the operating system disk cache typically ends up holding the entire input file. As a result, repeated tests with the same input only read from the main memory without needing to access a secondary memory device. Special management of the disk cache (e.g., clearing it prior to every single test) should be conducted if the “communication” parameters are supposed to reflect real-life scenarios.

The implementation of Eqs. (11.47) and (11.48) is given in Listing 11.10.

### Listing 11.10: Code implementing the DLT partitioning Eqs. (11.47) and (11.48).

```cpp
// File : AES_MPI_nodatacopy/partition.cpp
//
//********************************************************
// Returns the predicted execution time
// and the calculated parts in array part[]
double nPortPartition(double *p, double *e, long L, double l, double b, double d, double *part, int N)
{
// temporary arrays for speeding up the calculation
double lacp[N];
double sumTerms[N];

lacp[0]=1.0/p[0];
for(int i=1;i<N;i++)
lacp[i] = 1.0/(1+2*p[i]);

// sumTerms[0] is not utilized
for(int i=1;i<N;i++)
sumTerms[i] = (p[i]*e[0] - p[1]*e[i-1]*(b+d)) * lacp[i] / L;

// calculate the nominator and denominator for finding part_0
double nomin=1, denom=0;
for(int i=1;i<N;i++)
{
nomin += sumTerms[i];
denom += lacp[i];
}
denom*=p[0];
denom+=4;
part[0] = nomin/denom;

// calculate the other parts now
for(int i=1;i<N;i++)
part[i] = part[0] * p[0]*lacp[i] + sumTerms[i];

// sanity check - always a good idea!
double sum=0;
for(int i=0;i<N;i++)
sum += part[i];
assert(fabs(sum - 1.)<0.001);

// return the exec time
return 1*(2*part[0] + b+d) + p[0]*(part[0]*L+e[0]);
}
//********************************************************
// returns the assigned load in array assign[], that are multiples
// of quantum (assuming L is also a multiple of quantum)
void quantize(double *part, long L, int quantum, int &k, long *assign[])
{
int totAssigned=0;
for(int i=1;i<N;++i)
{
    // truncate the parts assigned to all workers but node 0
    assign[i] = ((long)floor(part[i]*1.0/quantum))*quantum;
    totAssigned += assign[i]; //accumulate
}
// node 0 gets everything else
assign[0] = L - totAssigned;
}
```

The function `nPortPartition()` is called by node 0 (it would be superficial to call it the master node), followed by a call to function `quantize()` so that the parts to be assigned are integer multiples of the load "quantum", which in our case is a 16-byte-long block (AES processes data in 16-byte blocks).

Before the optimum partitioning can be calculated, node 0 collects from every other node their respective `p` and `e` parameters. In our code, these parameters are hardcoded in the source code targeting the different types of nodes: There are two dedicated source code files, for GPU and CPU nodes, respectively. Of course, there are many alternatives to having fixed, a priori determined computing parameters:

- `p` and `e` can be derived on-line by, e.g., having each node calculate them based on the outcome of processing a small part of the data.
- Interpolation or extrapolation could be used to estimate `p` and `e` based on the parameters of a prototypical node. For example, if `p10 SM = 1` for a GPU having 10 SMs, another GPU of the same architecture (e.g., Turing) and clock frequency, with 20 SMs, could be estimated as having `p20 SM = 0.5` (i.e., twice as fast).
- A database could be used to hold the past performance of each node and use these figures to estimate `p` and `e`.

The `quantize()` function on lines 47-58 truncates the load assigned to all worker nodes indexed between 1 and `N - 1`, leaving the rest of the load to be assigned to node 0, assuming that node 0 is a GPU. This is not the optimum procedure for this task. More elaborate algorithms are described in [16] and implemented in DLTlib. A large portion of the source code is shared with the project of Section 6.15.2. The only difference, apart from the addition of the partitioning functions described above, is the main function structure as shown in Listing 11.11.

### Listing 11.11: Main module holding the logic to be executed by GPU nodes.

```cpp
// File : AES_MPI_nodatacopy/main.cpp
// Assumes that the encryption will take place on GPU nodes
...
#include "rijndael.h"
#include "partition.cpp"
...
using namespace std;
#define TAG_MODEL 0
#define TAG_WORK 1

const double modelParams[]={9.1330538834295e-10, 273919466.799488};
// p_i and e ...
const double [] = 9.8993099309931e-11;// speed for a single transfer
const double [] = -51230.9967752103;
const double [] = -51230.9967752103;
static const int keybits = 256;

//****************************
/* main (int argc, char *argv[])
{
int rank;
unsigned char *iobuf;

int lSize = 0;
FILE *f;

int comm_size = 0;
MPI_Status status;
MPI_Init (&argc, &argv);
MPI_Comm_rank (MPI_COMM_WORLD, &rank);
MPI_Comm_size (MPI_COMM_WORLD, &comm_size);
MPI_Request req;
MPI_Status stat;

if (argc < 4)
{
if (rank == 0)
fprintf (stderr, "Usage : %s inputfile outputfile threadsPerBlock\n", argv[0]);

exit (1);
}

//encryption key
unsigned char key[32] = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12,
13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27,
28, 29, 30, 31, 32 };
u32 rk[RKLENGTH(keybits)];
rijndaelSetupEncrypt (rk, key, keybits);

// mode 0 is reserved for the GPU
if (rank == 0)
{
if ((f = fopen (argv[1], "r")) == NULL)
{
fprintf (stderr, "Can't open %s\n", argv[1]);
exit (EXIT_FAILURE);
}
}

fseek (f, 0, SEEK_END);
lSize = ftell (f);
rewind (f);

// allocate the arrays needed for calculating the partitioning
double *pnew = new double[comm_size];
double *e=new double[comm_size];
double *part=new double[comm_size];
long *assignment = new long[comm_size];
long *offset = new long[comm_size];
long *inLenPairs = new long[comm_size*2];
MPI_Request *rq = new MPI_Request[comm_size];

// get the characteristics of each node
p[0] = modelParams[0];
e[0] = modelParams[1];
double temp[2];
for(int i=1;i<comm_size;i++)
{
    MPI_Recv (temp, 2, MPI_DOUBLE, MPI_ANY_SOURCE, TAG_MODEL,
    MPI_COMM_WORLD, &stat);
    int idx = stat.MPI_SOURCE;
    p[idx] = temp[0];
    e[idx] = temp[1];
}

// calculate the assignment. Communication speed is divided
between the N-1 workers
double predtime = nPortPartition(p, e, lSize, l*(comm_size-1),
b, d, part, comm_size);
quantize(part, lSize, 16, comm_size, assignment);

// calculate the start_offset, length of the assignment parts
long pos = 0;
for(int i=0;i<comm_size;i++)
{
    inLenPairs[2*i] = pos;
    inLenPairs[2*i+1] = assignment[i];
    pos +=assignment[i];
}

// communicate the assigned plaintext start_off, length pairs
for(int i=1;i<comm_size;i++)
MPI_Isend (&inLenPairs[i*2], 2, MPI_LONG, i, TAG_WORK,
MPI_COMM_WORLD, &req);

iobuf = new unsigned char[assignment[0]];
assert (iobuf != NULL);
fread (iobuf, 1, assignment[0], f);
fclose (f);

// process part0 of the input on the GPU
```
