Listing 6.8 implements Karatsuba's method, which contains an auxiliary function that computes the number of bits of the binary representation of a nonnegative integer n (which is equal to \(\lfloor \log_2 n \rfloor + 1\), for \(n \ge 1\)). The size of the problem can be \(\min(b_x, b_y)\). Thus, the base cases can check if the inputs are equal to zero or one, which lead to trivial results. The recursive case implements (6.4), using three recursive calls.

Regarding its efficiency, consider that both inputs have the same number of bits n, which is a power of two (i.e., n = 2^k). We can make this assumption since it is always possible to append 0 leading bits to the input integers until the assumption is satisfied. In that case, the running time of the algorithm is characterized by:

```
T(n) = \begin{cases} 1 & \text{if } n \le 1, \\ 3T(n/2) + cn + d & \text{if } n > 1. \end{cases}
```

The term cn + d is due to additions, subtractions, shift operations, and calls to number\_of\_bits, which are carried out in linear time with respect to n. Applying the master theorem, T(n) \in \Theta(n^{\log_2 3}) = \Theta(n^{1.585...}). Thus, the method is more efficient than the approach related to (6.3), whose computational cost is described by:

```
T(n) = \begin{cases} 1 & \text{if } n \le 1, \\ 4T(n/2) + cn + f & \text{if } n > 1. \end{cases}
```

where T(n) \in \Theta(n^2).

Karatsuba's algorithm computes less multiplications (which correspond to recursive calls) than the school method, but performs more additions and subtractions. In practice, the algorithm will be quicker for large values of n. However, if n is small, the extra operations may make it run slower than the traditional approach. In any case, the method is noteworthy since it is able to reduce the number of multiplication operations, which are considerably more costly than additions or subtractions.

# 6.5 MATRIX MULTIPLICATION

Two matrices can be multiplied by partitioning them into block matrices as described in Section 2.4. We will now examine a straightforward divide and conquer recursive method that requires n^3 elementary (number) multiplications in order to compute the product of two n x n matrices (defined through the NumPy package). In addition, we will cover Strassen's algorithm, which is able to obtain the result using approximately n^2.8 basic scalar multiplications.