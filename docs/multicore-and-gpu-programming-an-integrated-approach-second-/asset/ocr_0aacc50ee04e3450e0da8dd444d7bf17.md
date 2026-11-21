# G.1.4 Class Network: image registration

In this case, which is also known as image query, the distribution cost depends on the workload, but the collection cost does not. The following methods cover almost all possible communication setups, but they can solve the problem for single-level node trees only. By default, all methods assume single-installment distribution, using 1-port communications and block-type computation. The naming convention used for methods covering other scenarios is to add one or more of the following extensions:

+   - NInst: using \( M \ge 2 \) installments,
+   - NPort: N-port communication,
+   - ST: stream-type computation.

A major difference of the following methods compared to the ones listed in Sections G.1.2 and G.1.3 is that they can cater for multiple executions, where the workload is distributed during the first execution, and possibly rebalanced during subsequent ones. The key idea is that each time a new image is to be compared against a pool of images, the latter do not have to be communicated again to the compute nodes. The term used here is “embedding,” i.e., making the previously used images a part of the local/resident workload. The resident load is represented by the \( e_i \) parameter of the Node objects (field e0).

```
// Makes workload L, part of the resident load
void ImageQueryEmbed(long L);
// Makes workload L that was distributed over M installments . part
// of the resident load
void ImageQueryEmbed_NInst(
    long L, // Workload
    int N); // Number of installments
// Estimates and returns the execution time, for arbitrarily
// partitioned loads
double SimulateImageQuery_Nport(
    long L, // Workload
    long b, // Comm. model parameters
    double d,
    bool isstream = false); // Set to true for stream-type computation
// Estimates and returns the execution time, for arbitrarily
// partitioned loads
double SimulateImageQuery_ST(
    long L, // Workload
    long b, // Comm. model parameters
    double d);
// Estimates and returns the execution time, for arbitrarily
// partitioned loads
double SimulateImageQuery(
```