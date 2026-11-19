# Example 2.3.

Consider the constraint function

```
g(x, y) = (x^2 + y^2 - 1)^2.
```

Then

```
\nabla g(x, y) = 2(x^2 + y^2 - 1) \begin{bmatrix} 2x \\ 2y \end{bmatrix}
```

and for all

```
(x, y) \in U \stackrel{\text{def}}{=} \{(x, y) : g(x, y) = 0\}
```

we have

```
\forall (x, y) \in U, \quad \nabla g(x, y) = 0,
```

and no point of \( U \) is regular for \( g \). Given an arbitrary objective function \( f \), the conclusions of the Lagrange multipliers theorem are verified for all points of the set of constraints \( U \). Thus, squaring a constraint results in no information on the local minimizers or maximizers of \( f \).

# Example 2.4.

Find the shortest and largest distance from the origin (0, 0) to the ellipse

```
U = \left\{ x = (x_1, x_2) \in \mathbb{R}^2 : g(x) \stackrel{\text{def}}{=} 5x_1^2 + 4x_1x_2 + x_2^2 - 10 = 0 \right\},
```

Choose as objective function the square of the distance from the origin to \( x \),

```
f(x) = \|x\|^2,
```

where \( x \) is constrained by the equation

```
g(x) = Ax \cdot x - 10 = 0 \text{ where } A = \begin{bmatrix} 5 & 2 \\ 2 & 1 \end{bmatrix}
```

to be on the ellipse.

Existence: The function \( f \) is continuous. \( U \) is bounded and hence compact. Indeed,

```
10 = 5x_1^2 + 4x_1x_2 + x_2^2 = (x_2 + 2x_1)^2 + x_1^2 \Rightarrow |x_1| \le \sqrt{10} \text{ and } |x_2| \le 3\sqrt{10}.
```

# Regular points of \( g \):

```
\nabla g(x) = 2Ax
```

\( x \) is a regular point if \( 2Ax \neq 0 \).

In particular, any point \( x \in U \) verifies \( 2Ax \cdot x = 20 \) and \( Ax \neq 0 \). So, all the points of the constraint \( g \) are regular.

Lagrange multipliers theorem:

```
\nabla f(x) + \lambda \nabla g(x) = 0 \Rightarrow 2x + 2\lambda Ax = 0 \Rightarrow [I + \lambda A]x = 0 \\ Ax \cdot x - 10 = 0.
```