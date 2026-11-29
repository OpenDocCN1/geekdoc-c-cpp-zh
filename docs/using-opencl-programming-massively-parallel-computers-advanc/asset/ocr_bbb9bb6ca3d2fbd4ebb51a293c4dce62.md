not be as easy to parallelize and run on a heterogeneous machine. The traditional algorithm evaluation criteria may require some modification by adding parallelism as an important algorithm property.

# 1.6.4. Power Method

The third algorithm considered here is used for computing the leading eigenvalue and the corresponding eigenvector of a large matrix. The algorithm is called the power method and contains only two operations, as shown below.

+   Initialize (x^0)
+   1. for k = 1, 2, ...
+   2. x^k = A x^(k-1)
+   3. x^k = x^k / max^k
+   4. test convergence
+   5. end

The power method algorithm.

The power method contains two operations; matrix-vector multiplication and vector normalization. In the normalization step, all elements of the vector x are divided by its largest absolute value component. Both computing steps can be executed in parallel by the GPU accelerator. The GPU computation includes only the initialization step plus stopping and printing the converged computations. These computations are minor compared with the parallel operations executed by the GPU. Except one initial transfer of data from the CPU to the GPU no other significant transfers are needed. Assuming that GPU computes the convergence test, it can notify the CPU by sending one bit if convergence is achieved.

# 1.6.5. Monte Carlo Methods

The last example comes from a large group of Monte Carlo methods. Monte Carlo methods have been applied to problems of physics, financial markets, analysis of queueing systems and engineering. Monte Carlo methods are favored in many high performance computing applications because they are computationally intensive but do not require substantial amounts of communication. They are also perfectly parallelizable. For the purpose of this chapter, the Monte Carlo method for evaluating integrals in multidimensional Euclidean space is considered. The integral is shown in Formula 1.5.

![](bbox=[0.25, 0.76, 0.85, 0.8])

Integral of a multidimensional function.

The problem is finding the integral of the function f defined in the d-dimensional Euclidean space. For a multidimensional case, there are no formulas similar to the trapezoidal rule or the Simpson's method used for functions of one variable. The Monte Carlo method for evaluating such an integral is as follows: