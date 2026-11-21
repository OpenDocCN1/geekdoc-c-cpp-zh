
```cpp
// Generates a random tree by reusing the existing nodes of a Network.
// Parameters are identical to the GenerateRandomTree method.
void ReuseRandomTree(
    bool ImageOrQuery,
    float min_p,
    float max_p,
    float min_l,
    float max_l,
    float min_e,
    float max_e,
    bool full_tree = false,
    bool all_free = false);
```

## G.1.2 Class Network: query processing

The term "query processing" refers to a scenario where the communication costs are independent from the workload that is to be partitioned. In other words, we have a = c = 0 in Eqs. (11.7) and (11.8). The following methods assume the use of 1-port communications and a single-installment load distribution, but they can solve the problem for arbitrary trees of Node instances.

```cpp
// Uses a greedy algorithm to find the best subset from the available nodes, that can process a workload. The algorithm adds nodes one-by-one, as long as the execution time decreases.
void GreedyQuery(
    Network &, // Reference to the best performing
    long l, // subset of nodes (OUT)
    double b, // Workload
    double d); // Comm. model parameters

// Similar to GreedyQuery, with the exception that the algorithm starts from the complete machine and attempts to remove leaf nodes one-by-one, as long as the execution time decreases.
void GreedyQueryRev(
    Network &, // Reference to the best performing
    long l, // subset of nodes (OUT)
    double b, // Workload
    double d); // Comm. model parameters

// Implements an exhaustive algorithm for finding the optimum node subset. It can be very time-consuming
void OptimumQuery(
    Network &, // Reference to the optimum performing
    long l, // subset of nodes (OUT)
    double b, // Workload
    double d); // Comm. model parameters
```

```cpp
// Determines the execution time for a load that has been partitioned already, not necessarily using DLT
double SimulateQuery(
    double b, // Comm. model parameters
    double d, // Comm. model parameters
    bool output = 1); // By default results are also dumped to standard output

// Applies the DLT formulas for calculating the optimum assignment to a given set of nodes. Calculated parts are stored in the "part" field of each Node structure
void SolveQuery(long L, // Workload
    double b, // Comm. model parameters
    double d, // Comm. model parameters
    bool plain = 0); // Should be set to 0 or omitted

// Similar to the GreedyQuery method, but specifically addressing homogeneous parallel platforms, p_i=p, l_i=l
void UniformQuery(
    Network &&, // Reference to the best performing subset of nodes (OUT)
    long L, // Workload
    double b, // Comm. model parameters
    double d); //
```

## G.1.3 Class Network: image processing

The term “image processing” refers to a scenario where the communication costs are linearly dependent on the workload that is to be partitioned. In other words, we have b = d = 0 in Eqs. (11.7) and (11.8). Additionally, it is assumed that the communication media are uniform, i.e., l_i ≡ l, at least as far as the children of each individual node are concerned.

The following methods assume the use of 1-port communications and a single installment load distribution, but they can solve the problem for arbitrary trees of Node instances.

```cpp
// Uses a greedy algorithm to find the best subset from the available nodes, that can process a workload. The algorithm adds nodes one-by-one, as long as the execution time decreases.
void GreedyImage(Network &&, // Reference to the best performing subset of nodes (OUT)
    long L, // Workload
    double a, // Comm. model parameters
    double c); //

// Uses a greedy algorithm to find the best subset from the available nodes, that can process a workload. The algorithm starts from the complete machine and attempts to remove leaf nodes one-by-one, as long as the execution time decreases.
void GreedyImageRev(
    Network &&, // Reference to the best performing subset of nodes (OUT)
    long L, // Workload
    double a, // Comm. model parameters
    double c);

// Implements an exhaustive algorithm for finding the optimum node subset. It can be very time-consuming
void OptimImage(
    Network &&, // Reference to the optimum performing subset of nodes (OUT)
    long L, // Workload
    double a, // Comm. model parameters
    double c);

// Determines the execution time for a load that has been partitioned already, not necessarily using DLT
double SimulateImage(
    double a, // Comm. model parameters
    double c,
    bool output = 1); // By default results are also dumped to standard output

// Applies the DLT formulas for calculating the optimum assignment to a given set of nodes. Calculated parts are stored in the "part" field of each Node structure
void SolveImage(
    long L, // Workload
    double a, // Comm. model parameters
    double c,
    bool plain = 0); // Should be set to 0 or omitted

void UniformQueryGreedy(
    Network &&, // Reference to the best performing subset of nodes (OUT)
    long L, // Workload
    double b, // Comm. model parameters
    double d); //

// Similar to the GreedyImage method, but specifically addressing homogeneous parallel platforms, p_i=p, l_i=l
void UniformImageGreedy(
    Network &&, // Reference to the best performing subset of nodes (OUT)
    long L, // Workload
    double a, // Comm. model parameters
    double c);
```

