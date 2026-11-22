
![](img/e827a1dffa5276576313dc41ef4c7c70_235_0.png)

FIGURE 2.43 Diagram showing the action of the APEX executive during program execution (courtesy of Floating Point Systems Inc). Both AP-120B instructions and data are transferred between the host computer and the AP-120B under the control of APEX.

or user-supplied subroutines of AP-120B instructions in order to manipulate arrays in the AP-120B. APEX itself is a subroutine that is linked as part of the compiled FORTRAN program and runs on the host. It contains a table recording the location and contents of all AP routines that have already been loaded in the AP program source memory. The AP-120B instructions for each AP routine are stored as part of each subroutine in the host memory. Assuming that subroutines 1 and 2 have already been called, the following sequence of events takes place as the FORTRAN program executes in the host computer:

- (1) FORTRAN program calls on AP using routine 3 (VADD);
- (2) routine 3 calls APEX;
- (3) AP memory table searched: routine 3 not in AP memory;
- (4) APEX transfers AP-120B instructions from host to AP memory;
- (5) AP memory table updated;
- (6) APEX initiates execution of routine 3 in the AP-120B.

Data is transferred from the host to the AP-120B by calling the subroutine APPUT and results are transferred back with the subroutine APGET. Both these routines also call upon APEX to control the transfer. Once the execution of a program on the AP has begun, APEX returns control to the FORTRAN calling program on the host, which may then proceed with other calculations that do not use the AP. If a call to another AP routine is met before the first has finished, APEX will wait for the first call to be completed.

The program development software comprises:

- (1) Mathematics library—over 250 FORTRAN callable subroutines for the manipulation of arrays. The subroutines are written in assembler code and carefully optimised. Examples from the standard library are:
  - VADD, VMUL element-by-element vector addition and multiplication;
  - SVE, DOTPR sum of vector elements and dot product;
  - MMUL, MATINV matrix multiplication and inverse;
  - CFFT, ACORT complex fast Fourier transform and autocorrelation.

In addition there exists the advanced maths library which contains routines for function generation, binary search, tridiagonalisation, diagonalisation, solution of real and complex sparse systems of equations, and the solution of ordinary differential equations by Runge–Kutta integration.

- (2) APAL—the assembler for AP-120B code which assembles programs on the host for subsequent execution on the AP.
- (3) APLOAD—links separate APAL object modules into a single module for execution on the AP.
- (4) APSIM, APDBG—simulates an AP program and allows debugging on the host or AP respectively.
- (5) VFC—vector function chainer. Consolidates multiple calls to maths library routines into a single call and thereby reduces calling overhead.
- (6) AP FORTRAN—a compiler running on the host that accepts FORTRAN IV and produces code for execution on the AP.

The above software allows programs to be prepared in a variety of ways. In the order of decreasing speed in execution and increasing ease of preparation, these methods are likely to be: APAL assembler, vector function chainer, maths library routines and AP FORTRAN.

Application libraries are available for:

- (1) SIGLIB—signal processing library with routines for histograms, hanning windows, correlations, transfer and coherence functions etc.
- (2) IMP—image processing library with routines for 2D fast Fourier transform and convolution, image filtering etc.
- (3) AMLIB—advanced maths library with routines for function generation, Runge–Kutta integration, sparse matrix solution and matrix eigenvalues.

## 2.5.6 Performance

The AP-120B does not include a real-time clock and it is therefore impossible to time the execution of programs accurately. Attempts to time programs by using the clock on the host computer are usually imprecise and variable because of the effect of the host operating system. This is particularly the case if a time-sharing system is in use. In estimating the performance of the AP-120B we are therefore forced to rely on the timing formula given in the AP-120B maths library documents. The document (FPS 1976b) which we use gives timing formulae that may be related directly to formula (14a) defining r_∞ and n_1/2. The minor differences from later documents (FPS 1979a,b) are unimportant. Because of the synchronous nature of these machines theoretical timings should be reliable; however the absence of a clock makes the optimisation of large programs very difficult. The detailed timing of large programs soon becomes tedious and error prone. An alternative is to simulate the execution of the AP program on the host computer using the program APSIM (see §2.5.5). This program produces the theoretical program timing but again may be impractical for the timing of large programs because it runs about 1000 times slower than the program would execute on the AP-120B itself.

Using the maths library documents (FPS 1976b) we give the timing formulae for a selection of simple vector operations, and derive from them estimates for n_1/2 and r_∞. We quote the timing formulae for the standard memory (500 ns chip cycle time) and give the improved values of r_∞ for the fast memory (333 ns chip cycle time) in parentheses. Where there is a small timing variation because of the choice of odd or even memory locations for the vectors, we have taken the minimum timing. None of these minor timing alternatives substantially change the character of the machine, and they can largely be ignored.

