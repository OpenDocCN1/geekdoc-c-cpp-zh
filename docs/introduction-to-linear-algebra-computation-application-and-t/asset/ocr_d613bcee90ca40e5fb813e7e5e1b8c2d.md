We give several examples of subspaces of the classical vector spaces presented in the previous section.

# Example 3.11 Consider the following subset of $\mathbb{R}^2$:

```
$U = \{[a, b] \in \mathbb{R}^2 \mid a + b = 0\}.$
```

Sometimes it is useful to put in words the property which defines U. In this case, a vector from $\mathbb{R}^2$ is in U if the sum of its coordinates is equal to zero. Using Lemma 3.1 above we show U satisfies Property 0 and thus is a subspace of $\mathbb{R}^2$. Recall that there are two parts of Property 0 that need to be verified.

First, take $[a_1, b_1]$ and $[a_2, b_2]$ in U (so we know that $a_1 + b_1 = 0$ and $a_2 + b_2 = 0$). We need to show that $[a_1, b_1] + [a_2, b_2] = [a_1 + a_2, b_1 + b_2]$ is in U as well. To this end we show that the sum of its coordinates equals zero.

```
$(a_1 + a_2) + (b_1 + b_2) = (a_1 + b_1) + (a_2 + b_2) = 0 + 0 = 0.$
```

Second, take a scalar c and $[a, b] \in U$ (so we know that $a + b = 0$). We need to show that $c[a, b] = [ca, cb]$ is in U as well. Again, we show that the sum of its coordinates equals zero.

```
$ca + cb = c(a + b) = c0 = 0.$
```

Geometrically speaking, U describes the set of all vectors in $\mathbb{R}^2$ whose terminal points lie on the line x + y = 0 or y = -x.

# Example 3.12 We show that n x n skew-symmetric matrices (i.e. $A^T = -A$) are a subspace of $M_{nn}$.

First, take two skew-symmetric matrices A and B (so we know that $A^T = -A$ and $B^T = -B$). We need to show that A + B is also skew-symmetric which we do directly using properties of transpose.

```
$(A + B)^T = A^T + B^T = (-A) + (-B) = -(A + B).$
```

Second, take a scalar a and A skew-symmetric (so we know that $A^T = -A$). We need to show that aA is also skew-symmetric.

```
$(aA)^T = aA^T = a(-A) = -(aA).$
```

# Example 3.13 Consider the following subset of $\mathcal{F}$:

```
$U = \{f \in \mathcal{F} \mid f(1) = 0\}.$
```

First, we take f, g in U (so f(1) = 0 and g(1) = 0) and show f + g in U (i.e. we show (f + g)(1) = 0).

```
$(f + g)(1) = f(1) + g(1) = 0 + 0 = 0.$
```