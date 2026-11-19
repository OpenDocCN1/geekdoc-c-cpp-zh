![](bbox=[0.25, 0.1, 0.75, 0.23])

However, this decomposition leads to a linear-recursive algorithm instead of a tail-recursive one, since the result of the subproblem needs to be multiplied by n. The previous diagram is not useful in this case because it has not taken into account the fact that the goal is to develop a tail-recursive method, where the result of a subproblem needs to be identical to the output of the original problem. Firstly, the decomposition needs to be modified since g(n, p) ≠ g(n - 1, p). If we wish to decrease the size of the problem by a unit, then we must use another expression for the second argument. For example, g(n, p) = g(n - 1, q), where q is just a dummy variable that represents an expression involving the input parameters n and p. The goal will be to determine q, which we can find by building an alternative, but similar, diagram:

| Recursive rule | Expressions |
| :--- | :--- |
| f(n, p) | = p · n! |
| || => q = p · n |
| f(n - 1, q) | = q · (n - 1)! |

The first thing is to notice that all of the terms in the diagram are equal: g(n, p) = p · n! is the definition of the general function, while g(n, p) = g(n - 1, q) would be the tail-recursive rule. Applying the definition to g(n - 1, q) naturally yields g(n - 1, q) = q · (n - 1)!. Finally, the formulas on the right column must also be equal, and can be used to solve for q. In this case we have:

```
p · n! = q · (n - 1)!
```

which implies that q = p · n. Finally, the function is defined as follows:

```
g(n, p) = { p if n = 0,
            g(n - 1, p · n) if n > 0,
          }
```

which corresponds to the method `factorial_tail(n, p)` in Listing 11.4 (f(n) = g(n, 1) would be the wrapper function). In this case, the pa-