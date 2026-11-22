
![](img/e827a1dffa5276576313dc41ef4c7c70_468_0.png)

![](img/e827a1dffa5276576313dc41ef4c7c70_468_1.png)

FIGURE 5.2 (a) The routing diagram for the parallel cascade sum method of forming partial sums. Zeros are brought in from the left as the vector of accumulators is shifted to the right. If only the total sum $x_8$ is required, then only the operations shown as full circles and bold lines need be performed. (b) Martin Oates' method of computing all partial sums.

method therefore requires

$\log_2 n$ additions with parallelism $n$ (5.13b)

giving operations' counts of

$s = n \log_2 n \quad q = \log_2 n \quad \bar{n} = n.$ (5.13c)

If we assume nearest-neighbour connectivity, $2^{l-1}$ unit routing operations are required at level $l$, giving a total of $1 + 2 + 4 + ... + n/2$ or

$n - 1$ routing operations with parallelism $n.$ (5.13d)

The formalism for the cascade method described above, which keeps the vector length at its maximum value of $n$ is appropriate for use on processor arrays, because the redundant additions by zero do not consume extra time. On a vector computer, however, less time is required if the redundant operations are omitted, and the vector length is reduced. In this case the method requires

$1$ addition with parallelism $n - 2^{l-1}, \quad \text{for } l = 1, 2, ..., \log_2 n$ (5.13e)

giving the operations' counts

$s = \log_2 n - n + 1 \quad q = \log_2 n \quad \bar{n} \simeq n[1 - (\log_2 n)^{-1}].$ (5.13f)

In the algorithm analyses made in §5.2.3 we will assume that the vector length is reduced in this way.

Every operation in the cascade partial sum algorithm has approximately a parallelism of $n$ (actually varying from $n-1$ to $n/2$ if the vector length is reduced). The total number of arithmetic operations, however, increased from $n-1$ for the sequential sum method to approximately $n \log_2 n$. The cost of increasing the parallelism from $1$ to $n$ has therefore been a substantial increase in the amount of arithmetic. For $n = 1024$, for example, the cascade partial sum method requires ten times the number of additions. On a serial computer that can only perform one addition at a time, it is obvious that the cascade partial sum method will never be worthwhile. On a processor array or a pipelined processor we must consider whether the increased performance that these processors obtain by performing $n$ additions in parallel is enough to outweigh the increase in the total amount of arithmetic (see §5.2.3).

The cascade partial sum algorithm simplifies considerably in the important special case in which only the single result of the *total sum* is required (in our case $x_n$). In figure 5.2 we have emphasised bold lines and full circles those routings and arithmetic operations that contribute to the calculation of $x_n$, and note that these are only a small fraction of the operations that are required for the calculation of all the partial sums. The calculations contributing to the total sum form a binary tree (with the appearance of a cascade), in which the number of operations and therefore the parallelism is halved at each level $l$ of the calculation. Assuming, for simplicity, that $n$ is a power of two, the number of operations for the cascade total sum method is

1 addition with parallelism $n2^{-1}$, for $l = 1, 2, ..., \log_2 n$ (5.14a)

The number of scalar additions in the algorithm is therefore

$\frac{n}{2} + \frac{n}{4} + ... + 2 + 1 = n - 1,$ (5.14b)

and we note that the cascade total sum algorithm has the same number of scalar operations as the sequential sum method, even though the reorganisation of the calculation into a binary tree has introduced the possibility of parallel operation. This total sum method is the algorithm normally referred to as the cascade sum method.

It has been pointed out by Martin Oates (private communication) that all partial sums can also be computed in a parallel fashion with approximately half the number of redundant arithmetic operations that are present in the original cascade partial sum method shown in figure 5.2(a). Martin Oates' variation is shown in figure 5.2(b). The partial sums are built up hierarchically. First, adjacent pairs are added, then pairs of these are combined to form all the partial sums of groups of adjacent four numbers, then these are combined in pairs to form sums of eight, and so on. At each level $n/2$ additions are performed in parallel, and there are $\log_2 n$ levels as before, giving operations' counts of

$s = (n/2)\log_2 n \quad q = \log_2 n \quad \bar{n} = n/2$ (5.14c)

compared with approximately $s = n\log_2 n$ additions in the original method.

There is, however, a programming problem with Oates' method, in that the routing or indexing at each level is not as regular as that for the original method. If a vector computer, such as a CRAY X-MP, is being used, although the operations at each level are independent they cannot all be performed with a single vector operation. They would have to be implemented as a sequence of 'scalar + vector' operations, thus not realising the full potential for parallel execution. For example, at the last stage of the calculation in figure 5.2(b), the scalar $x_4$ is added to the vector made up of the current values of the last four elements of the $d$ array. At the previous stage, two such operations must be executed in sequence, on vectors of length two, and so on.

If, however, a processor array such as the ICL DAP is being used, both shifting and masking are required to arrange that the correct components of the vectors are added. Clearly, the routing is much simpler in the original method. In any particular case, it would require a detailed analysis of many alternatives to decide whether the reduction in redundant arithmetic made up for the extra complexity of the program. Oates' method turns out to be a special case of a class of algorithms for the so called 'parallel prefix calculation' that have been described by Ladner and Fisher (1980). In the following section we will analyse the performance of the original method, and leave it as an exercise for the reader to calculate the effect of using the Oates' variation.

## 5.2.3 Relative performance

The performance of the cascade and sequential sum methods will now be compared using the $n_{1/2}$ method for analysis (§5.1.6). This model of computation assumes that there is an infinite memory, and that there are no memory bank conflicts. Although possibly violated in practice, the above assumptions give a good first basis for the choice of algorithm. A programmer responsible for evaluating sums on a real computer must, of course, give careful consideration to the properties of its memory.

We consider first the problem of finding only the total sum, and compare the sequential method with the cascade total sum method. Both these have the same amount of arithmetic, (n - 1) floating-point operations. However the cascade has fewer vector instructions ($\log_2 n$) than the sequential (n - 1). It is obvious, therefore, that if both algorithms are executed in the vector unit of a computer, then the cascade method will always be the best, because these are fewer vector start-ups. However, one may ask the question whether it might be better to execute the sequential method in the scalar unit, and thereby avoid suffering the vector start-up overhead altogether. The scalar unit has a slower asymptotic rate, and therefore there will be a break-even problem size, above which it will be better to use the cascade method in the vector unit and gain the benefit of its higher asymptotic performance, and below which it is better to avoid the vector start-up overhead by using the scalar unit, even though its asymptotic performance is lower. This comparison can be quantified by using equation (5.7), with s(n) = (n - 1), s(v) = (n - 1), q(v) = $\log_2 n$, whence the equation for the equal performance line is

$n_{1/2} = [R_{\infty}(n - 1) - (n - 1)]/\log_2 n$ (5.15a)

or

$n_{1/2}/n = (R_{\infty} - 1)(1 - n^{-1})/\log_2 n.$ (5.15b)

The algorithmic phase diagram corresponding to equation (5.15b) is given in figure 5.3(a) for a ratio of vector-to-scalar asymptotic speeds of $R_{\infty} = 2, 5, 10, 50, 100$. The diagram is interpreted as follows. Lines of constant $n_{1/2}$ lie at 45° to the axis, and the line for $n_{1/2} = 20$ corresponding to the CRAY-1 is shown. This computer has $R_{\infty} \approx 10$, and the intercept between
