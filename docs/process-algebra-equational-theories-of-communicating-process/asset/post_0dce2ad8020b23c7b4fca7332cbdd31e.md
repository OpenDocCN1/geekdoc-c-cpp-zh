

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

**Theorem 8.5.5 (Soundness)** Theory (BSP$_r$ + ABS)(A) is a sound axiomatization of P((BSP$_r$ + ABS)(A))/\approx_{tb}, i.e., P((BSP$_r$ + ABS)(A))/\approx_{tb} \equiv (BSP$_r$ + ABS)(A).

*Proof Exercise 8.5.8.*

**Theorem 8.5.6 (Ground-completeness)** Theory (BSP$_r$ + ABS)(A) is a ground-complete axiomatization of the term model P((BSP$_r$ + ABS)(A))/\approx_{tb}, i.e., for any closed (BSP$_r$ + ABS)(A)-terms p and q, P((BSP$_r$ + ABS)(A))/\approx_{tb} \vdash p = q implies (BSP$_r$ + ABS)(A) \vdash p = q.

*Proof Exercise 8.5.9.*

### 8.5.2 Encapsulation

In Chapter 6, encapsulation operators have been introduced in order to block certain actions from being executed. In Chapter 7, this operator has been used to force certain actions to communicate. In this section, the extension of the process theory BSP$_r$(A) with such encapsulation operators is discussed. The only relevant difference between the process theories BSP(A) and BSP$_r$(A) is the $\tau$-prefix operator. Before, it was assumed that $H \subseteq A$. Now, it should be decided whether it is also allowed to block internal actions, i.e., whether $H$ should be allowed to include $\tau$.

**Example 8.5.7 (Encapsulation and silent steps)** Assume that it is allowed to block internal actions. Consider the process term $\partial_{\tau\{r\}}(a \cdot \tau \cdot 1)$. If it is allowed to block silent actions, then the following equality can be established by using the axioms for encapsulation from Table 6.8:

$\partial_{\tau\{r\}}(a \cdot \tau \cdot 1) = a \cdot 0.$

However, it is also possible to derive

$\partial_{\tau\{r\}}(a \cdot \tau \cdot 1) = \partial_{\tau\{r\}}(a \cdot a) = a \cdot 1.$

by applying (a derivative of) the Branching Axiom of Table 8.1 first. Thus, allowing the encapsulation of internal steps leads to the identity

$a \cdot 0 = a \cdot 1.$

Consequently, allowing encapsulation of internal actions results in a process theory that equates successful and unsuccessful termination, and is therefore not a conservative (ground-)extension of BSP$_r$(A).

## 8.5 Some extensions of BSP_T(A)

As indicated by the example, it is not desirable to allow the encapsulation of internal steps. Therefore, the set of action names to be blocked must still be a subset of H: \( H \subseteq A \). Theory (BSP_T + DH)(A) is precisely the union of (BSP + DH)(A) from Table 6.8 (but assuming \( a \in A_\tau \)) and theory BSP_T(A) from Table 8.1.

Encapsulation operators can be eliminated from closed (BSP_T + DH)(A)-terms to yield a derivably equal closed BSP_T(A)-term. Process theory (BSP_T + DH)(A) is furthermore a conservative ground-extension of BSP_T(A). The term deduction system for (BSP_T + DH)(A) is the union of the term deduction systems for (BSP + DH)(A) (Table 6.10) and BSP_T(A), with \( a \in A_\tau \). Theory (BSP_T + DH)(A) is a sound and ground-complete axiomatization of the resulting term model \(\mathbb{P}((BSP_T + DH)(A))/\leftrightarrow_{tb,b}\).

### 8.5.3 Projection

Process theory (BSP_T + PR)(A) is the extension of BSP_T(A) with the family of projection operators \(\pi_n\) (for each natural number \( n \)). In order to obtain \((BSP_T + PR)(A)\) as a conservative ground-extension of \(BSP_T(A)\), it is not possible to simply adopt the axioms of \((BSP + PR)(A)\) of Table 4.5 with \( a \in A_\tau \). This can be illustrated as follows. Consider the following derivations, applying the axioms of \((BSP + PR)(A)\) on \(BSP_T(A)\)-terms:

```
\pi_1(a.\tau.1) = a.\tau_0(\tau.1) = a.0
```

and

```
\pi_1(a.\tau.1) = \pi_1(a.1) = a.\tau_0(1) = a.1.
```

Hence, as in Example 8.5.7 (Encapsulation and silent steps), it can be derived that \( a.0 = a.1 \). As this is an identity between closed \(BSP_T(A)\)-terms that is not derivable in \(BSP_T(A)\), \(BSP_T + PR)(A)\) cannot have the axiom \(\pi_0(\tau.x) = 0\). For similar reasons, the axiom \(\pi_{n+1}(\tau.x) = \tau.\pi_n(x)\) is not acceptable.

The axioms of \((BSP_T + PR)(A)\) are the axioms of \(BSP_T(A)\) with \( a \in A_\tau \), the axioms of \((BSP + PR)(A)\) with \( a \in A \), and in addition the axiom presented in Table 8.4.

Theory \((BSP_T + PR)(A)\) allows an elimination result, stating that projection operators can be eliminated from closed \((BSP_T + PR)(A)\)-terms. Theory \((BSP_T + PR)(A)\) is also a conservative ground-extension of \(BSP_T(A)\).

The term deduction system for \((BSP_T + PR)(A)\) consists of the deduction rules of the term deduction system for \(BSP_T(A)\) with \( a \in A_\tau \), the deduction rules for \((BSP + PR)(A)\) with \( a \in A \) (Table 4.6), and in addition the

| Axiom | Name |
|-------|------|
| $\pi_n(\tau.x) = \tau.\pi_n(x)$ | PR6 |

Table 8.4. BSP_T(A) with projection (n \in N).

deduction rule given in Table 8.5. Theory (BSP_T + PR)(A) is a sound and ground-complete axiomatization of the term model $\mathbb{P}((\text{BSP}_T + \text{PR})(A)) / =_{\tau}$.

| Rule |
|------|
| $\frac{x \xrightarrow{\tau} x'}{\pi_n(x) \xrightarrow{\tau} \pi_n(x')}$ |

Table 8.5. Term deduction system for (BSP_T + PR)(A) (with n \in N).

Note that, in the presence of projection operators, one can consider a projective limit model for (BSP_T + PR)(A), similar to the model for theory (BSP + PR)(A) presented in Section 5.10. It turns out that the notion of projective sequences and the derived model can be adapted to the current setting with silent steps. However, such a model is not possible in a setting with abstraction operators, because abstraction operators cannot be defined on projective sequences. Exercise 8.5.12 investigates this further.

### 8.5.4 Non-determinism in CSP

In the CSP framework of (Hoare, 1985), bisimilarity is not the preferred notion of equivalence, but rather failures equivalence, to be considered in Section 12.2. As a consequence, the law a.x + a.y = a.(tau.x + tau.y) holds in CSP, which means all non-determinism can be reduced to silent non-determinism (non-deterministic choices between silent steps).

CSP has two choice operators: square denoting non-deterministic or internal choice, and square denoting external choice. The internal-choice operator denotes a non-deterministic choice that cannot be influenced by the environment (other

