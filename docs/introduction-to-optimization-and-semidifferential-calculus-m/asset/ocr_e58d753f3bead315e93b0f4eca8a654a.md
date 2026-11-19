and

d^2 f(x; v; w) = \left( \frac{1}{2} [A + A^\top] w \right) \cdot v.

The Hessian matrix is

Hf(x) = \frac{1}{2} [A + A^\top].

As a result, f is also of class C^{(2)} in R^n by Corollary 1 to Theorem 3.11 of Chapter 3.

As the function f is C^{(2)}, we can use Theorem 2.6 of Chapter 3. Since Hf is a constant matrix, for all x, y \in R^n,

f(y) = f(x) + \nabla f(x) \cdot (y - x) + \frac{1}{4} [A + A^\top] \cdot (y - x).

Here, this yields

f(y) - f(x) - \nabla f(x) \cdot (y - x) = \frac{1}{4} [A + A^\top] (y - x) \cdot (y - x).

By Theorem 4.1(ii) of Chapter 3,

+   f \text{ is convex} \iff \forall x, y \in \mathbb{R}^n, f(y) - f(x) - \nabla f(x) \cdot (y - x) \ge 0
+   \iff \forall x, y \in \mathbb{R}^n, [A + A^\top] (y - x) \cdot (y - x) \ge 0
+   \iff \forall y \in \mathbb{R}^n, [A + A^\top] y \cdot y \ge 0
+   \iff [A + A^\top] \ge 0.

(iii) By Theorem 4.2(ii) of Chapter 3, f is strictly convex if and only if for all x \neq y,

f(y) - f(x) - \nabla f(x) \cdot (y - x) > 0.

By the computation at the end of part (ii), this is equivalent to [A + A^\top] > 0.

(iv) It is sufficient to consider A + A^\top to check the convexity of f:

A = \begin{bmatrix} 3 & 1 \\ -1 & 2 \end{bmatrix}, \quad \frac{A + A^\top}{2} = \begin{bmatrix} 3 & 0 \\ 0 & 2 \end{bmatrix} > 0 \Rightarrow f \text{ convex}.

For the second matrix

A = \begin{bmatrix} 2 & 4 \\ 4 & 1 \end{bmatrix}, \quad \frac{A + A^\top}{2} = \begin{bmatrix} 2 & 4 \\ 4 & 1 \end{bmatrix}.

the associated bilinear form is

\frac{A + A^\top}{2} v \cdot v = 2v_1^2 + 8v_1v_2 + v_2^2 = (v_2 + 4v_1)^2 - 16v_1^2 + 2v_1^2 = (v_2 + 4v_1)^2 - 14v_1^2.

Hence, for v_2 + 4v_1 = 0 and v_1 \neq 0, \frac{A + A^\top}{2} \ngeq 0 (it is sufficient to choose v_1 = 1 and v_2 = -4). So, the associated function f is not convex.