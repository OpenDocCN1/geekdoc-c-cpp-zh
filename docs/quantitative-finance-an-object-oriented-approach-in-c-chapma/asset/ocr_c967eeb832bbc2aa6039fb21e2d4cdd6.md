In some cases, however, there are bounds on the function arguments, which must be respected in order for the function value to be well defined. Here, a logistic mapping of the function arguments can be used to transform a function

```
$f : (a, b) \to \mathbf{D}$
```

into an equivalent function \(g(z)\)

```
$g : \mathbf{R} \to \mathbf{D}$
```

by setting

```
\(x = a + \frac{b - a}{1 + e^{-z}}\) (2.86)
```

```
\(\Leftrightarrow z = \ln\left(\frac{x - a}{b - x}\right)\) (2.87)
```

and \(g(z) = f(x(z))\). A minimum of \(g\) in \(z_{\min} \in \mathbf{R}\) will then correspond to a minimum of \(f\) in \(x_{\min} = x(z_{\min}) \in [a, b]\). The same mapping procedure can be applied element-wise to multidimensional function arguments \(x\), if the set of permissible \(x\)'s is given by a hypercube. This means that the permissible range of every component \(x^{(i)}\) of \(x\) must be given by an interval \((a_i, b_i)\) independently of all other components \(x^{(j)}\), \(i \neq j\), of \(x\).

More generally, the permissible range of \(x\) may be given by a convex set \(\mathbf{G}\), with the bounds on the individual components \(x^{(i)}\) not independent of each other. In this case, the bounds on \(x\) can be imposed during each line search: Suppose \(x_0 \in \mathbf{G}\). Suppose further that given a search direction \(\Delta x\), there is a method that can determine a \(\underline{\lambda}\) and a \(\overline{\lambda}\) such that

```
\(\text{and} \quad x_0 + \lambda \Delta x \in \mathbf{G} \quad \text{if} \quad \lambda \in (\underline{\lambda}, \overline{\lambda}) \quad x_0 + \lambda \Delta x \notin \mathbf{G} \quad \text{if} \quad \lambda \notin (\underline{\lambda}, \overline{\lambda})\) (2.88)
```

Note that \(\underline{\lambda}\) and \(\overline{\lambda}\) must exist (though possibly \(\underline{\lambda} = -\infty\) and/or \(\overline{\lambda} = \infty\)) as a consequence of the convexity of \(\mathbf{G}\). Then we can restrict the line search in direction \(\Delta x\) to solve

```
\(\min_{\lambda \in (\underline{\lambda}, \overline{\lambda})} f(x_0 + \lambda \Delta x)\) (2.89)
```

If \(f(x_0 + \lambda \Delta x)\) is monotonic on \((\underline{\lambda}, \overline{\lambda})\), and thus does not have an interior minimum, then under the slightly more restrictive assumption of replacing (2.88) by

```
\(x_0 + \lambda \Delta x \in \mathbf{G} \text{ if and only if } \underline{\lambda} \le \lambda \le \overline{\lambda}\) (2.90)
```

we can set the line search to return a minimum at \(\underline{\lambda}\) or \(\overline{\lambda}\), as the case may be.

This constrained line search is implemented via an optional argument of the `GeneralBrentLinesearch` constructor, a Boost function object

```
```cpp
boost::function<void (Array<realtype,1>&,
const Array<realtype,1>&,
double&,double&)> xset_bounds;
``` (2.91)
```

This represents a function taking (in this order) as input arguments the current