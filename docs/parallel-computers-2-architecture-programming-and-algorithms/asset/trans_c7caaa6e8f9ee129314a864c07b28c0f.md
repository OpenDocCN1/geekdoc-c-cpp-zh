

on the ICL DAP using the broadcast facility (see §3.4.2). The SUM function in statement (5.35c) can also be optimised using bit-level algorithms.

## 5.4 三对角线性方程组

Tridiagonal systems form a very important class of linear algebraic equations. They occur repeatedly as finite-difference approximations to differential equations with second derivatives: for example, simple harmonic motion and the Helmholtz, Laplace, Poisson and diffusion equations. Consequently efficient methods for the solution of such equations lie at the heart of many important numerical algorithms for the solution of the above equations: for example line-iterative methods such as ADI and SOR, and the rapid FACR and Buneman direct methods for the solution of certain classes of these equations. Some of these methods will be discussed later in §5.6. Unfortunately many of the techniques, for example Gaussian elimination, that have proved most effective on serial computers are sequential algorithms and therefore unsuitable for use on parallel computers. In this section we discuss the problem of introducing parallelism into these methods and alternatively the adoption of new algorithms, such as cyclic reduction, that are inherently more parallel. In developing these techniques we can use much of the experience gained during the study of vectorising recurrences in §5.2.

The solution of tridiagonal systems of equations has been quite widely discussed in the literature. Methods for vector computers are given by Stone (1973, 1975), Lambotte and Voigt (1975), Swarztrauber (1979a,b), Kershaw (1982), Kascic (1984b), Gentzsch (1984) and Schönaur (1987). On the other hand, methods suitable for parallel implementation on MIMD computer systems are given by Evans (1980), Kowalik and Kumar (1985) and Wang (1985).

## 5.4.1 高斯消元法

The general tridiagonal set of linear algebraic equations may be written as:

![](img/e827a1dffa5276576313dc41ef4c7c70_486_0.png)

or in matrix-vector notation:

$\mathbf{Ax} = \mathbf{k}$. (5.38)

The Gaussian elimination algorithm may be stated as follows:

### (i) Forward elimination

$w_1 = c_1 / b_1,$
$w_i = c_i / (b_i - a_i w_{i-1}), \quad i = 2, 3, ..., n - 1, \quad (5.39a)$
$e_i = w_i / c_i \quad (5.39b)$

and

$g_1 = k_1 / b_1,$
$g_i = (k_i - a_i g_{i-1}) / (b_i - a_i w_{i-1}), \quad i = 2, 3, ..., n, \quad (5.39c)$

or

$g_i = (k_i - a_i g_{i-1}) e_i, \quad (5.39d)$

or

$g_i = (k_i - a_i g_{i-1}) w_i / c_i. \quad (5.39e)$

### (ii) Back substitution

$x_n = g_n,$
$x_i = g_i - w_i x_{i+1}, \quad i = (n - 1), (n - 2), ..., 1. \quad (5.39f)$

In the forward elimination stage two auxiliary vectors are computed, w and e, which are functions only of the coefficients in the matrix A. These vectors are the coefficients in the triangular decomposition of A into the product of a lower triangular matrix L and an upper triangular matrix U:

$\mathbf{A} = \mathbf{LU}$ (5.40)

where

![](img/e827a1dffa5276576313dc41ef4c7c70_487_0.png)

Using this decomposition the solution of equation (5.37) for a particular right-hand side, k, can be expressed in two stages:

$Lg = k, \quad (5.41a)$
$Ux = g. \quad (5.41b)$

Hence Ax = LUx = Lg = k as required. The forward elimination stage (5.39d) is the expression in component form of equation (5.41a) and the back substitution stage, equation (5.39f), is the expression of equation (5.41b). During this process g may overwrite k and the solution x may overwrite g, hence no extra storage is implied by the appearance of the intermediate vector g.

If the auxiliary vectors are not precalculated we evaluate equations (5.39a) and (5.39c) together, followed by equation (5.39f). The denominator $(b_i - a_i w_{i-1})$ is only evaluated once, and a total of 8n scalar arithmetic operations are required. However, if several equations are to be solved with the same left-hand-side matrix A but different right-hand-side vectors k, the number of operations can be reduced to 5n if the two auxiliary vectors w and e are precalculated and stored. In this case we use equations (5.39a) and (5.39b) in a preliminary calculation, and equations (5.39d) and (5.39f) to obtain the solution for each right-hand side. If only the one vector, w, is precalculated, equation (5.39b) is omitted and equations (5.39e) and (5.39f) are used. The number of scalar arithmetic operations increases to 6n but, of course, storage is saved. If the tridiagonal system arises from the finite difference of a second derivative on a regular mesh, then $a_i = c_i = 1$. In this case $e_i = w_i$ and the algorithm simplifies considerably:

$w_1 = c_1 / b_1,$
$w_i = (b_i - w_{i-1})^{-1}, \quad i = 2, 3, ..., n - 1; \quad (5.42a)$
$g_1 = k_1 / b_1,$
$g_i = (k_i - g_{i-1}) w_i, \quad i = 2, 3, ..., n; \quad (5.42b)$
$x_n = g_n,$
$x_i = g_i - w_i x_{i+1}, \quad i = n - 1, n - 2 ..., 1. \quad (5.42c)$

