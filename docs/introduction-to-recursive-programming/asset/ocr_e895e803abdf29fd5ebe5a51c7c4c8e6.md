general function of the input parameter n. In other words, it is easy to obtain the expressions on the right-hand side of the general diagram. However, in other problems it can be more complicated to describe the results of the recursive methods (e.g., through some formula), and therefore to figure out how to arrive at the solution given the results to the subproblems. In these cases a useful initial approach consists of analyzing the problem through concrete instances.

Consider the problem of adding the digits of some nonnegative integer n, and assume that we choose the decomposition that decreases the number of digits by a unit, where the least significant digit is dropped from the original integer. This information provides the elements on the left-hand side of the general diagram. However, the method’s output on the right-hand side can be complicated as a function of n. For example, one possible way to describe it is through the following summation:

```
\[ \sum_{i=0}^{\lfloor \log_{10} n \rfloor} [ (n/10^i)\%10 ]. \quad (2.2) \]
```

Although we could use the formula to derive the recursive cases, we will proceed by analyzing concrete instances of the problem. For example (we can discard using the method’s name in the results column, and when labeling the arrows, for the sake of simplicity):

![](bbox=[0.25, 0.54, 0.75, 0.67])

or

![](bbox=[0.25, 0.71, 0.75, 0.84])

It is easy to see in these diagrams that we can obtain the result of the method by adding the last (underlined) digit of the original number to the output of the subproblem.