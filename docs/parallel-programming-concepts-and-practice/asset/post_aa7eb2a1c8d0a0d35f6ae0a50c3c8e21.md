

Let us conclude what we have seen. OpenMP supports parallel reductions in order to allow for the concurrent and race condition-free accumulation of values by means of an associative and commutative binary operation. Nevertheless, the granularity of parallelization has to be chosen carefully. Otherwise we might even encounter performance degradation despite using more than one thread. As a rule of thumb we advise to first target the outer loops of an algorithm for coarse-grained parallelization. The considerable overhead of spawning and joining threads might render fine-grained schemes computationally intractable as demonstrated in our example. Note that the opposite is true for GPU parallelizations using the CUDA programming language as we will see in the next chapter.

## 6.4 SCHEDULING OF IMBALANCED LOOPS (INNER PRODUCTS)

All-pairs distance computation between objects in a test set and training set is similar to dense matrix matrix multiplication C = A . B of two matrices A and B. Sometimes one is interested in the inner product C = A . A^T of a single matrix A. The resulting product C is a symmetric and positive-definite matrix with non-negative eigenvalues. Matrices of this form are ubiquitous in natural science, e.g. moment of inertia tensors in classical mechanics, Gramian matrices in differential geometry, covariance matrices in stochastics, and construction of non-linear support vector machines and other spectral approaches (kernel machines, spectral clustering, etc.) in machine learning.

### LOAD IMBALANCE CAUSED BY SYMMETRY

You might argue that C = A . A^T is just a special case of C = A . B for B = A^T ; however, the resulting matrix C exhibits a symmetry in the entries C_ij since C^T = (A . A^T)^T = A . A^T = C. Hence, the indices of the expression C_ij can be swapped without changing its actual value. As a result, it is sufficient to compute only the contributions either below or above the diagonal for i <= j or i >= j, respectively. Unfortunately, this introduces a load imbalance issue during parallelization using a simple #pragma omp parallel for directive for the outer loop. Because of the triangular structure of C some threads have to compute more entries than others.

We have already discussed techniques in Section 4.3 and Section 4.4 which allow for the balancing of heavily skewed work distributions: static and dynamic schedules of for-loops. In detail, we have partitioned the set of m rows of the resulting matrix C = A . A^T into batches of fixed chunk size 1 <= s <= ceil[m/p] and subsequently processed the [m/c] batches one after another using a fixed number of threads p. In the static case a predetermined number of batches is assigned to each of the p threads. Note that the static case c = 1 is referred to as cyclic and the special case c = ceil[m/p] as block distribution. In contrast, dynamic scheduling consecutively chooses the next idling thread for an unprocessed batch.

The actual implementation of the corresponding static or dynamic block-cyclic distribution scheme can be cumbersome and error-prone since (i) might not be a multiple of p in general, and (ii) the need for a global mutex or atomic variable in case of dynamic scheduling. As a result, you end up with nested loops using non-trivial indexing (see Listing 4.16) which heavily decreases code readability.

The good news is that OpenMP features out-of-the-box support for static and dynamic block-cyclic distributions and a further scheduling mode called "guided." Moreover, you can choose an automatic schedule "auto" or the schedule of the runtime environment "runtime." The scheduling modes can be briefly summarized as follows:

- static: All iterations are divided into roughly m/c many chunks each performing c sequential iterations of the overall m indices. Those batches of chunk size c are then distributed to the threads of the team in a round-robin fashion (block-cyclic distribution). If a thread has completed the computation of its assigned chunks, it will be idling until the remaining threads finish their work. The chunk size c defaults to c ≈ m/p if not defined (pure block distribution).

- dynamic: All iterations are again divided into equally sized chunks and distributed one by another to the executing threads as soon as they are a thread waiting for work. Therefore, idling can only occur when every thread is executing its last batch. The chunk size defaults to 1 if not specified (pure cyclic distribution).

- guided: All iterations are divided into chunks of decreasing size (up to the minimal size of a user-defined chunk size) and the batches are dispatched one by another like in the dynamic schedule. If the chunk size is not specified, it defaults to m/p.

- auto: The scheduling decision for one of the above modes is made by the compiler and/or the runtime system.

- runtime: The scheduling decision for one of the above kinds is determined by the runtime system according to the environment variable OMP_SCHEDULE.

The static and dynamic schedules are usually sufficient for everyday use. The guided mode is infrequently used in applications with heavily skewed work distributions. The last two modes somehow defeat the purpose of explicitly specifying the work distribution pattern since we lose the control to either the operating system or a third party that sets the environment variables. Hence, we concentrate on the first two schedules in our examples. The syntax of a scheduled loop in OpenMP is as easy as

```
#pragma omp for schedule(mode,chunk_size)
```

where mode is one of the aforementioned options and chunk_size controls the batch size c.

### IMPLEMENTATION OF INNER PRODUCT COMPUTATION

Let us start coding. Listing 6.8 shows the initial code fragment consisting of the header portion and a function for the computation of the inner product.

```
#include <iostream> // std::cout
#include <vector> // std::vector

// hpc.helpers contains the TIMERSTART and TIMERSTOP macros
#include "../include/hpc.helpers.hpp"

// binary.10 contains the load_binary function to load
// and store binary data from and to a file
#include "../include/binary.10.hpp"

// we will change this mode later
#define MODE static
template <typename value_t,
typename index_t>
void inner_product(value_t * data,
value_t * delta,
index_t num_entries,
index_t num_features,
bool parallel)
#pragma omp parallel for schedule(MODE) if(parallel)
for (index_t i = 0; i < num_entries; i++)
for (index_t j = 0; j < num_entries; j++) {
value_t accum = value_t(0);
for (index_t k = 0; k < num_features; k++)
accum += data[i*num_features+k] *
data[j*num_features+k];
delta[i*num_entries+j] =
delta[j*num_entries+i] = accum;
}
```

### Listing 6.8: OpenMP Inner Product: initial code fragment.

For clarity, we have defined a placeholder MODE for the scheduling parameters in Line 11. The corresponding compiler directive in Line 21 issues the parallelization of the outer loop of the inner product computation. Again, we use the if(parallel) clause to switch between sequential and parallel execution. Note that the clause collapse(2) from the previous section cannot be applied here since the range of the inner loop over j now depends on the index i. The accumulation of the innermost loop over k computes the scalar product of the i-th and j-th rows of the input matrix stored in float* data. The remaining main function is shown in Listing 6.9.

```
int main(int argc, char* argv[]) {
// run parallelized when any command line argument given
const bool parallel = argc > 1;
std::cout << "running "
<< (parallel ? "in parallel" : "sequentially")
<< std::endl;
// the shape of the data matrix
const uint64_t num_features = 28*28;
const uint64_t num_entries = 60000;
TIMERSTART(alloc)
// memory for the data matrix and inner product matrix
std::vector<float> input(num_entries*num_features);
std::vector<float> delta(num_entries*num_entries);
TIMERSTOP(alloc)
TIMERSTART(read_data)
// get the images from disk
load_binary(input.data(), input.size(), "./data/X.bin");
TIMERSTOP(read_data)
```

