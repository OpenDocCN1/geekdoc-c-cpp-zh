![](bbox=[0.31, 0.12, 0.7, 0.27])

**FIGURE 3.10** Parallel addition of two AVX registers holding eight single-precision (32-bit) floating-point numbers each. Each of the eight entries is also called a vector lane.

One way to exploit the compute power of the available vector registers is through the use of **intrinsics**. Intrinsics consist of assembly-coded functions¹ and data type definitions that can be used in C and C++ source code. For example, two 256-bit AVX registers can be added as follows.

```
... __m256 a, b, c; // declare AVX registers
... // initialize a and b
c = _mm256_add_ps(a, b); // c[0:8] = a[0:8] + b[0:8]
```

A variable of the __m256 data type represents a 256-bit long AVX register holding eight 32-bit floating-point values. The AVX intrinsic _mm256_add_ps performs an addition in 8-way SIMD fashion as illustrated in Fig. 3.10. Similar intrinsics also exist for other data types and arithmetic operations. The following examples are based on AVX2 technology (an expansion of the AVX instruction set introduced in Haswell microarchitectures) and single-precision floating-point numbers. The applied techniques can be easily transferred to other technologies and data formats by replacing the corresponding intrinsic functions, data types, and offsets. For example, for AVX-512 technology using the __m512 data type and the _mm512_add_ps intrinsic would add 16 single-precision floating-point numbers or __m512d_add_ps would add 8 double-precision floating-point numbers. A complete overview of available intrinsics is provided with the Intel C++ Compiler reference [7].

In Listing 3.1 we have shown a C++ program for the matrix multiplication \(A \times B = C\) using the matrix dimensions \(m \times l\), \(l \times k\), and \(m \times n\), respectively. Our runtime comparison demonstrated a speedup of the transposed multiplication (including the transposition) over the naive implementation of up to one order-of-magnitude. We now want to further improve the runtime of transposed matrix multiplication on a standard CPU by implementing a SIMD vectorization based on 256-bit registers with AVX2.

```
1 #include <cstdint> // uint32_t
2 #include <iostream> // std::cout
3 #include <immintrin.h> // AVX intrinsics
```

¹Note that not all intrinsic functions directly map to a single assembly instruction, but can be implemented using several assembly instructions. Nevertheless, intrinsics generally provide reliably high performance implementations.