# Listing 11.6 Tail-recursive base conversion function and wrapper method.

```
1 def decimal_to_base_tail(n, b, p, s):
2     if n == 0:
3         return s
4     else:
5         return decimal_to_base_tail(n // b, b, 10 * p,
6             s + (n % b) * p)
7
8 def decimal_to_base_tail_wrapper(n, b):
9     return decimal_to_base_tail(n, b, 1, 0)
```

# Listing 11.7 The Ackermann function implemented in Python.

```
1 def ack(m, n):
2     if m == 0:
3         return n + 1
4     elif n == 0:
5         return ack(m - 1, 1)
6     else:
7         return ack(m - 1, ack(m, n - 1))
```

An analogous tail-recursive function would have to simulate the iterations of the while loop by using function calls. The variables (and parameters) of the iterative version would be parameters in the recursive algorithm, and the recursive function call would need to capture how they are updated inside the iterative loop (lines 5–7). Finally, the base case is reached when n = 0, where the method can return s, since it will hold the final result. Listing 11.6 contains the tail-recursive function, together with a wrapper method in order to initialize p to one and s to zero. Note how the arguments in the recursive call reflect the variable updates of the iterative algorithm inside the loop.

Although the tail-recursive functions in Listings 11.4 and 11.6 are obviously recursive, this way of constructing them is in accordance with the imperative programming paradigm, which focuses on the variables and parameters that determine the state of the program. Observe that the approach does not rely on problem decomposition or induction in order to develop the methods. Instead, the recursive algorithms simply mimic the iterative versions. The resulting algorithms can therefore be confusing to other programmers who might try to understand the code from a problem decomposition perspective. In addition, due to the disad-