# LISTING 4-3 (continued)

# VERSION USING ARRAY NOTATION

```
void MatrixMul(double a[N][N], double b[N][N], double c[N][N])
{
    int i,j;
    for (i=0; i<N; i++) {
        for (j=0; j<N; j++) {
            c[i][j] += a[i][j] * b[i][j];
        }
    }
}
```

code snippet Chapter4+v4.3.c

By building the application with the /S option, you can examine the assembler code and confirm that the code has been vectorized. The highlighted lines in the following code snippet use a packed multiply double and a packed add double instruction (indicated by the p and d in the instruction’s name). Remember that a packed instruction is performing a SIMD operation.

```
movsd   xmm1, QWORD PTR [r14+r13*8]    ;14.31
movd    xmm0, QWORD PTR [r8]           ;14.10
movhpd  xmm0, QWORD PTR [r8+8]         ;14.10
unpcklpd xmm1, xmm0                    ;14.31
mulpd   xmm1, xmm0                     ;14.31
movapd  xmm2, QWORD PTR [rdi+r9*8]     ;14.10
movhpd  xmm2, QWORD PTR [r8+di+r9*8]   ;14.10
addpd   xmm2, xmm1                     ;14.10
```

# Manual CPU Dispatch: Rolling Your Own CPU-Specific Code

Occasionally, developers want to write their own CPU-specific code that they can dispatch manually. The Intel compiler provides two functions to achieve this:

+   > __declspec(cpu_dispatch(cpuid,cpuid...))
+   > __declspec(cpu_specific(cpuid))

Listing 4-4 gives an example. First, you should declare an empty function (lines 3 and 4) that must list all the different CPUIDs to be used in the __declspec statement. Table 4-11 shows the valid CPUIDs.

# TABLE 4-11: CPUID Parameters for Manual Dispatching

| PARAMETER | ARCHITECTURE |
| :--- | :--- |
| core_2nd_gen_avx | Intel AVX |
| core_aes_pclmulqdq | AES |
| core_i7_sse4_2 | SSE4.2 |