## G.1.4 Class Network: image registration

In this case, which is also known as image query, the distribution cost depends on the workload, but the collection cost does not. The following methods cover almost all possible communication setups, but they can solve the problem for single-level node trees only. By default, all methods assume single-installment distribution, using 1-port communications and block-type computation. The naming convention used for methods covering other scenarios is to add one or more of the following extensions:

- NInst: using \( M \ge 2 \) installments,
- NPort: N-port communication,
- ST: stream-type computation.

A major difference of the following methods compared to the ones listed in Sections G.1.2 and G.1.3 is that they can cater for multiple executions, where the workload is distributed during the first execution, and possibly rebalanced during subsequent ones. The key idea is that each time a new image is to be compared against a pool of images, the latter do not have to be communicated again to the compute nodes. The term used here is “embedding,” i.e., making the previously used images a part of the local/resident workload. The resident load is represented by the \( e_i \) parameter of the Node objects (field e0).

```cpp
// Makes workload L, part of the resident load
void ImageQueryEmbed(long L);
// Makes workload L that was distributed over M installments. part of the resident load
void ImageQueryEmbed_NInst(
    long L, // Workload
    int N); // Number of installments
// Estimates and returns the execution time, for arbitrarily partitioned loads
double SimulateImageQuery_Nport(
    long L, // Workload
    long b, // Comm. model parameters
    double d,
    bool isstream = false); // Set to true for stream-type computation
// Estimates and returns the execution time, for arbitrarily partitioned loads
double SimulateImageQuery_ST(
    long L, // Workload
    long b, // Comm. model parameters
    double d);
// Estimates and returns the execution time, for arbitrarily partitioned loads
double SimulateImageQuery(
    long L,      // Workload
    long b,      // Comm. model parameters
    double d);   //

// Solves the partitioning problem. for multiple installments and N-port. Returns the execution time.
double SolveImageQuery_Minst_WPort(
    long L,      // Workload
    long b,      // Comm. model parameters
    double d,    //
    int m);      // Number of installments

// Solves the partitioning problem for multiple installments optimally, and returns the execution time. Distribution and collection sequences are found via exhaustive search. L and b parameters may be modified in the case of stream-type computation for proper timing. Works for single installment as well.
double SolveImageQuery_Minst_Optimum(
    long &L,     // Workload (IN/OUT)
    long &b,     // Comm. model parameters (IN/OUT)
    double d,    //
    int m,       // Number of installments
    bool blocktype = true, // Selects between block and stream type
    double *worstp = NULL); // Execution time of worst possible sequences. Just for comparison (OUT)

// Solves the partitioning problem for multiple installments returns the execution time. Distribution and collection sequences are heuristically found. L and b may be modified for timing purposes, if the nodes hold no resident load
double SolveImageQuery_Minst_ST(
    long &L,     // Workload (IN/OUT)
    long &b,     // Comm. model parameters (IN/OUT)
    double d,    //
    int m);      // Number of installments

// Solves the partitioning problem for multiple installments and returns the execution time. Distribution and collection sequences are heuristically found.
double SolveImageQuery_Minst(
    long L,      // Workload
    long b,      // Comm. model parameters
    double d,    //
    int m);      // Number of installments

// Solves the partitioning problem for a single installment, stream-type computation, and returns the execution time.
```
