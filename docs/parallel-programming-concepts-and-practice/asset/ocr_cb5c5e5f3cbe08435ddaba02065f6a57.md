| thread 0 | thread 1 | ... | thread p - 1 |
|---|---|---|---|
| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | ... | m - 4m - 3m - 2m - n - 1 |

FIGURE 4.3 An example of a static block distribution assigning c = 4 consecutive tasks to each of the p threads in order to concurrently process p · c = m overall tasks.

the chunk size as c = ⌈m/p⌉. The latter can be written using exclusively integer arithmetic in terms of the following closed expression for safe integer division:

SDIV(x, y) = ⌈(x + y - 1) / y⌉ ≥ x / y for all x, y ∈ ℝ⁺ . (4.3)

The SDIV macro is defined in the hpc.helper.hpp header file. At this point we can choose different assignment strategies to distribute c rows of the matrix A to a thread. An obvious choice is to compute c consecutive rows within a single thread. This pattern is called static block distribution of threads with a chunk size of c = m / 4.

Before we start coding let us briefly discuss the arguments that have to be passed to the threads. Obviously, we should pass the matrix A, and the vectors x and b with their corresponding shape. Furthermore, we have to pass the thread identifier id. The chunk size c, as well as the first and last task identifier of a corresponding chunk, can be computed on-the-fly as a function of the thread identifier id, the overall thread count p, and the shape of the matrix m × n within each thread. Nevertheless, the complete list of arguments A, x, b, m, n, p and id is agonizingly long, resulting in barely readable code. Notably, the thread identifier id is the only argument that has to be passed explicitly by value since it is different for each thread – the remaining arguments could be passed as references or accessed within a shared scope. The latter can be accomplished by declaring A, x, b, m, n, p globally which is unfavorable from a software engineering point of view. Alternatively, we can exploit the capturing mechanism of anonymous functions, so-called closures or lambdas, to pass references in an elegant way. As an example, let us declare a lambda expression add_one that increments a given value uint64_t v:

```
```cpp
auto add_one = [] (const uint64_t& v) { return v+1; };
```
```

The anonymous function add_one can be called within its scope of declaration like any other traditional function, e.g. auto two = add_one(1). It is worth mentioning that we cannot directly access variables or objects declared in the outer scope within the body of the lambda (in curly brackets), i.e., the following code fragment results in a compile-time error:

```
```cpp
uint64_t w = 1;
// ERROR: w is not declared within the body of add_w!
auto add_w = [] (const uint64_t& v) { return v*w; };
```
```

This issue can be resolved using the capturing mechanism of lambdas. We can specify a list of variables or objects within the leading angle brackets that are passed either by value (=) or by reference (&) to the closure.