```
(1) Vector move       CALL VMOV (A, I, C, K, N)
C_mk ← A_ml,       m = 0, 1, ..., N - 1
```

Memory-to-memory move of vector A to C. K and I are the memory increments between successive elements of A and C respectively. The time for N operations is:

```
t ≈ 2/3(N + 1) μs
```

hence

```
r_∞ = 1.5(3.0) Mop/s, n_1/2 = 1.
```

We note that this operation is memory bound and the transfer rate doubles for the fast memory. However n_1/2 is unaffected by the memory type.

### (2) Vector addition

```
CALL VADD (A, I, B, J, C, K, N)
```

$C_{mk} \leftarrow B_{mj} + A_{ml}, \quad m = 0, 1, ..., N-1.$

The time for N operations is:

$t = N + 1 \text{ } \mu\text{s},$

therefore

$r_{\infty} = 1(2) \text{ Mflop/s}, \quad n_{1/2} = 1.$

### (3) Vector multiplication

```
CALL VMUL (A, I, B, J, C, K, N)
```

$C_{mk} \leftarrow B_{mj} * A_{ml}, \quad m = 0, 1, ..., N-1.$

The time for N operations is:

$t = N + 2 \text{ } \mu\text{s},$

therefore

$r_{\infty} = 1(2) \text{ Mflop/s}, \quad n_{1/2} = 2.$

### (4) Vector division

```
CALL VDIV (A, I, B, J, C, K, N)
```

$C_{mk} = B_{mj} / A_{ml}, \quad m = 0, 1, ..., N-1.$

The time for N operations is:

$t = 1.83(N + 3) \text{ } \mu\text{s},$

therefore

$r_{\infty} = 0.55(0.55) \text{ Mflop/s}, \quad n_{1/2} = 3,$

and we see that, because the calculation is dominated by arithmetic, the faster memory does not increase the performance.

### (5) Vector exponential

```
CALL VEXP (A, I, C, K, N)
```

$C_{mk} \leftarrow \exp(A_{ml}), \quad m = 0, 1, ..., N-1.$

The time for N exponentials is:

$t = 4.87(N + 0.3) \text{ } \mu\text{s},$

therefore

$r_{\infty} = 0.2 \text{ Mflop/s}, \quad n_{1/2} = 0.3.$

### (6) Dot product

```
CALL DOTPR (A, I, B, J, C, N)
```

$C \leftarrow \sum_{m=0}^{N-1} A_{mi} * B_{mj}.$

The time for 2N operations is:

```
$t = \frac{2}{3}(N + 2) \mu s,$
```

therefore

```
$r_\infty = 3(6) \text{ Mflop/s}, \quad n_{1/2} = 2.$
```

The above selection of timings and performances, which may be considered typical for simple memory-to-memory vector operations, shows that only a small fraction of the potential performance of 12 Mflop/s can be realised for such operations. This is because the memory bandwidth is insufficient to support a memory-to-memory processing rate of this magnitude. A single vector operation has two input vector operands and one output result vector. Therefore a memory-to-memory processing rate of 12 Mflop/s requires a memory bandwidth of 36 Mword/s. The standard memory on the AP-120B has a bandwidth varying between 2 and 3 Mword/s depending on whether references are all to the same memory bank or alternate between different memory banks. The fast memory has similarly a bandwidth varying between 3 and 6 Mword/s. Thus it is evident that the memory bandwidth is only about one-tenth of that required to sustain both the addition and multiplication pipelines working with data from main memory.

The most likely constraint on the realisation of fast processing rates on the AP-120B is therefore the low memory bandwidth. In order that memory bandwidth does not become a bottleneck, it is necessary for the computational intensity (see p106), f, to be at least two floating-point operations per memory reference (flop/ref) with fast memory, or at least 4 flop/ref with standard memory. These conditions are realised for more complicated algorithms and large enough problem sizes, n: e.g. matrix multiplication, f = 2n/3 flop/ref; fast Fourier transform (FFT), f = 1.25 log2 n flop/ref.

The FFT algorithm is worthy of closer examination because it is the main algorithm around which machines like the AP-120B were designed. Throughout the algorithm operations are of the 'butterfly' type (see equation (5.87)):

```
c = a + wb, (2.17a)
d = a - wb, (2.17b)
```

where a and b are complex elements from main memory, and c and d are complex results to be returned to main memory. The complex constant w may reside in a register. Equations (2.17) require one complex multiplication (s = w*b) and two complex additions (a + s, a - s) for four memory references to complex numbers. This is the equivalent of 10 real arithmetic operations for eight real memory references, or f = 1.25 flop/ref. The above
