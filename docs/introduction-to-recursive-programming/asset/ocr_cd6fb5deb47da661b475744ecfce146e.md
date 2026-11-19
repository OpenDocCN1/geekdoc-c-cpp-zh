# Listing 4.6 Quicker slow addition of two nonnegative integers.

```
def quicker_slow_addition(a, b):
    if a == 0:
        return b
    elif b == 0:
        return a
    elif a < b:
        return quicker_slow_addition(a - 1, b) + 1
    else:
        return quicker_slow_addition(a, b - 1) + 1
```

the resulting function would be identical. Alternatively, choosing b as the size of the problem would imply replacing the recursive case by f(a, b) = f(a, b - 1) + 1, since we would have decremented b instead of a.

The function in Listing 4.5 can be slow if a is large. Alternatively, we can build a more efficient algorithm by considering that the size of the problem is the smallest input parameter, i.e., min(a, b). In this scenario the two base cases f(0, b) = b, and f(a, 0) = a, correspond to the smallest instances of the problem (f(0, 0) would be redundant). For the recursive cases we must find a decomposition that guarantees reducing the size of the problem. A first approach consists of decrementing the smallest input parameter, where the size of the subproblem would be min(a, b) - 1. For example, if a < b the recursive rule would be f(a, b) = f(a - 1, b) + 1, while if a >= b we would apply f(a, b) = f(a, b - 1) + 1. Thus, the mathematical function would be:

\( f(a, b) = \begin{cases} b & \text{if } a = 0, \\ a & \text{if } b = 0 \text{ (and } a \neq 0), \\ f(a - 1, b) + 1 & \text{if } a < b \text{ (and } a \neq 0, b \neq 0), \\ f(a, b - 1) + 1 & \text{if } b < a \text{ (and } a \neq 0, b \neq 0), \end{cases} \)

which can be coded as shown in Listing 4.6.

A second idea consists in decrementing both parameters, which also ensures reducing the size of the problem. In particular, note that min(a - 1, b - 1) = min(a, b) - 1. For this decomposition the recursive diagram would be: