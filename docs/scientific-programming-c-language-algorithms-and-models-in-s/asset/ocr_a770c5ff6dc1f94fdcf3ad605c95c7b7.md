This expression contains an explicit dependency on \(x\), or better on the choice of the threshold. By averaging over all possible choices of the threshold, we obtain an estimate of the average time \(T(N)\). Consider the threshold is chosen randomly amongst the \(N\) elements, the \(xN\) elements that end up inside the first subvector may assume values from \(1\) to \(N\) with equal probability\(^3\), i.e., \(x\) is uniformly distributed in the interval \([0, 1]\). Therefore, the average number of operations required to sort a vector of \(N\) data using the quicksort function of Listing 15.4 can be obtained by solving the following equation:

```
\(T(N) = \int_0^1 T_x(N) dx = c_1 + c_2 N + c_3 \int_0^1 x(1-x) dx N + \quad\)
\(+ \int_0^1 T(xN) dx + \int_0^1 T((1-x)N) dx = \quad\)
\(= c_1 + c_2 N + \frac{c_3}{6} N + \frac{2}{N} \sum_{z=N_{min}}^{N-1} T(z) , \quad (15.3)\)
```

with the initial condition \(T(N_{min}) = n_1\). The limits of the sum in (15.3) reflect the fact that the quicksort function with an input of size \(N\) can make recursive calls only with input sizes between \(N_{min}\) and \(N - 1\). The solution of the equation (15.3) is of the type

```
\(T(N) = a + b N + c N \log(N) , \quad (15.4)\)
```

with \(c = 2c_2 + c_3/3\). For large \(N\) the third term in Eq. (15.4) clearly dominates the others.

A sorting algorithm with an execution time that grows like \(N \log(N)\) is the best possible. The gain with respect to Insertion sort (whose execution time grows like \(N^2\)) is due to the use of the D&C strategy and the recursion. The gain is enormous: while an average PC with a clock frequency of some GHz using Insertion sort takes almost half an hour to sort \(10^6\) data, the same computer manages to do the same job in 5 seconds with Quicksort!