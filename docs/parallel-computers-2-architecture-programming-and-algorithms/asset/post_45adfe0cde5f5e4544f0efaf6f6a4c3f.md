
the programming environment (computer hardware, system software and compiler facilities) is described by the parameter pair \((r_\infty, s_{1/2})\) and the algorithm itself is described by the triplet \((s, q, \bar{E})\). As in the case of simd computing, the value of \(r_\infty\) cancels when comparing the performance of two mimd algorithms on the same computer. That leaves the value of \(s_{1/2}\) as the computer parameter that determines the choice of the best mimd algorithm.

Comparing equations (5.9) and (5.10) with (5.2) and (5.4a), one can see the analogy between simd and mimd computation. The grain of a segment, s, or more correctly \(s/E_p\), is analogous to vector length, n; and the overhead of synchronisation, measured by \(s_{1/2}\), is analogous to the half-performance length, \(n_{1/2}\). Similarly, mimd algorithms can be compared using algorithmic phase diagrams.

It is shown in §1.3.6, and it is obvious from the above analogy, that the grain size of a work segment must exceed \(s_{1/2}\) if the average processing rate of the segment is to exceed 50% of the maximum (we assume \(E_p \approx 1\)).

Because the cost of communication between instruction streams is often high in mimd systems, values of \(s_{1/2}\) tend to be quite large, often several hundred or thousand floating-point operations. It is important, therefore, to divide a mimd algorithm into large independent blocks of code which are given to different instruction streams, thereby obtaining very large values of s. This can often be best achieved by the parallel execution of different cases of the outermost DO loop, and is therefore called parallelisation at the outermost level of the program. This philosophy of programming is in sharp contrast to simd programming, in which it is the innermost DO loops of a program that are parallelised by being replaced with vector instructions. Unfortunately, parallelisation at the outermost level requires overall knowledge of the structure of the program, and is much more difficult to automate than the vectorisation of single or double DO loops, which can be done by a local examination of the program near the loops. Consequently, the parallelisation of a program for mimd computation is likely to require much more programmer intervention than the vectorisation of a program for simd computation, and might even necessitate the complete restructuring of the whole program.

## 5.2 RECURRENCES

A recurrence is a sequence of evaluations in which the value of the latest term in the sequence depends on one or more of the previously computed terms. Such recurrences pervade numerical analysis: in the solution of linear equations by Gaussian elimination; in all matrix manipulations that require the inner product of vectors; in all iterative methods, because a better approximation to a solution is calculated from previous approximations; in all solutions of ordinary differential equations in time because values at one time depend on those found at earlier times; and in marching methods for the solution of differential equations in space.

The evaluation of a recurrence presents a special problem for a parallel computer because the definition itself is given in terms of sequential evaluation, and it would appear that only one term could be evaluated at a time, giving no scope for parallel evaluation. Needless to say the problem can be rephrased (at the expense of introducing extra arithmetic operations) so as to allow parallel evaluation and we shall explain this first in terms of the simple problem of evaluating the partial sums of a sequence of numbers (§5.2.1 and §5.2.2). In the final section (§5.2.3) we consider the introduction of parallelism—to that is to say the vectorisation of—the general linear first-order recurrence. Parallel algorithms for solving recurrences are also described by Kogge and Stone (1973) and Ladner and Fisher (1980).

### 5.2.1 Sequential sum

The general linear first-order recurrence can be expressed as the evaluation of the sequence x_j from the recurrence relation

```
x_j = a_j x_{j-1} + d_j, for j = 1, 2, ..., n,
(5.11a)
```

given the values of x_0, a_1, ..., a_n and d_1, ..., d_n. There is no loss of generality, and considerable convenience, if we assume x_0 = a_1 = 0. This can be done if we redefine d_1 as d_1 + a_1 x_0, and this will now be assumed.

As a special case of the above (a_j = 1) we consider first the evaluation of the partial sums x_j defined by

```
x_j = \sum_{k=1}^j d_k, for j = 1, 2, ..., n,
(5.11b)
```

where x_j is the sum of the first j numbers in the sequence d_1, ..., d_n.

