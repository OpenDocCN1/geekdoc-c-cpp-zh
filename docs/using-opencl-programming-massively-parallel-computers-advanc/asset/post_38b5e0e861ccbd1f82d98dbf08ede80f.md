
## 1.6.3. Jacobi Method

Another linear equations solver often used for equations derived from discretizing linear partial differential equations is the stationary iterative Jacobi method. In this method, the matrix A is split as follows: A = L+D+U where L and U are strictly lower and upper triangular and D is diagonal. Starting from some initial approximation x^0, the subsequent approximations are computed from

$Dx^{k+1} = b - (L + U)x^k$ (1.4)

This iteration is perfectly parallel. Each element of x can be computed in parallel. Putting it differently, the Jacobi iteration requires a matrix-vector multiplication followed by a SAXPY, both parallelizable. Fig. 1.17 shows the Jacobi algorithm computation on a heterogeneous computer.

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_34_0.png)

Figure 1.17: The Jacobi algorithm computation on a heterogeneous machine.

Implementing the Jacobi iterative algorithm on a heterogeneous machine can result in a significant acceleration over the sequential execution time because most of the work is done by the massively parallel GPU. The CPU processor must initialize computation before iterations start, and it keeps checking if the solution converged. Closely related to the Jacobi iterative method is the well-known method of Gauss-Seidel, but it is not as easily parallelizable as the Jacobi algorithm. If both methods converge, the Gauss-Seidel converges twice as fast as the Jacobi. Here, there is an interesting dilemma. Which of the two algorithms is preferred – the slower-converging Jacobi parallel algorithm or the faster-converging Gauss-Seidel method, that may not be as easy to parallelize and run on a heterogeneous machine. The traditional algorithm evaluation criteria may require some modification by adding parallelism as an important algorithm property.

## 1.6.4. Power Method

The third algorithm considered here is used for computing the leading eigenvalue and the corresponding eigenvector of a large matrix. The algorithm is called the power method and contains only two operations, as shown below.

- Initialize (x^0)
- 1. for k = 1, 2, ...
- 2. x^k = A x^(k-1)
- 3. x^k = x^k / max^k
- 4. test convergence
- 5. end

The power method algorithm.

The power method contains two operations; matrix-vector multiplication and vector normalization. In the normalization step, all elements of the vector x are divided by its largest absolute value component. Both computing steps can be executed in parallel by the GPU accelerator. The GPU computation includes only the initialization step plus stopping and printing the converged computations. These computations are minor compared with the parallel operations executed by the GPU. Except one initial transfer of data from the CPU to the GPU no other significant transfers are needed. Assuming that GPU computes the convergence test, it can notify the CPU by sending one bit if convergence is achieved.

## 1.6.5. Monte Carlo Methods

The last example comes from a large group of Monte Carlo methods. Monte Carlo methods have been applied to problems of physics, financial markets, analysis of queueing systems and engineering. Monte Carlo methods are favored in many high performance computing applications because they are computationally intensive but do not require substantial amounts of communication. They are also perfectly parallelizable. For the purpose of this chapter, the Monte Carlo method for evaluating integrals in multidimensional Euclidean space is considered. The integral is shown in Formula 1.5.

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_35_0.png)

Integral of a multidimensional function.

The problem is finding the integral of the function f defined in the d-dimensional Euclidean space. For a multidimensional case, there are no formulas similar to the trapezoidal rule or the Simpson's method used for functions of one variable. The Monte Carlo method for evaluating such an integral is as follows:

- a) enclose the region D in the parallelepiped whose volume is V,
- b) generate n random points inside the d-dimensional parallelepiped,
- c) count points that fall inside D. They are called hits.

Suppose that the total number of hits is H. Now the integral of the function $f$ can be estimated from equation 1.5.

$$\Theta = V \frac{H}{n}$$ (1.6)

Randomized estimate of the function $f$ integral in equation 1.5.

The described Monte Carlo algorithm is perfectly parallel because the location of each random point can be evaluated independently for all points in parallel. If the algorithm uses $n$ trials and $T$ threads (work items), each thread tests $n/T$ points. After finishing all trials, the threads add their number of individual hits. This is a classic example of the SPMD (Single Program Multiple Data) parallel program.

Monte Carlo methods have been used for optimization problems such as finding optimizers of functions, simulated annealing and genetic algorithms. An introduction to these applications can be found in the book [8].

## 1.6.6. Conclusions

An important historical note: In the 1970s Richard Hanson of Washington State University, with his colleagues C. Lawson, F. Krogh and D. Kincaid, developed and published standard optimized Basic Linear Algebra Subprograms (BLAS). BLAS have become building blocks for many software systems used in scientific and engineering applications [7]. Examples of BLAS operations are listed in Table 1.2.

Table 1.2: Examples of BLAS Level 1, 2 and 3.

| BLAS Level 1 | BLAS Level 2 | BLAS Level 3 |
| :--- | :--- | :--- |
| dotprod → x^T y | $y = Ax$ | $C = AB$ |
| SAXPY → ax + y | $y = \alpha x + \beta y$ | $C = A^T B$ |
| norm2 → ||x||^2 | $A = \alpha y^T + B$ | $C = \beta T$ |
| | $A = \alpha T^T A$ | $B = \alpha T^T A$ |

A complete list of BLAS and a description of Linear Algebra Package LAPACK, ScaLAPACK and Basic Linear Algebra Communication Subprograms can be found in [7]. The portable Parallel Linear Algebra library LAPACK is described in [9].

To sum up, it is evident that general purpose GPU (GPGPU) processing is applicable to a large majority of scientific and engineering numerical algorithms. Most of the numerical algorithms for scientific and engineering problems contain linear algebra building blocks, such as BLAS, whose computing is highly parallelizable. This creates confidence that heterogeneous computation can and will find wide application in scientific and engineering computation, where increasing the flops rates and shortening times to solution are important. A significant benefit is also the CPU+GPU computing superior scalability essential for solving large scale problems.

## 1.7. Benchmarking CGM

### 1.7.1. Introduction

Solving sets of linear algebraic equations Ax = b is a very common task in applied mathematics. For large general systems, the method of choice is often the classic Gaussian A = LU decomposition but with added sparse matrix techniques for storing data and pivoting strategies to minimize matrix fill-ins. In some scientific/engineering applications, the task of using the sparse matrix technology is significantly reduced because the solution algorithms are using the original matrix A. This happens if the equations matrix A is positive definite. For a system with a positive definite matrix A, the solution methods of choice are members of the Krylov algorithms such as the Conjugate Gradient Method (CGM). Please see section 1.6. CGM is an iterative algorithm but with a finite number of iterations n where n is the number of equations if the precise arithmetic could be used. In reality, it is expected that adequate approximations are achieved after a number of iterations much smaller than n.

### 1.7.2. Additional CGM Description

CGM has two distinct phases. The initial phase includes steps 1-5, and the iterative phase includes steps 6-10. In the initial phase computed are the initial residual vector r, the initial search direction vector p and a convergence test is applied in step 5. Steps 6 to 9 compute the new solution approximation x, the new residual vector r, and the new search direction p. Each iteration requires computing the matrix-vector product w = Ap whose computational complexity is O(n^2). All remaining computations have lower computational complexity O(n). They include two dot products and three SAXPY operations a x + y where a is a scalar and x, y are vectors. CGM method convergence depends on the matrix A condition number k_2(A) = lambda_max / lambda_min where lambdas are the eigenvalues of A. Among the many applications of CGM, one is used for magnetic resonance imaging that supports medical diagnosis [4]. In one version of the MRI process, the CGM method is used for solving very large sets of sparse linear algebraic equations [4]. In this application, the speed of providing required images is essential. Using heterogeneous computing may be very helpful or even necessary.

### 1.7.3. Heterogeneous Machine

The heterogeneous computer used to solve CGM contained CPU and devices as shown in Table 1.3.

### 1.7.4. Algorithm Implementation and Timing Results

The entire CGM iteration is computed in parallel on selected devices. This is a multi-kernel computation, since the CGM algorithm iteration contains several parallel linear algebra operations. Among them are the matrix/vector product, dot products and SAXPYs. Fig. 1.18 shows three execution times. Time is in seconds. N is the number of equations.
