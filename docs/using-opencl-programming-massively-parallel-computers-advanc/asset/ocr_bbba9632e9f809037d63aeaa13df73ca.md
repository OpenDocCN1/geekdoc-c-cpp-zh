+   - a) enclose the region D in the parallelepiped whose volume is V,
+   - b) generate n random points inside the d-dimensional parallelepiped,
+   - c) count points that fall inside D. They are called hits.

Suppose that the total number of hits is H. Now the integral of the function $f$ can be estimated from equation 1.5.

```
$$\Theta = V \frac{H}{n}$$ (1.6)
```

Randomized estimate of the function $f$ integral in equation 1.5.

The described Monte Carlo algorithm is perfectly parallel because the location of each random point can be evaluated independently for all points in parallel. If the algorithm uses $n$ trials and $T$ threads (work items), each thread tests $n/T$ points. After finishing all trials, the threads add their number of individual hits. This is a classic example of the SPMD (Single Program Multiple Data) parallel program.

Monte Carlo methods have been used for optimization problems such as finding optimizers of functions, simulated annealing and genetic algorithms. An introduction to these applications can be found in the book [8].

# 1.6.6. Conclusions

An important historical note: In the 1970s Richard Hanson of Washington State University, with his colleagues C. Lawson, F. Krogh and D. Kincaid, developed and published standard optimized Basic Algebra Linear Algebra Subprograms (BLAS). BLAS have become building blocks for many software systems used in scientific and engineering applications [7]. Examples of BLAS operations are listed in Table 1.2.

Table 1.2: Examples of BLAS Level 1, 2 and 3.

| BLAS Level 1 | BLAS Level 2 | BLAS Level 3 |
| :--- | :--- | :--- |
| dotprod \(\rightarrow x^T y\) | $y = Ax$ | $C = AB$ |
| SAXPY \(\rightarrow ax + y\) | $y = \alpha x + \beta y$ | $C = A^T B$ |
| norm2 \(\rightarrow ||x||^2\) | $A = \alpha y^T + B$ | $C = \beta T$ |
| | $A = \alpha T^T A$ | $B = \alpha T^T A$ |

A complete list of BLAS and a description of Linear Algebra Package LAPACK, ScaLAPAC and Basic Linear Algebra Communication Subprograms can be found in [7]. The portable Parallel Linear Algebra library LAPACK is described in [9].

To sum up, it is evident that general purpose GPU (GPGPU) processing is applicable to a large majority of scientific and engineering numerical algorithms. Most of the numerical algorithms for scientific and engineering problems contain linear algebra building blocks, such as BLAS, whose computing is highly parallelizable. This creates confidence that heterogeneous computation can and will find wide application in scientific and engineering computation, where increasing the flops rates and shortening times to solution are important. A significant benefit is also the CPU+GPU computing superior scalability essential for solving large scale problems.