The partial sums may be evaluated simply from the recurrence

```
x_j = x_{j-1} + d_j, for j = 1, 2, ..., n.
(5.11c)
```

This sequential sum method of evaluation may be realised with (n-1) additions by the obvious FORTRAN code:

```
X(I) = B(1)
DO 1 J = 2, N
    X(J) = X(J-1) + B(J)
1   CONTINUE
(5.12a)
```

The relationship between the data storage pattern, arithmetic operations and time may be shown in a routing diagram. Such a diagram is shown for

![](img/e827a1dffa5276576313dc41ef4c7c70_466_0.png)

FIGURE 5.1 The routing for the sequential sum method for forming all the partial sums of eight numbers, \(x_i = \sum_{k=1}^i d_k, i = 1, ..., 8\). The vertical axis is time, the horizontal axis is storage location or processing element number. Routing of data across the store is indicated by an arrow.

this algorithm in figure 5.1 for the case \(n = 8\). The sequence of evaluations takes place from the bottom moving upwards; operations that can be evaluated in parallel are shown on the same horizontal level. It is clear that at each time level only one operation can be performed (parallelism = 1), and we say that the sequential sum algorithm has

```
\(n - 1 \text{ additions with parallelism 1.}\) (5.12b)
```

and the operations' counts are

```
\(s = n - 1 \quad q = n - 1 \quad \bar{E} = 1.\) (5.12c)
```

In order to quantify the routing, we suppose that the horizontal axis in figure 5.1 indicates the relative location of the data in the memory of a serial or pipelined computer, or in the case of a processor array the processing element number. Variables in the same horizontal position do not necessarily overwrite each other. If overwriting is not required, such variables may be stored in different locations in the same row of a processor array, or in a different sequence of locations in a serial or pipelined computer.

A unit parallel routing operation is defined as a shift of all elements of an array in parallel to a set of neighbouring PEs. In the simplest case of nearest-neighbour connectivity in a one-dimensional processor array, this can be to shift all elements one PE to the right or one PE to the left. In a two-dimensional processor array such as the ICL DAP, a unit parallel routing can shift all elements of a two-dimensional data matrix, which is mapped over the processor array, to their nearest-neighbour PEs to the north, south, east or west. In a processor array, storage after a parallel operation may be suppressed according to the state of an activity bit in each PE. Thus the number of elements actually shifted after a parallel routing operation is under program control. We refer to the number of elements actually shifted (i.e. the usefulness of the parallel shift operation) as the parallelism of the routing operation.

Inspection of figure 5.1 shows that the sequential sum algorithm requires a routing of one unit to the right at each time level. Only one number (the value of the sum accumulated so far) is involved in the shift, hence the parallelism is 1. This is confirmed by the fact that there is only one slanting arrow, indicating a shift of one number, at each time level. The complete algorithm therefore requires

n - 1 routing operations with parallelism 1. (5.12d)

### 5.2.2 Cascade sum

The alternative parallel approach to the evaluation of partial sums is most easily understood from the routing diagram for the algorithm. This is shown in figure 5.2(a) for the case n = 8, and the algorithm is called the cascade partial sum method. A set of n accumulator registers is first loaded with the data to be summed. At level one, a copy of the accumulators is shifted one place to the right and added to the unshifted accumulators in order to form the sum of the data in adjacent pairs. At the next level, the process is repeated but with a shift of two places to the right, thereby producing sums of groups of four numbers. As the shifts are made, zeros are brought in from the left as required. In general, at the lth time level a shift of 2^l places is made and at level l = log2n the accumulators contain the required partial sums.

The cascade partial sum method may be expressed in an obvious vector FORTRAN-like method by:

```
X = D
DO I = L - 1, 1, LOG2N
    X = X + SHIFTR(X, 2**(L-1))
```

where X and D are vectors of n elements, + is a parallel addition over the n elements, and SHIFTR(X, L) is a vector function that places a copy of X shifted L storage locations to the right into the temporary vector SHIFTR. The elements of the vector X are not disturbed. The cascade partial sum