The scalar operations are now reduced to 6n without precalculation and 4n with precalculation of the single vector w.

The three loops (5.39a, c, f) or (5.42) of the Gaussian elimination algorithm are all sequential recurrences that must be evaluated one term at a time. Hence the parallelism of the algorithm is 1. This, together with the fact that vector elements are references with unit increment and that the number of arithmetic operations is minimised, makes the algorithm ideally suited to serial computers. Equally, the absence of any parallelism prevents the algorithm from taking any advantage of the parallel hardware features on a computer. Hence the algorithm is most unsuitable for solving a single tridiagonal system of equations on a parallel computer.

However, if one is faced with solving a set of m independent tridiagonal systems (say m = 64), as frequently occurs in the solution of PDEs (see §5.6), then Gaussian elimination will be the best algorithm to use on a parallel computer. In this case all m systems would be solved in parallel by changing all variables in the algorithm into vectors of length m running across the tridiagonal systems. For example the variable $w_i$ would become the vector $\{w_{i,k}, k=1, ..., m\}$ where $w_{i,k}$ is the value of $w_i$ in the $k$th tridiagonal system. When this is done, all the scalar operations in equations (5.39) become vector operations with vector length m. All statements vectorise fully, and the maximum vector performance is obtained. We thus obtain both the minimum number of arithmetic operations (by the choice of the Gaussian procedure) and the maximum parallelism. We note that normally these two aims cannot be satisfied simultaneously (see e.g. §5.2 on recurrences). The main disadvantage of this method is that the total storage required increases m-fold compared with solving the tridiagonal systems one at a time. The choice between these two alternatives is discussed further in §5.4.4.

## 5.4.2 递归加倍法

Several methods have been proposed to introduce parallelism into the sequential Gaussian algorithm, notably the recursive doubling algorithm of Stone (1973). We will describe a variation of his improved algorithm (Stone 1975). The performance of several of these algorithms on the CDC STAR 100 pipelined computer is given by Lambiotte and Voigt (1975). Another comparison, between algorithms on the CDC 7600 and CDC STAR 100, is given by Madsen and Rodriguez (1976).

An examination of the Gaussian algorithm given in equations (5.39a, d, f) or in equations (5.42) shows that the algorithm consists of three recurrences. The recurrences for $g_i$ and $x_i$ are both linear and first-order; they may therefore be evaluated by cyclic reduction using the method for the general linear first-order recurrence given in §5.24. No further discussion is required. The recurrence for $w_i$, although also a two-term recurrence, is nonlinear since it relates $w_i$ to $(b_i - a_i w_{i-1})^{-1}$. Cyclic reduction cannot therefore be directly applied to introduce parallelism into this recurrence. It may however be applied after some transformations.

The recurrence for $w_i$ is:

$w_1 = c_1/b_1, \qquad w_i = c_i/(b_i - a_i w_{i-1}), \quad i=2, 3, ..., n-1. \tag{5.43a}$

If we now let

$w_i = y_i/y_{i+1} \tag{5.43b}$

and rearrange, we have

$a_i y_{i-1} + b_i y_i + c_i y_{i+1} = 0, \quad i=2, 3, ..., n-1, \tag{5.44a}$

with

$y_1 = 1, \qquad y_2 = -c_1/b_1. \tag{5.44b}$

Equation (5.44a), not surprisingly, is the homogeneous form of the original equations. It is a linear second-order (or three-term) recurrence. Hence the problem of finding $w_i$ is the same as the problem of solving the original equations. In §5.4.3 we will show how to use cyclic reduction directly to solve such recurrences. The recursive doubling algorithm, although it uses cyclic reduction, proceeds somewhat differently, as we now show.

For the sake of genericity we will solve the second-order recurrence:

$a_i y_{i-1} + b_i y_i + c_i y_{i+1} = k_i. \tag{5.45a}$

Equation (5.45a) can be expressed as follows:

$\begin{pmatrix} y_i \\ y_{i+1} \end{pmatrix} = \begin{pmatrix} 0 & 1 \\ -a_i/b_i & -c_i/b_i \end{pmatrix} \begin{pmatrix} y_{i-1} \\ y_i \end{pmatrix} + \begin{pmatrix} 0 \\ k_i/c_i \end{pmatrix} \tag{5.45b}$

or as

$\mathbf{v}_i = \mathbf{Q}_i \mathbf{v}_{i-1} + \mathbf{h}_i, \quad i=2, 3, ..., n-1, \tag{5.45c}$

where

$\mathbf{v}_i = \begin{pmatrix} y_i \\ y_{i+1} \end{pmatrix} \quad \mathbf{Q}_i = \begin{pmatrix} 0 & 1 \\ -a_i/b_i & -c_i/b_i \end{pmatrix}, \quad \mathbf{h}_i = \begin{pmatrix} 0 \\ k_i/c_i \end{pmatrix} \tag{5.45d}$

with

$\mathbf{v}_1 = \begin{pmatrix} 1 \\ -c_1/b_1 \end{pmatrix}$

Equation (5.45c) is a linear first-order recurrence for the vector $\mathbf{v}_i$ of the

