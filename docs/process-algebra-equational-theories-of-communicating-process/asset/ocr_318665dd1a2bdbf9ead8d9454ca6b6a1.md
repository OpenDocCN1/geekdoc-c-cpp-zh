**Theorem 8.5.1 (Elimination)** For every (BSP$_r$ + ABS)(A)-term $p$, there is a closed BSP$_r$(A)-term $q$ such that (BSP$_r$ + ABS)(A) $\vdash p = q$.

**Proof** Exercise 8.5.5. $\square$

The theory also allows the expected conservativity result.

**Theorem 8.5.2 (Conservative ground-extension)** Theory (BSP$_r$ + ABS)(A) is a conservative ground-extension of process theory BSP$_r$(A).

**Proof** Exercise 8.5.6. $\square$

The term model is based on the term algebra for theory (BSP$_r$ + ABS)(A), $\mathbb{P}((\text{BSP}_r + \text{ABS})(A)) = \mathbb{C}((\text{BSP}_r + \text{ABS})(A))$, $+$, $(\cdot)_a \rightarrow_a \in_a$, $\tau_I$, $(\cdot)_{/I} \subseteq A$, $0$, $1$). The term deduction system for (BSP$_r$ + ABS)(A) is obtained by extending the term deduction system for BSP$_r$(A) with deduction rules for the abstraction operators as defined in Table 8.3. The first deduction rule means that applying abstraction to a process does not alter its termination behavior. The second deduction rule simply states that all behavior that is not abstracted from is still present. The third deduction rule states that all action names that occur in the set $I$ are made unobservable by replacing them by the silent step.

| Rule |
| :--- |
| $\underline{TD((\text{BSP}_r + \text{ABS})(A))}$ |
| $TD3((\text{BSP}_r(A))$; |
| $\text{unary: } (\tau_I)_{I \subseteq A}:$ |
| $x, x':$ |
| $\frac{x \downarrow}{\tau_I(x) \downarrow} \quad \frac{x \xrightarrow{a} x' \quad a \notin I}{\tau_I(x) \xrightarrow{a} \tau_I(x')} \quad \frac{x \xrightarrow{a} x' \quad a \in I}{\tau_I(x) \xrightarrow{\tau} \tau_I(x')}$ |

Table 8.3. Term deduction system for (BSP$_r$ + ABS)(A) (with $a \in A_\tau$, $I \subseteq A$).

**Proposition 8.5.3 (Congruence)** Rooted branching bisimilarity is a congruence on $\mathbb{P}((\text{BSP}_r + \text{ABS})(A))$.

**Proof** Exercise 8.5.7. $\square$

**Definition 8.5.4 (Term model of** $(\text{BSP}_r + \text{ABS})(A)$**)** The term model of theory $(\text{BSP}_r + \text{ABS})(A)$ is the quotient algebra $\mathbb{P}((\text{BSP}_r + \text{ABS})(A)) / \leftrightarrow_{b,b}^{\tau}$.