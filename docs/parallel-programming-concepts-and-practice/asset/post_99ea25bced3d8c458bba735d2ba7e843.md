
executed on the master thread, as well as on a spawned thread, at any time. We only get the guarantee that the task is executed asynchronously. This does not imply that it is executed at all. Mathematically speaking, we can only rely on the fact that two or more issued tasks are commutative in their execution order (if executed at all). Fortunately, we can change this behavior by explicitly specifying one of the two possible launch policies:

- std::launch::async spawns a thread and immediately executes the task.
- std::launch::deferred executes the task in a lazy evaluation fashion on the calling (same) thread at the first time the future is accessed with get().

The latter might become handy if we want to delegate some tasks for computation without prior knowledge which result is used first. This behavior is futile in a High Performance Computing environment where we want to concurrently exploit the full computational capabilities of all available CPU cores. Obviously, we should use the std::launch::async policy in this case. The policy can be passed as first argument in an overloaded variant of std::async:

```
auto future = std::async(std::launch::async, fibo, id);
```

In contrast, the following task could be delayed forever if we do not access the future via future.get(); since lazy evaluation is performed on request:

```
auto future = std::async(std::launch::deferred, fibo, id);
```

Even when using the std::launch::async policy which enforces the creation of new threads, we can still encounter serialization caused by implicit synchronization. In particular, the task is synchronized if the destructor of the future is called. This happens if we leave the scope of its declaration. Hence, the following code serializes the issued tasks:

```
for (uint64_t id = 0; id < num_threads; id++) {
    auto future = std::async(std::launch::async, fibo, id);
} // < here, the destructor of future is called
```

Note that the same is true for the following code fragment:

```
for (uint64_t id = 0; id < num_threads; id++)
    std::async(std::launch::async, fibo, id);
```

The only way to prevent this behavior is to store the futures outside of the for-loop body. As a result, the use of std::async is not advisable for methods without return value unless you intend to waste memory on storing future objects which exclusively yield void. Our Fibonacci example can be rewritten using the described techniques as follows:

```
1 #include <iostream> // std::cout
2 #include <cstdint> // uint64_t
3 #include <vector> // std::vector
4 #include <future> // std::async
5
6 // traditional signature of fibo without syntactic noise
7 uint64_t fibo(uint64_t n) {
8     uint64_t a_0 = 0;
9     uint64_t a_1 = 1;
10
11     for (uint64_t index = 0; index < n; index++) {
12         const uint64_t tmp = a_0; a_0 = a_1; a_1 += tmp;
13     }
14
15     return a_0;
16 }
17
18 int main(int argc, char *argv[]) {
19
20     const uint64_t num_threads = 32;
21     std::vector<std::future<uint64_t>> results;
22
23     // for each thread
24     for (uint64_t id = 0; id < num_threads; id++)
25         // directly emplace the future
26         results.emplace_back(
27             std::async(
28                 std::launch::async, fibo, id
29             )
30         );
31
32     // synchronization of spawned threads
33     for (auto& result: results)
34         std::cout << result.get() << std::endl;
35 }
```

## Listing 4.7: Passing return values using std::async.

You might have noticed that there is no need to provide storage for std::thread objects since they are completely hidden inside the implementation of std::async.

## 4.3 SCHEDULING BASED ON STATIC DISTRIBUTIONS (MATRIX VECTOR MULTIPLICATION)

In this section, you will learn how to statically schedule for-loops in cases where the amount of tasks is significantly higher than the number of available CPU cores. In particular, we investigate static block distributions, cyclic distributions, and block-cyclic distributions. Moreover, we discuss how to pass many arguments to a thread in an elegant way. This can be achieved by exploiting the capture mechanism of anonymous functions, so-called *lambdas*. The techniques are demonstrated with the help of dense matrix vector products (DMV), a common operation in linear algebra with manifold applications in informatics and natural science. Notably, DMV is a basic building block in neural networks, softmax regression, and discrete Markov chains. Examples from natural science include linear transformations of coordinate systems, propagation of finite dimensional approximation of quantum mechanical states, and modeling of linear systems in general.

Let \( A \in \mathbb{R}^{m \times n} \) be a real-valued matrix of shape \( m \times n \) and \( x \in \mathbb{R}^n \) be a vector in \( n \) dimensions; then \( A \) linearly maps \( x \) from an \( n \)-dimensional vector space to an \( m \)-dimensional vector space (i.e. parallel lines are mapped onto parallel lines). The entries of \( A \) will be denoted as \( A_{ij} \) where the index \( i \) enumerates the rows and \( j \) refers to its columns. The product \( b := A \cdot x \) can be written in coordinate form as follows:

The sum over \( j \) can be evaluated independently for each fixed index \( i \) resulting in overall \( m \cdot n \) additions. Hence, it is advisable to parallelize the matrix vector product over the \( \mathcal{O}(m) \) outer indices enumerated by \( i \). Another approach would parallelize the inner sum over \( j \) using a parallel reduction over \( \mathcal{O}(\log(m)) \) steps. The latter, however, involves non-trivial synchronization after each reduction step which would unnecessarily complicate this example.

### THE SEQUENTIAL PROGRAM

Let us first write down the sequential program. The matrix \( A \) and the vectors \( x \) and \( b \) are stored in linear memory. Here we choose a `std::vector` container for the storage of the values. Listing 4.8 shows the corresponding sequential source code:

```
1 #include <iostream>        // std::cout
2 #include <cstdint>         // uint64_t
3 #include <vector>          // std::vector
4 #include <thread>          // std::thread (not used yet)
5
6 #include "..//include/hpc_helpers.hpp" // custom timers
7
8 // initialize A as Lower triangular matrix
9 // simulating prefix summation and vector x
10 // with consecutive values (0, 1, 2, 3, ...)
11 template <
12   typename value_t,
13   typename index_t>
14 void init(
15   std::vector<value_t>& A,
16   std::vector<value_t>& x,
17   index_t m,
18   index_t n) {
19   for (index_t row = 0; row < m; row++)
20     for (index_t col = 0; col < n; col++)
21       A[row*n+col] = row == col ? 1 : 0;
22
23   for (index_t col = 0; col < n; col++)
24     x[col] = col;
25 }
26
27 // the sequential matrix vector product
28 template <
29   typename value_t,
30   typename index_t>
31 void sequentialMult(
32   std::vector<value_t>& A,
33   std::vector<value_t>& x,
34   std::vector<value_t>& b,
35   index_t m,
36   index_t n) {
37   for (index_t row = 0; row < m; row++) {
38     value_t accu = value_t(0);
39     for (index_t col = 0; col < n; col++)
40       accu += A[row*n+col]*x[col];
41     b[row] = accu;
42   }
43 }
44
45 int main(int argc, char* argv[]) {
46   const uint64_t n = 1000 << 15;
47   const uint64_t m = 1000 << 15;
48   TIMERSTART(overall)
49   std::vector<uint64_t> A(m*n);
50   std::vector<uint64_t> x(n);
51   std::vector<uint64_t> b(m);
52   TIMERSTOP(alloc)
53   TIMERSTART(init)
54   init(A, x, m, n);
55   TIMERSTOP(init)
56   TIMERSTART(mult)
57   sequentialMult(A, x, b, m, n);
58   TIMERSTOP(mult)
59   TIMERSTOP(overall)
60   // check if summation is correct
61   for (uint64_t index = 0; index < m; index++)
62     if (b[index] != index*(index+1)/2)
63       std::cout << "error at position "
64         << index << std::endl;
65 }
```

## Listing 4.8: Sequential matrix vector multiplication.

Let us discuss the source code. First, we include necessary headers from the standard library and a custom hpc_helpers.hpp header file for the convenient time measurement which is distributed with this book. The function template init in Line 11 fills the matrix A with ones below the diagonal and with zeros otherwise simulating prefix summation. The vector x = (0, 1, 2, ...) is initialized with ascending integers. Consequently, we expect the entries b_i of b = A · x to be the partial sums from zero to i. Second, the function template sequential_mult in Line 29 processes the actual matrix vector product by consecutively computing scalar products of the i-th row of A with the vector x. Third, we allocate the storage for the matrix A and the vectors x and b within the main function (see Line 55). Afterwards, we initialize them using init in Line 61 and finally execute the matrix vector product in Line 65. The program can be compiled on the command line with a call to

```
g++ -O2 -std=c++11 matrix_vector.cpp -o matrix_vector
```

and produces the following output when executed on a Xeon E5-2683 v4 CPU:

- # elapsed time (alloc): 2.74034s
- # elapsed time (init): 1.31006s
- # elapsed time (mult): 1.2569s
- # elapsed time (overall): 5.30746s

Both, the initialization phase and multiplication step, run equally long since they exhibit the same theoretical time complexity of O(m · n). The initial allocation (see Lines 55–57) seems to be quite expensive though. This can be explained by the default behavior of std::vector whose allocator initializes all entries by either calling their constructor or in case of plain old data types setting their default value. However, this is completely unnecessary in our case since we initialize the memory in init anyway. Unfortunately, there is no straightforward way to fix this issue unless you implement a custom allocator class which is way beyond the scope of this book. Alternatively, you could write a class template no_init_t<T> for plain old data types that wraps all operators but leaves the constructor empty as shown in Line 13 of Listing 4.9. Note that the no_init_t wrapper is part of the hpc_helpers.hpp header file and has to be compiled with enabled C++14 support.

```
#include <type_traits> // std::is_fundamental, ...

template<class T>
class no_init_t {
public:
  // check whether it is a fundamental numeric type
  static_assert(std::is_fundamental<T>::value &&
    std::is_arithmetic<T>::value,
    "must be a fundamental, numeric type");
  // do nothing
  constexpr no_init_t() noexcept { /* HERE WE DO NOTHING! */ }
  // convertible from a T
  constexpr no_init_t(T const v) noexcept: v_(v) {}
  // act as a T in all conversion contexts
  constexpr operator T () const noexcept { return v_; }
};
```
