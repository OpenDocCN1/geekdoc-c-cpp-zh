# 8.12 Correctness and optimization issues

The issues addressed in this section are not unique to OpenMP. In fact, they are generic concerns for all shared-memory parallel programs. They are especially relevant to OpenMP because in OpenMP the development process frequently starts from a sequential program, and not from a design specifically targeting parallel execution. These issues are thread safety and false-sharing.

# 8.12.1 Thread safety

A function or method (or even a block of code in general) is called thread-safe if it can be executed concurrently by several threads without any problems.

Thread-safe functions are also – mistakenly – called reentrant, although these are two different qualities. A reentrant function can be interrupted while being executed, and then safely called again (reentered) before the previous call or calls are complete. Reentrancy is a concept usually associated with operating system code (like interrupt handlers), and it does not deal with concurrency. A function can be thread-safe, reentrant, both, or neither of the two.

Although being reentrant does not make a function thread-safe, a reentrant function does a good job of isolating its inner workings from the outside world. This is a desirable feature for multi-threaded programs. Usually, making a function reentrant is a step towards making it thread-safe also.

Reentrant functions are all about being available to multiple threads. Thread-safe functions are all about safe access to shared data.

An analogy that allows us to capture the essence of these two properties is the baking recipe one: imagine that a function is a cake recipe, and several chefs are using it (our threads). A reentrant function would allow the chefs to go about their business as long as they use their own materials and cooking utensils (input data). A chef may interrupt his/her preparation and come back to it at a later time without any issue. On the other hand, a thread-safe resource would allow the chefs to work concurrently, while sharing the oven or other resources (shared data). If a chef can lock the common oven and leave, thread safety is preserved, but the recipe is not reentrant. Unless the chef using the oven returns, the other chefs cannot bake a cake.

The conditions that need to be met by a reentrant function are [5]:

+   • In relation to their input: All data required by the function should be provided by the caller. If a program calls a function multiple times, with the same arguments, it is the responsibility of the caller to ensure that the calls are properly done. For example, the qsort_r C-library function is a reentrant implementation of the quicksort algorithm that allows additional information to be passed in the form of a pointer to the comparison function, without having to use global data. If two threads call this function with the same input array, the results cannot be predicted: