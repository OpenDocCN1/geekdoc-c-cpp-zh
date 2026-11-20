
## ARM NEON

- NEON is vector extension to ARM Cortex-A series and Cortex-R52 processors
- 16 128-bit vector registers
- NEON instructions perform same operations in all lanes of vectors
- vector registers can hold:
  - 16 8-bit character
  - 8 16-bit integer
  - 4 32-bit integer
  - 2 64-bit integer
  - 8 16-bit floating-point (only in Armv8.2-A)
  - 4 32-bit floating-point
  - 2 64-bit floating-point (only in Armv8-A/R)

- on Linux systems, information on processor can be found in /proc/cpuinfo
- level of processor support for vector operations can be determined by checking for various processor flags/features in this file
- on Intel x86/x86-64 systems, look for flags/features:
  - mmx, sse, sse2, sse3, sse4_1, sse4_2, avx, avx2
- on ARM systems, look for flags/features:
  - neon

## Section 6.7.2

### Code Vectorization

- consider loop in function:

```
void axpy(float a, float* x, float y, int n) {
    for (int i = 0; i < n; ++i) {
        x[i] = a * x[i] + y;
    }
}
```

- loop vectorization: scalar computations in body of above loop could be grouped to allow use of vector operations

- consider code in basic block:

```
a = b + c * d;
e = f + g * h;
i = j + k * l;
m = n + o * p;
```

- basic-block vectorization: four statements in preceding code follow similar pattern and could be grouped together to allow vector operations to be used

- can think of loop vectorization in terms of loop unrolling

- consider following loop where, for simplicity, we assume n multiple of 4:

```
for (int i = 0; i < n; ++i) {c[i] = a[i] + b[i];}
```

- can partially unroll loop to obtain following, where each iteration of new loop corresponds to 4 iterations of original loop:

```
for (int i = 0; i < n; i += 4) {
    c[i + 0] = a[i + 0] + b[i + 0]; // iteration i
    c[i + 1] = a[i + 1] + b[i + 1]; // iteration i + 1
    c[i + 2] = a[i + 2] + b[i + 2]; // iteration i + 2
    c[i + 3] = a[i + 3] + b[i + 3]; // iteration i + 3
}
```

- code in body of new loop can be mapped to vector operations of length 4 on vector registers v0, v1, and v2:
  - 1. load a[i] to a[i + 3] into v0
  - 2. load b[i] to b[i + 3] into v1
  - 3. add v0 and v1, writing result into v2
  - 4. store v2 into c[i] to c[i + 3]

- using non-standard C++ syntax, vectorized loop can be expressed as:

```
for (int i = 0; i < n; i += 4)
{c[i : i + 3] = a[i : i + 3] + b[i : i + 3];}
```

- several approaches to vectorization can be taken:
  - 1. auto-vectorization
    - compiler automatically vectorizes code when deemed both safe and profitable
  - 2. auto-vectorization with compiler hints
    - annotations added to source code to guide auto-vectorization
  - 3. explicit directives
    - special directives added to source code to exercise control over vectorization (e.g., OpenMP, Cilk Plus)
  - 4. computation using vector data types
    - use special vector types provided by compiler
  - 5. compiler intrinsics
    - use special low-level functions provided by compiler
  - 6. inline assembly language
    - use SIMD instructions directly by using assembly language

- above approaches listed in order of decreasing ease of use and increasing degree of programmer control

## Auto-Vectorization

- easiest way to vectorize code is to have compiler do this automatically
- called auto-vectorization
- most compilers have support for auto-vectorization
- advantages of auto-vectorization:
  - easy to use
  - less error prone (no bugs, unless compiler has bug)
  - sometimes compiler may be able to make better judgement as to whether vectorization would be beneficial
- compiler, however, must be very conservative when vectorizing code
- compiler cannot transform code in way that changes its behavior
- unfortunately, compiler often does not have sufficient knowledge of code behavior to perform vectorization well (or at all)

- GCC supports auto-vectorization
- GCC has two vectorizers:
  - 1. loop vectorizer
  - 2. basic-block vectorizer
- both vectorizers enabled by default for optimization level of at least 3 (where optimization level specified with -O option)
- GCC fully supports OpenMP 4.5 for C/C++ (but not Fortran) as of GCC 6.1 and fully supports OpenMP 4.0 as of GCC 4.9.1

- `-ftree-vectorize` and `-fno-tree-vectorize`
  enable and disable all vectorization, respectively
- `-ftree-loop-vectorize` and `-fno-tree-loop-vectorize`
  enable and disable loop vectorizer, respectively
- `-ftree-slp-vectorize` and `-fno-tree-slp-vectorize`
  enable and disable basic-block vectorizer, respectively
- `-fopt-info-vec-optimized`
  enable remarks that identify places in code where vectorization successfully applied
- `-fopt-info-vec-missed`
  enable remarks that identify places in code where vectorization could not be applied
- `-march=native`
  use instructions supported by local CPU
  to see which flags are enabled with `-march=native`, use:
  `g++ -march=native -Q --help=target`

## GCC Compiler Options Related to Vectorization (Continued)

- `-fopenmp`
  - enable OpenMP support (which requires GOMP library)
- `-fopenmp-simd`
  - enable OpenMP SIMD support (which does not require run-time library)
- `-S`
  - produce assembly language output only (instead of object code)
- `-fverbose-asm`
  - enable generation of more verbose assembly language output (e.g., compiler version and command-line options, source-code lines associated with assembly instructions, hints on which high-level expressions correspond to various assembly instruction operands)

## Clang Compiler and Vectorization

- Clang supports auto-vectorization
- Clang has two vectorizers:
  - 1. loop vectorizer
  - 2. superword-level parallelism (SLP) vectorizer
- loop vectorizer widens instructions in loops to operate on multiple consecutive iterations (i.e., performs loop vectorization)
- SLP vectorizer combines similar independent scalar instructions into vector instructions
- both loop and SLP vectorizers enabled by default for optimization level of at least 1 (where optimization level specified by -O option)
- Clang supports all non-offloading features of OpenMP 4.5 as of Clang 3.9

- `-fvectorize` and `-fno-vectorize`
  enable and disable loop vectorizer, respectively
- `-fslp-vectorize` and `-fno-slp-vectorize`
  enable and disable SLP vectorizer, respectively
- `-fslp-vectorize-aggressive`
  enable more aggressive vectorization in SLP vectorizer
- `-Rpass=loop-vectorize`
  enable remarks that identify loops that were successfully vectorized
- `-Rpass-missed=loop-vectorize`
  enable remarks that identify loops that failed vectorization and indicate if vectorization specified
- `-Rpass-analysis=loop-vectorize`
  enable remarks that identify statements that caused vectorization to fail
- `-fopenmp`
  enable OpenMP support (which requires OMP library)
- `-S`
  produce assembly language output only (instead of object code)

## Assessing Quality of Vectorized Code

- to assess quality of vectorized code generated by compiler, often very helpful to view assembly code generated by compiler
- quick inspection of assembly code can often give clear indication as to how well particular part of code was vectorized
- most compilers provide option to generate assembly source as compilation output (instead of object code)
- to assist in locating assembly source corresponding to particular part of C++/C source code (such as loop) can inject comments into assembly code using asm

- example:

```
float innerprod(float* a, float* b, int n) {
    float result = 0.0f;
    asm volatile ("# loop start");
    for (int i = 0; i < n; ++i) {result += a[i] * b[i];}
    asm volatile ("# loop end");
    return result;
}
```
