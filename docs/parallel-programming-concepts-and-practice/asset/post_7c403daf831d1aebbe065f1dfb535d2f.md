

the flag to one and thus has to be visible to other threads at the point of the release. An atomic load in default memory order acts like acquire: we can be sure that reading the payload is issued after the load. This behavior is crucial to ensure correct results. Hence, you can always assume for default memory ordering that (i) nothing written before an atomic store will ever be moved below the store, and (ii) nothing read after an atomic load will be moved above the load.

Concluding, atomic operations are more than uninterruptible read-modify-store instructions: they guarantee additional synchronization properties between stores and loads to the same variable when using default memory order. Nevertheless, C++11 allows for the relaxation of those synchronization properties which enables fine-grained tuning of the memory barrier properties. As an example, the weakest memory order std::memory_order_relaxed strips off any synchronization or ordering properties which results in a plain atomic that only guarantees stores and loads without interruption. This might result in potentially erroneous code with unpredictable synchronization behavior. Hence, we strongly advice to completely avoid the use of non-default memory order settings unless you develop a high performance application for hardware architectures with a weak memory model such as ARM.

### 5.5 ADDITIONAL EXERCISES

- 1. Write an efficient parallel program that computes the maximum element in an array of n floats. Initially, partition the array into equally sized portions and concurrently perform a local max-reduction on each fragment. Subsequently, merge the partial results using either locks or atomics. Compare the execution times. Which approach performs better?

- 2. An open-addressing hash map is a data structure that allows for the efficient storage and querying of key-value pairs (under certain conditions even in constant time). In the following, we assume that both the key and the value are 32-bit unsigned integers. The n keys and values are either stored in distinct locations as struct of arrays or interleaved as array of structs. For the sake of simplicity we choose the latter configuration (key0, val0, key1, val1, ..., key_{n-1}, val_{n-1}). All keys are initialized with a placeholder \(\theta := 2^{32} - 1\) indicating that the corresponding slot is empty. The insertion and querying of a key-value pair (key, val) is accomplished as follows:

  - a. We hash the key with an appropriate hash function, e.g. the collision-free Murmur hash integer finalizer.

    ```cpp
    uint32_t fmx32 (uint32_t key){
        key ^= key >> 16;
        key *= 0x85ebca6b;
        key ^= key >> 13;
        key *= 0xc2b2ae35;
        key ^= key >> 16;
        return key;
    }
    ```

    and subsequently compute the corresponding slot as fmx32(key) % n. Note that the modulo operation might introduce collisions, i.e., several keys map onto the same slot. Values of existing keys are overwritten.

  - b. We probe if the key in the corresponding slot is the same or the empty placeholder and write both the key and the value in case of a success. Otherwise, we linearly probe in the neighborhood if we can find the same key or an empty slot. The key–value pair is inserted in the first valid slot next to the original position.

  - c. A query is accomplished analogous. We compute the position of the slot and probe to the right until we find the desired key or encounter an empty placeholder. In the latter case, we can guarantee that the key is not stored in the hash map.

Implement a sequential version of an open-addressing hash map using a linear probing scheme as described above. Thoroughly check your implementation for errors. Subsequently, design a lock-based parallel version that guarantees insertion without race conditions. Can you improve the insertion performance by using more than one lock? Finally, implement a lock-free version performing the insertion with CAS-loops. Compare the lock-based and lock-free implementation in terms of code complexity and performance.

- 3. Revisit the aforementioned exercise. Robin Hood hashing (RHH) is slightly modified variant of an open-addressing hash map [6]. We augment each key–value pair with an additional counter that stores the number of hops performed during the linear probing phase. Note that RHH can also be used with other probing schemes such as quadratic or chaotic probing. A “rich” key–value–count triple has performed less hops during the insertion than a “poor” one. RHH introduces the following modification of the probing scheme: whenever a poor triple encounters a rich triple during probing, the poor triple is stored at the position of the rich one. Afterwards, the probing is continued with the rich triple until it finds an empty slot or an even richer triple. RHH performs better for higher load factors (number of stored elements/capacity) since it automatically equalizes the probing lengths during insertion.

  - a. Can you exploit the counter stored in a triple in order to accelerate the querying step?

  - b. Implement a lock-free version of a Robin Hood hash map that uses 128 bits for the key–value–counter triple.

  - c. Extend your implementation to support key, values, and counters of arbitrary width, e.g. 20 bits for the key, 20 bits for the value, and 24 bits for the counter.

