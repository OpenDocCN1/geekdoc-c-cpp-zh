# 1.6.1. Accelerating Scientific/Engineering Applications

Computational linear algebra has been regarded as the workhorse for applied mathematics in nearly all scientific and engineering applications. Software systems such as Linpack have been used heavily by supercomputer users solving large-scale problems.

Algebraic linear equations solvers have been used for many years as the performance benchmark for testing and ranking the fastest 500 computers in the world. The latest (2010) TOP500 champion, is a Chinese computer, the Tianhe-1A.

The Tianhe supercomputer is a heterogeneous machine. It has 14336 Intel Xeon CPUs and 7168 NVIDIA Tesla M2050 GPUs.

The champion's Linpack benchmark performance record is about 2.5 petaflops (2.5×10 to the power 15 floating point operations per second). Such impressive speed has been achieved to a great extent by using massively parallel GPU accelerators. An important question arises: do commonly used scientific and engineering solution algorithms contain components that can be accelerated by massively parallel devices? To partially answer this question, this section of the book considers several numerical algorithms frequently used by scientists and engineers.

# 1.6.2. Conjugate Gradient Method

The first algorithm, a popular method for solving algebraic linear equations, is called the conjugate gradient method (CG or CGM) [6].

```
x^(0) ∈ R^n given
1. x := x^(0)
2. r := b - Ax
3. p := r
4. α := ||r||^2
5. while α > tol^2:
6.   λ := α/(p^TAp)
7.   x := λp
8.   r := r - λAp
9.   p := r + (||r||^2/α)p
10.  α := ||r||^2
11. end
```

The CGM algorithm solves the system of linear equations Ax = b where the matrix A is positive definite. Every iteration of the CGM algorithm requires one matrix-vector multiplication Ap, two vector dot products:

```
dp = x^T y = \(\sum_{i=0}^{n-1} x_i y_i\) (1.3)
```

and three SAXPY operations z = ax + y, where x, y and z are n-component vectors and α is a scalar number. The total number of flops (floating point operations) per