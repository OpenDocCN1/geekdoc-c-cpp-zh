```
4 | void plain_tmm(float * A,
5 | float * B,
6 | float * C,
7 | float * M,
8 | uint64_t L,
9 | uint64_t L,
10 | uint64_t N) {
11 | 
12 | for (uint64_t i = 0; i < M; i++) {
13 | for (uint64_t j = 0; j < N; j++) {
14 | float accum = float(0);
15 | for (uint64_t k = 0; k < L; k++) {
16 | accum += A[i*L+k]*B[j*L+k];
17 | }
18 | C[i*M+j] = accum;
19 | }
20 | }
21 | 
22 | void avx2_tmm(float * A,
23 | float * B,
24 | float * C,
25 | uint64_t M,
26 | uint64_t L,
27 | uint64_t N) {
28 | for (uint64_t i = 0; i < M; i++) {
29 | for (uint64_t j = 0; j < N; j++) {
30 | __m256 X = _mm256_setzero_ps();
31 | for (uint64_t k = 0; k < L; k += 8) {
32 | const __m256 AV = _mm256_load_ps(A+i*L+k);
33 | const __m256 BV = _mm256_load_ps(B+j*L+k);
34 | X = _mm256_fmadd_ps(AV, BV, X);
35 | }
36 | }
37 | C[i*M+j] = hsum_avx(X);
38 | }
39 | }
40 | }
```

Listing 3.2: Two C++ functions for transposed matrix multiplication: plain_tmm (sequential non-vectorized version) and avx2_tmm (AVX2-vectorized).

Listing 3.2 shows two C++ functions for the computation of transposed matrix multiplication: plain_tmm is a straightforward sequential non-vectorized implementation and avx2_tmm is an AVX2-vectorized implementation. We first need to include the immintrin.h header file to build an application that uses intrinsics. The inner loop computes the scalar product of row i of A and row j of B. The vectorized function operates on eight values from A and B simultaneously while its non-vectorized counterpart operates only on single elements. The commands _mm256_load_ps(A+i+1+k) and _mm256_load_ps(B+j+k) load eight consecutive single-precision floating-point numbers from the matrices A and B^T into the 256-bit registers AV and BV. Note that this intrinsic only loads data from aligned memory addresses. Thus, we need to guarantee that the two matrices have actually been allocated on 32-byte boundaries. This can for example be realized with the _mm_malloc command: