
\neq 0. But then, by (2), we must have $x'Hx > 0$ since the matrix $H$ is positive definite over the nullspace of $A$. This contradicts the foregoing statement that $x'Hx = 0$. Therefore, the given matrix is nonsingular.

- b. The KKT system for Problem QP is given by

```
Hx + A'v = -c \qquad (3)
Ax = b. \qquad (4)
```

This is of the form

```
\(\begin{bmatrix} H & A' \\ A & 0 \end{bmatrix} \begin{bmatrix} x \\ v \end{bmatrix} = \begin{bmatrix} -c \\ b \end{bmatrix}\)
```

and therefore yields a unique solution by Part (a).

- c. Consider the KKT system (3) - (4). Since the matrix $H$ is positive definite and thus nonsingular, then Equation (3) yields $x = -H^{-1}(c + A'v)$. To compute $v$, we substitute this expression for $x$ into Equation (4) to obtain $AH^{-1}A'v = -(AH^{-1}c + b)$. Since $H$ is positive definite and $A$ has full row rank, $AH^{-1}A'$ is also positive definite and thus nonsingular. This gives $v = -(AH^{-1}A')^{-1}(AH^{-1}c + b)$. Therefore,

```
\(x = -H^{-1}c + H^{-1}A'(AH^{-1}A')^{-1}(AH^{-1}c + b).\)
```

Because the KKT conditions are necessary and sufficient for QP, this yields the unique optimal solution to QP.

## 11.19 a. Let $x = x_k + d$. Then

```
\(c'x + \frac{1}{2}x'Hx = c'd + \frac{1}{2}d'Hd + x_k'Hd + c'x_k + \frac{1}{2}x_k'Hx_k, \qquad (1)\)
```

and for each $i \in W_k$, we have

```
\(A'_i x - b_i = A'_i x_i + A'_i d - b_i = A'_i d. \qquad (2)\)
```

Thus, from (1) and (2), the problem given in (11.74) is equivalent to Problem QP($x_k$), after dropping the constant term $c^T x_k + \frac{1}{2} x_k^T H x_k$ in (1) from the objective function. Therefore, if $d_k$ solves QP($x_k$), then $x_k + d_k$ solves the problem given in (11.74).

- b. The necessary and sufficient KKT conditions for Problem QP($x_k$) imply at optimality that $c + H x_k + H d_k + \sum_{i \in W_k} A_i v_i^* = 0$, where $v_i^*$ for $i \in W_k$ are the optimal Lagrange multipliers associated with the constraints $A_i^T d = 0$ for $i \in W_k$. If $d_k = 0$, then $v_i^*$, $i \in W_k$, solve the system

$c + H x_k + \sum_{i \in E} A_i^* v_i^* + \sum_{i \in I_k} A_i^* v_i^* = 0.$ (3)

But the KKT system for the original problem QP at $x_k$ is given as follows (aside from the primal feasibility of $x_k$):

$c + H x_k + \sum_{i \in E} A_i^* v_i + \sum_{i \in I_k} A_i^* v_i = 0,$

$v_i \ge 0$ for all $i \in I_k$.

Therefore, if $v_i^* \ge 0$ for all $i \in I_k$, then (3) implies that $x_k$ is a KKT point for QP, and thus is optimal for this problem.

- c. Consider the given feasible solution $x_k$. If the direction vector $d_k$ found as an optimal solution to Problem QP($x_k$) is not a zero vector, then a move in the direction $d_k$ is made. If $x_k + d_k$ is feasible, then readily the next iterate $x_{k+1} = x_k + d_k$ is a feasible solution. If $x_k + d_k$ is not a feasible solution, then we compute $x_{k+1} = x_k + \alpha_k d_k$, where $\alpha_k$ is the maximum step length along $d_k$ that maintains feasibility as computed via the equation given in the exercise. To verify this, note that $A_i^T x_k = b_i$ for all $i \in W_k$, and $A_i^T d_k = 0$ for all $i \in W_k$ since $d_k$ solves Problem QP($x_k$).

Therefore, $A_i^T(x_k + \alpha d_k) = b_i$ for all $i \in W_k$ and for any $\alpha \ge 0$. This means that all the constraints in the working set $W_k$ remain binding at $x_k + \alpha d_k$ for any $\alpha \ge 0$, and thus also at $\alpha = \alpha_k$. On the other hand, for any $i \notin I_k$, we either have $A_i^T d_k \le 0$ or $A_i^T d_k > 0$. In the former case, this $i$th constraint will be satisfied for any step length $\alpha \ge 0$ since $A_i^T x_k \le b_i$. For the latter case, feasibility requires that $A_i^T(x_k + \alpha d_k) \le b_i$, or that

\(\alpha \le \frac{b_i - A_i^T x_k}{A_i^T d_k} \quad (\text{since } A_i^T d_k > 0).\) (4)

Thus, the maximum step length $\alpha_k$ to maintain feasibility of $x_{k+1} \equiv x_k + \alpha_k d_k$ is given from (4) and the foregoing argument as follows:

\(\alpha_k = \min_{i \notin I_k : A_i^T d_k > 0} \left[ \frac{b_i - A_i^T x_k}{A_i^T d_k} \right]^+,\) (5)

which is achieved at some $i = q$ as stated in the exercise. Thus we have demonstrated that if the algorithm is initialized with a feasible solution $x_1$, then feasibility is maintained throughout the algorithm.

Next, we show that if $d_k \neq 0$, then $f(x_{k+1}) < f(x_k)$. Notice that $d = 0$ is a feasible solution for Problem QP($x_k$). Therefore, by the optimality of $d_k$ and its uniqueness (by Exercise 11.18), we have

\(\nabla f(x_k)^T d_k + \frac{1}{2} d_k^T H d_k < 0,\) (6)

where $f(x)$ is the objective function for Problem QP. But $\frac{1}{2} d_k^T H d_k > 0$ since $H$ is PD and $d_k \neq 0$, and so $\nabla f(x_k)^T d_k < 0$. This shows that $d_k$ is a descent direction at $x_k$. Moreover, since $f(x)$ is a quadratic function, $f(x_k + \alpha d_k) = f(x_k) + \alpha \nabla f(x_k)^T d_k + \frac{1}{2} \alpha^2 d_k^T H d_k$, and therefore, we have from (6) that $f(x_k + \alpha d_k) < f(x_k)$ whenever $0 < \alpha \le 1$ and $d_k \neq 0$ solves QP($x_k$). In the given algorithm, if a descent direction is found, then because we take $\alpha_k = 1$ if $x_k + d_k$ is feasible, or else, $\alpha_k$ computed by (5) then necessarily lies in the interval $(0, 1)$, we have that $f(x_{k+1}) < f(x_k)$. The foregoing analysis asserts that the algorithm either verifies that a feasible solution is optimal, or else, through a finite number of working set reductions as in Part (b), it finds a $d_k \neq 0$ that yields a strictly better feasible solution as in Part (c).

Now, on the contrary, suppose that the algorithm does not terminate finitely and so generates an infinite number of iterations. Whenever $d_k = 0$ at any iteration, then either optimality is verified, or else, after a finite number of working set reductions, the algorithm either stops with an optimum or achieves a strict descent. Once the latter event occurs, the same working set cannot occur with (11.74) while yielding $d_k = 0$, since this would mean (by the uniqueness of the solution to (11.74)) that a previous iterate has repeated, a contradiction to the strict descent property. Hence, since there are only a finite number of W-sets, and each combination of a W-set and the event $d_k = 0$ cannot recur after a strict descent step, we must have $d_k \neq 0$ in the infinite sequence after a finite number of iterations, with each iteration then producing a strict descent. Now, at each such iteration, either the optimum $x_k + d_k$ to (11.74) corresponding to a certain $W_k$-set is feasible to QP, or else, the algorithm proceeds through a sequence of adding indices to the W-set, which must finitely produce feasibility to QP with a different W-set because of the strict descent property. However, since there are only a finite possible number of such W-sets, this contradicts the generation of an infinite sequence. Thus, the algorithm is finitely convergent.

- d. The problem of Example 11.2.1 to be solved is as follows:

Minimize $-2x_1 - 6x_2 + x_1^2 - 2x_1x_2 + 2x_2^2$ subject to $x_1 + x_2 \le 2$

$-x_1 + 2x_2 \le 2$

$x_1 \ge 0, x_2 \ge 0.$

Therefore, for the four inequalities above ($E = \emptyset, I = \{1, 2, 3, 4\}$), we have

$A_1 = \begin{bmatrix} 1 \\ 1 \end{bmatrix}, A_2 = \begin{bmatrix} -1 \\ 2 \end{bmatrix}, A_3 = \begin{bmatrix} -1 \\ 0 \end{bmatrix}, A_4 = \begin{bmatrix} 0 \\ 1 \end{bmatrix}, c = \begin{bmatrix} -2 \\ -6 \end{bmatrix}, \text{and}$

$H = \begin{bmatrix} 2 & -2 \\ -2 & 4 \end{bmatrix}.$

Below, we denote vectors $x^k$ and $d^k$ with superscripts $k$ to distinguish these from their components.

### Iteration 1:

$x^1 = [0 \ 0]^t, W_1 = I_1 = \{3, 4\}.$

**QP($x^1$):** Minimize $-2d_1 - 6d_2 + d_1^2 - 2d_1d_2 + 2d_2^2$ subject to $d_1 = 0, d_2 = 0.$

The optimal solution is $d^1 = [0 \ 0]^t$, where the KKT system for QP($x^1$) at $d^1$ gives $v_3 = -2$ and $v_4 = -6$. Hence, we drop the Constraint $i=4$ from the working set. This gives

$W_2 = I_2 = \{3\}, x^2 = x^1 = [0 \ 0]^t.$

### Iteration 2:

$x^2 = [0 \ 0]^t, W_2 = I_2 = \{3\}.$

**QP($x^2$):** Minimize $-2d_1 - 6d_2 + 2d_1^2 - d_1d_2 + 2d_2^2$ subject to $d_1 = 0.$
