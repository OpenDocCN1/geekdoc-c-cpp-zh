Proof. Assume EA proves (weakly descending) and (lowering) for a natural number $K$. Then EA also proves the convergence of $f$:

$$ \text{EA} \vdash \exists l \lim_{w \to \infty} f(c, w) = \ell, $$

(reduction) yields

$$ \text{EA} \vdash \forall x \exists y A(x, y, c) \leftrightarrow \lim_{w \to \infty} f(c, w) = 0. $$

Conversely suppose that EA proves (4). Then so is the $\exists \forall$-formula

$$ \exists x \exists z \forall y \forall z [A(x, y, c) \to B(z, u, c)]. $$

By the Herbrand's theorem there exist a list of variables $\{a_i, b_i : i \le r\}$ and a list of terms $\{t_i, s_i : i \le r\}$ such that

$$ \sqrt{\{A(t_i, a_i, c) \to B(s_i, b_i, c) : i \le r\}} \quad (6) $$

is provable in EA, and variables occurring in $t_i, s_i$ are among $a_j, b_j$ for $j < i$ besides the parameter $c$.

For simplicity consider the case when $r = 1$. Then we have

$$ \text{EA} \vdash \neg A(t_0, a_0, c) \lor B(s_0, b_0, c) \lor \neg A(t_1(a_0, b_0), a_1, c) \lor B(s_1(a_0, b_0), b_1, c) \quad (7) $$

Let $f$ denote the elementary recursive predicate

$$ f(c, w) := \begin{cases} 0 & [t_0 \le w \land \exists y \le w A(t_0, y, c)] \land \{s_0 \le w \land \forall u \le w B(s_0, u, c)\} \lor \\ & [\exists a_0, b_0 \le w A(t_0, a_0, c) \land \neg B(s_0, b_0, c) \land \\ & \exists a_1 \le w A(t_1(a_0, b_0), a_1, c) \land \forall b_1 \le w B(s_1(a_0, b_0), b_1, c)\} \\ 1 & \text{otherwise} \end{cases} $$

For the number

$$ K := 1 + 2r + 2(= 5 \text{ if } r = 1), $$

let $h : \omega \times \omega \to K$ denote the elementary recursive function

$$ h(c, 0) = K - 1 $$

and

$$ h(c, w + 1) := \begin{cases} h(c, w) & \text{if } f(c, w + 1) = f(c, w) \\ h(c, w) - 1 & \text{if } f(c, w + 1) \neq f(c, w) \end{cases} $$

Lemma 12 EA proves the facts (weakly descending), (lowering) and (reduction).