Boolean function that solves the problem will therefore have two string input parameters. If their lengths are different the algorithm can return False immediately in a base case. Thus, the challenge lies in solving the problem when they have the same length, which would constitute its size.

# 5.1.2.1 Linear-recursive algorithm

The smallest instance therefore corresponds to two empty strings, where the result is obviously True. In this section we will assume that there are no additional base cases, which leads to a linear-recursive function. In particular, the decomposition can decrease the size of the problem by a unit. This implies discarding one character (located at the same position) from each input string. Omitting the first one leads to the following recursive diagram, where s and t are two input strings of length n:

![](bbox=[0.19, 0.43, 0.8, 0.58])

Clearly, the method has to check that the first characters are the same, and that the remaining substrings are also identical through a recursive call. The Boolean function is therefore:

```
f(s, t) = \begin{cases} \text{false} & \text{if } \text{length}(\mathbf{s}) \neq \text{length}(\mathbf{t}), \\ \text{true} & \text{if } n = 0, \\ (s_0 = t_0) \wedge f(\mathbf{s}_{1..n-1}, \mathbf{t}_{1..n-1}) & \text{if } n > 0, \end{cases}
```

Listing 5.3 shows the corresponding code, which describes a linear-recursive function.

# 5.1.2.2 Tail-recursive algorithm

Similarly to the example in Section 5.1.1, we can force a short-circuit evaluation by considering an additional base case. In particular, an algorithm can return False as soon as it detects two different characters