- 4. Revisit the rules of the game Boggle in Section 4.6. Find a text file containing English words by querying the expression “english dictionary text file” in a search engine of your choice. Subsequently store the words in a hash set `std::unordered_set<string>` and implement a constant time function bool `is_word(std::string word)` for querying English words. Proceed as follows:

  - a. Implement a sequential backtracking algorithm that recursively enumerates all valid path in a 4 × 4 Boggle board. Prevent cells from being visited twice by passing a binary mask of already visited cells: a 16 bit integer should suffice to encode the whole board. Store valid solutions in a dedicated vector of strings.

  - b. Parallelize your sequential implementation by spawning a thread for each of the 16 cells. Is your code free of race conditions? If not make it so.

  - c. Introduce a global state that stores the longest valid word being observed so far. Use a mutex to allow for its safe manipulation in a concurrent context. Can you achieve the same in a lock-free manner?

## REFERENCES

- [1] Damian Dechev, Peter Pirkelbauer, Bjarne Stroustrup. Lock-free dynamically resizable arrays, in: Marian Momenzadeh, Alexander A. Shvartsman (Eds.), Principles of Distributed Systems: 10th International Conference, Proceedings, OPODIS 2006, Bordeaux, France, December 12–15, 2006, Springer Berlin Heidelberg, Berlin, Heidelberg, 2006, pp. 142–156.
- [2] Yozo Hida, Xiaoye S. Li, David H Bailey, Quad-Double Arithmetic: Algorithms, Implementation, and Application, 2000.
- [3] C++11 standard (ISO/IEC 14882:2011). C++ reference of atomic data types. http://en.cppreference.com/w/cpp/atomic/atomic (visited on 01/12/2017).
- [4] Tobias Wrigstad, Peter Sander, Roman Dementiev, Concurrent hash tables: fast and general(?), in: Proceedings of the 21st Annual Symposium on Principles and Practice of Parallel Programming, PPoPP ’16, ACM, Barcelona, Spain, ISBN 978-1-4503-4092-2, 2016, pp. 34:1–34:2. http://doi.acm.org/10.1145/2851141.2851188.
- [5] Jeff Preshing. Double-checked locking is fixed in C++11, http://preshing.com/20130930/double-checked-locking-is-fixed-in-cpp11 (visited on 01/12/2016).
- [6] Sebastian Sylvan, Robin Hood Hashing should be your default Hash Table implementation, https://www.sebastiansylvan.com/post/robin-hood-hashing-should-be-your-default-hash-table-implementation/ (visited on 01/12/2016).

## Abstract

OpenMP is in application programming interface (API) for platform-independent shared-memory parallel programming in C, C++, and Fortran. It pursues a semi-automatic parallelization approach which allows for the augmentation of sequential code using simple compiler directives in contrast to the explicit programming model of C++11 multithreading which involves the manual spawning, joining, and synchronization of threads. As an example, complex schedules, task parallelism, the convenient parallelization of loops and reductions can be realized with just a few additional lines of code. Despite its simplicity, the parallelization efficiency of OpenMP-augmented CPU code is often as good as handcrafted solutions using C++11 threads. Hence, OpenMP is ideally suited to investigate the parallelization potential of sequential code or to speed up trivially parallelizable algorithms within a short period of time. While targeting the same hardware architectures as with explicit multithreading, it simplifies a program’s structure by providing ready-to-use building blocks. As a result, the programmer can focus on logical and abstract issues of the code.

This chapter teaches you how to parallelize a variety of scientific applications. We start with the concurrent processing of embarrassingly parallel tasks using loops. Subsequently, we discuss parallel reductions being the basic building block of many core algorithms such as counting, summation of values, or the streamed computation of extrema within a sequence. Moreover, we demonstrate how you can handle load imbalance caused by skewed work distributions using static and dynamic schedules. Another important aspect is task parallelism over implicitly enumerable sets such as graphs and trees. We conclude this chapter with a discussion of semi-automatic vectorization techniques.

## Keywords

OpenMP, Compiler directive, Pragma, Race condition, Computation-to-communication ratio, Synchronization, Variable sharing, Privatization, SPMD, Nearest neighbor classifier, Mutex, Atomic operations, Static scheduling, Dynamic scheduling, Block distribution, Cyclic distribution, Custom reduction operator, Task parallelism, Tree traversal, Vectorization, SIMD, Data dependency, Offloading

## CONTENTS

- 6.1 Introduction to OpenMP (Hello World) ........................ 166
- A Brief History of OpenMP ........................................ 167
- Basics ............................................................ 167
- 6.2 The parallel for Directive (Basic Linear Algebra) ............ 169
- Vector Addition .................................................... 170
- Implicit Synchronization ........................................... 172
- Variable Sharing and Privatization ............................... 173

