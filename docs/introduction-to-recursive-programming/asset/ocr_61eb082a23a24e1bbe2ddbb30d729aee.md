# Listing 4.1 Power function in linear time for nonnegative exponents.

```
def power__linear(b, n):
    if n == 0:
        return 1
    else:
        return b * power__linear(b, n - 1)
```

where \(f(b, n) = b^n\) is naturally a function of the two parameters \(b\) and \(n\). It is apparent that if we assume to know the solution to \(f(b, n-1) = b^{n-1}\), then all we need to do in the recursive case is multiply it times \(b\) in order to obtain \(b^n\). Together with the base case, the function can be implemented as shown in Listing 4.1.

It is an example of linear recursion since there is only one function call in the recursive case, and the recursive call is not the last operation that the algorithm performs in the recursive case. Even though the function call is the last element in the expression (in line 5), the method first evaluates it, and then it processes it, multiplying the result times \(b\). Thus, the function is not tail-recursive. It is also important to note that the function does not need a base case when \(n = 1\), since it would be redundant. Finally, the computational complexity of this algorithm is linear with respect to \(n\). In particular, the runtime can be defined through:

\(T(n) = \begin{cases} 1 & \text{if } n = 0, \\ T(n-1) + 1 & \text{if } n > 0, \end{cases}\) (4.1)

where \(T(n) = n + 1 \in \Theta(n)\).

If the problem statement allowed negative integer exponents as well, the size of the problem would be the absolute value of \(n\). In this variant the base case also occurs when \(n = 0\), and the recursive case is identical if \(n > 0\). When \(n\) is negative the decomposition needs to reduce the size of the problem, ensuring that the corresponding subproblem gets closer to the base case. Thus, for this recursive case we need to increment \(n\). The diagram that illustrates the thought process would be: