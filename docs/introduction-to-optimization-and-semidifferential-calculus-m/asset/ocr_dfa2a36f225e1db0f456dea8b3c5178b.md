This translates into

```
$$x_1 \ge 0, x_2 \ge 0, \begin{bmatrix} 4x_1 - 2 \\ 2x_2 + 4 \end{bmatrix} \cdot \begin{bmatrix} x_1 \\ x_2 \end{bmatrix} = 0$$ 
$$\forall y_1 \ge 0 \text{ and } \forall y_2 \ge 0, \begin{bmatrix} 4x_1 - 2 \\ 2x_2 + 4 \end{bmatrix} \cdot \begin{bmatrix} y_1 \\ y_2 \end{bmatrix} \ge 0.$$
```

Set y2 = 0 and then y1 = 0 to get

```
$$x_1 \ge 0, 4x_1 - 2 \ge 0, x_1(4x_1 - 2) = 0$$ 
$$x_2 \ge 0, 2x_2 + 4 \ge 0, x_2(2x_2 + 4) = 0.$$
```

If x1 = 0, the second inequality in the first line is violated. Therefore, 4x1 - 2 = 0 and x1 = 2. If 2x2 + 4 = 0, x2 < 0, and the inequality x2 >= 0 is violated. Finally x2 = 0.

# Exercise 5.6

Find the minimizers of the function

```
$$f(x) = |x|^5 - 5x$$
```

with respect to the set

```
$$U = \{ x \in \mathbb{R} : g(x) = x^2 - 8x + 15 \le 0 \}.$$
```

Answer. The function f is continuous and the set U is closed. Moreover,

```
$$x^2 - 8x + 15 = (x - 4)^2 - 16 + 15 = (x - 4)^2 - 1.$$
```

It is readily seen that 4 in U and that U is bounded since for all x in U,

```
$$(x - 4)^2 - 1 = x^2 - 8x + 15 \le 0 \Rightarrow |x - 4|^2 \le 1 \Rightarrow |x| \le 5.$$
```

U is compact and, by the Weierstrass theorem (Theorem 2.1 of Chapter 2), there exist global minimizers and maximizers.

We have seen in Exercise 7.3 of Chapter 3 that f is at least twice differentiable and that for n = 5,

```
$$\forall x \in \mathbb{R}, \frac{df}{dx}(x) = 5x|x|^3, \frac{d^2f}{dx^2}(x) = 20|x|^2 \ge 0.$$
```

So, the function f is convex and of class C^(2) on R. The function g is convex and of class C^(infinity) on R. Therefore, the set U specified by the function g is convex and compact.

The Slater condition of Theorem 3.2(iii) of Chapter 3 is verified at the point x = 4 where g(4) = -1 < 0. So, we can take lambda_0 = 1 in the Karush-Kuhn-Tucker theorem (Theorem 3.1 of Chapter 5).

We obtain the following system of equations: there exists lambda such that

```
$$\lambda \ge 0, (x - 4)^2 - 1 \le 0, \lambda [(x - 4)^2 - 1] = 0, 5x|x|^3 + 2\lambda(x - 4) = 0.$$
```

If lambda = 0, then 5x|x|^3 = 0, x = 0, and the condition (x - 4)^2 - 1 <= 0 is violated. Therefore, lambda > 0 and (x - 4)^2 - 1 = 0 that yields either x = 3 or x = 5. For x = 5, the condition 5x|x|^3 + 2lambda(x - 4) = 0 is violated since lambda > 0 and 5x|x|^3 + lambda 2 >= 2lambda > 0. Thus, the minimizer is x = 3.