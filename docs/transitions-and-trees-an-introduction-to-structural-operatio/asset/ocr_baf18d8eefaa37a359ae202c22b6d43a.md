The body of a $\lambda$-expression always extends as far to the right as possible, i.e. $\lambda x.x + 1$ is $\lambda x.(x + 1)$ and not $(\lambda x.x) + 1$.

The $\lambda$-notation is therefore just another notation for functions. One of its advantages is that we do not need to name functions. Another, even more important advantage, which is inherited from the $\lambda$-calculus, is that we can now express higher-order functions, i.e. functions that take functions as arguments and/or return a function.

# **Example 14.2** $\lambda x.\lambda y.x + y$ denotes the function which takes an argument $x$ and returns the function which takes an argument and adds $x$ to it. Consequently, $\lambda x.\lambda y.x + y$ has the type $\mathbb{Z} \to (\mathbb{Z} \to \mathbb{Z})$.

# **Problem 14.3** For each of the following $\lambda$-expressions, describe its intended meaning and find its type:

+   1. $\lambda x.x - 2$
+   2. $\lambda x.-x$
+   3. $\lambda f.\lambda x.f(f(x + 3)) + 1$
+   4. $\lambda s.\lambda(x, v).v.[s \mapsto v]$

As in the $\lambda$-calculus, we write the application of a $\lambda$-expression to an argument as the juxtaposition of the two.

# **Example 14.4** For example,

```
$(\lambda x.x + 45)9 = 54, \qquad (14.1)$
$(\lambda x.\lambda y.x + y)3 = \lambda y.3 + y. \qquad (14.2)$
```

Sometimes it is convenient to use _conditional expressions_, and here we use a simple _if... then ... else ..._ notation. So

```
$\lambda x.\text{if } x > 0 \text{ then } 1 \text{ else } -1$
```

denotes the function whose type is $\mathbb{Z} \to \{-1, 1\}$ and that returns 1 if the argument is positive and $-1$ otherwise.

If a function is not defined for all arguments (and therefore is a partial function), we indicate the missing cases by **undef**.

# **Example 14.5** The function whose type is $\mathbb{R} \nrightarrow \mathbb{R}$,

```
$\lambda x.\text{if } x \ge 0 \text{ then } \sqrt{x} \text{ else } \mathbf{undef}$
```

is the square-root function (which is a partial function when seen as a function over the reals).