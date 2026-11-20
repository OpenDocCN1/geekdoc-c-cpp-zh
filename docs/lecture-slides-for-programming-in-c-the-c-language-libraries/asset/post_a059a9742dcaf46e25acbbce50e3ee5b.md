
- consider code:

```cpp
void add(float* a, float* b, float* c) {
  for (int i = 0; i < 1024; ++i) {
    a[i] = b[i] + c[i];
  }
}
```

- if only this code visible to compiler, simply vectorizing loop in this function is not legal
- a could be aliased to b or c (i.e., storage pointed to by a, b, and c could overlap)
- in this case, sequential and parallel execution of loop would yield different results
- best compiler could do might be to:
    - generate two different versions of code for loop, one without vectorization for aliasing case and one with vectorization for case of no aliasing
    - emit runtime aliasing check that decides which version of code for loop to execute
- this solution less than ideal as it incurs cost of runtime check and results in increased code size

sometimes highly beneficial to have means to indicate to compiler that aliasing cannot occur (so that compiler can better optimize code)

although not part of C++ standard, some compilers support special keyword for this purpose; for example:

- GCC and Clang support __restrict__ keyword
- MSVC supports __restrict keyword

keyword can be applied to pointer or reference

during execution of block in which restricted pointer/reference p is declared, if some object that is accessible through p (directly or indirectly) is modified by any means, then all access to that object in that block must occur through p (directly or indirectly)

important only to use __restrict__ if certain that no aliasing can occur; otherwise, code behavior likely to be incorrect

example:

```cpp
void func(int* __restrict__ p, int* __restrict__ q) {
    // compiler can safely assume that any data modified through p
    // will only be accessed through p; and similarly for q
    // thus, data pointed to by p and q cannot overlap
    // ... (code modifies data pointed to by p and q)
}
```

## Noncontiguous Memory Accesses

- vector load/store operation typically reads/writes contiguous block of memory (that is appropriately aligned)
- noncontiguous data typically needs multiple instructions to be read/written
- example of code with noncontiguous memory accesses:

```
// in loop, array elements accesses with stride 2
for (int i = 0; i < n; i += 2) {
    c[i] = a[i] + b[i];
}
```

- sometimes noncontiguous memory access problem can be addressed by choosing different layout for data in memory (e.g., struct of arrays instead of array of structs)
- other times, problem may be resolvable by restructuring code to perform computations in different order

## Data Alignment

- for reasons of performance, vector load and store operations often impose restrictions on data alignment
- typically, target address for vector load or store of n-byte register needs to be aligned on n-byte boundary
- for some architectures, such alignment is strict requirement (i.e., code will not work if data misaligned)
- for other architectures, such alignment is not strictly required, but substantial performance penalty may be incurred in case of misaligned data
- for this reason, important to align data appropriately whenever possible
- also, to allow compiler to vectorize in most effective manner possible, important to let compiler know when data is appropriately aligned

- sometimes not possible or practical to avoid misaligned data
- in such cases, can still partially vectorize
- peel first few iterations of loop where data is misaligned and process data using scalar operations
- peel last few iterations (as necessary) where insufficient data to fill vector register and process data using scalar operations
- use vector operations for remainder of iterations
- compared to case of properly aligned data that is multiple of vector size, above approach likely to be slower and have larger code size
- alternatively, could add padding before and/or after data to ensure data with padding is appropriately aligned and multiple of vector length, but this approach often not practical

- for non-heap allocation, can use **alignas** qualifier to control alignment of object
- for heap allocation, can use `std::aligned_alloc` to allocate memory with particular alignment
- `std::free` can be used to free memory allocated by `std::aligned_alloc`
- example:

```cpp
#include <cassert>
#include <cstdlib>
#include <cstdint>

int main() {
    alignas(4096) static char buffer[65536];
    static_assert(alignof(buffer) == 4096);
    float* fp = static_cast<float*>(
        std::aligned_alloc(4096, sizeof(float)));
    if (!fp) {return 1;}
    assert(!(reinterpret_cast<intptr_t>(fp) % 4096));
    std::free(fp);
}
```

## Informing Compiler of Data Alignment

- to facilitate more effective vectorization by compiler, important to be able to indicate data alignment in code
- unfortunately, C++ standard does not provide mechanism for doing this
- some compilers (such as GCC and Clang) support intrinsic function called `__builtin_assume_aligned` that can be used to indicate alignment
- `__builtin_assume_aligned` declared as:

    `void* __builtin_assume_aligned(const void *p, size_t align, ...);`

- this function simply returns its first argument p and allows compiler to assume that returned pointer is at least `align` bytes aligned (when invoked with two arguments)
- example:

    ```cpp
    void func(float* a, float* b, int n) {
      // *a and *b can be assumed aligned to 64-byte boundary
      a = static_cast<float*>(__builtin_assume_aligned(a, 64));
      b = static_cast<float*>(__builtin_assume_aligned(b, 64));
      for (int i = 0; i < n; ++i) { /* ... */ }
    }
    ```

- in case of compilers that do not support `__builtin_assume_aligned`, another approach would need to be found

- vectorization can often provide significant speedup (in some cases linear with vectorization factor), but costs need to be considered
- vector loop bodies can be larger than their scalar forms, as more complex operations may be needed, increasing code size
- vector loop may have increased startup costs to prepare for vectorized execution
- if aliasing is potential problem, require overhead of runtime aliasing check
- vector instructions may take more cycles

- source code:

```cpp
#include <cstddef>

template <std::size_t n, class T>
void add(const T (&a)[n], T (&b)[n]) {
    for (int i = 0; i < n; ++i) {
        b[i] += a[i];
    }
}
```

- since a and b may be aliased, compiler must generate code that correctly handles aliased case (as well as non-aliased case)
- often, will generate code that tests for aliasing at run time and uses result to decide between code for aliased case or non aliased case
- since compiler does not know alignment of a and b, must generate code that handles any valid alignment

- source code:

```cpp
#include <cstddef>

template <std::size_t n, class T>
void add(const T (&__restrict__ a)[n],
     T (&__restrict__ b)[n]) {
    for (int i = 0; i < n; ++i) {
        b[i] += a[i];
    }
}
```

- compiler can assume no aliasing (due to use of __restrict__)
- since compiler does not know alignment of a and b, must generate code that handles any valid alignment

## Vectorization Example (Version 3)

### source code:

```cpp
#include <cstddef>

template <std::size_t n, std::size_t align, class T>
void add(const T (&__restrict__ a)[n],
         T (&__restrict__ b)[n]) {
    const T* ap = static_cast<const T*>(__builtin_assume_aligned(&a, align));
    T* bp = static_cast<T*>(__builtin_assume_aligned(&b, align));
    for (int i = 0; i < n; ++i) {
        bp[i] += ap[i];
    }
}
```

compiler can assume no aliasing (due to use of __restrict__) and alignment (due to use of __builtin_assume_aligned)

code generated for vectorized loop in case of

add<65536, 16 * alignof(float), float>:

```
12 .L2:
13     vmovaps (%rsi,%rax), %ymm0
14     vaddps (%rdi,%rax), %ymm0, %ymm0
15     vmovaps %ymm0, (%rsi,%rax)
16     addq $32, %rax
17     cmpq $262144, %rax
18     jne .L2
```
