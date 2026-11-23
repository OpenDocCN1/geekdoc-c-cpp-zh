+   $p \equiv a.q$ for some $a \in \Lambda$ and closed (BSP + PR)(A)-term $q$. It follows that (BSP + PR(A) \(\vdash \pi_0(p) = 0\) and \(\pi_{n+1}(p) = a.\pi_n(q)\), for all \(n \in \mathbf{N}\). It also follows that \(\iota(p) = a^{\infty}(\iota(q))\). By induction, \(\iota(q) = ([[\pi_0(q)]]_-,[[\pi_1(q)]]_-,[[\pi_2(q)]]_-,\dots)\). Hence, \(a^{\infty}(\iota(q)) = \iota([0\dots].[a.\pi_0(q)]_-.[a.\pi_1(q)]_-.\dots)\), which proves this case.

+   \(\bullet \equiv q + r\) for some closed (BSP + PR)(A)-terms \(q\) and \(r\). (BSP + PR(A) \(\vdash \pi_n(p) = \pi_n(q) + \pi_n(r)\), for all \(n \in \mathbf{N}\). By induction, \(\iota(q) = ([[\pi_0(q)]]_-,[[\pi_1(q)]]_-,[[\pi_2(q)]]_-,\dots)\) and \(\iota(r) = ([[\pi_0(r)]]_-,[[\pi_1(r)]]_-,\dots)\). It follows that \(\iota(p) = \iota(q) \triangleleft \iota(r) = ([[\pi_0(q)]]_- + [[\pi_0(r)]]_-,[[\pi_1(q)]]_- + [[\pi_1(r)]]_-,[[\pi_2(q)]]_- + [[\pi_2(r)]]_-,\dots) = \iota([[\pi_0(q + r)]]_-,[[\pi_1(q + r)]]_-,\dots)\), which completes also this last case.

+   \(p \equiv \pi_n(q)\) for natural number \(n \in \mathbf{N}\) and closed (BSP + PR)(A)-term \(q\). It follows from Exercise 4.5.6 that (BSP + PR(A) \(\vdash \pi_k(p) = \pi_k(q)\), for all natural numbers \(k < n\), and (BSP + PR(A) \(\vdash \pi_l(p) = \pi_k(q)\), for all natural numbers \(l \geq n\). By induction, \(\iota(q) = ([[\pi_0(q)]]_-,[[\pi_1(q)]]_-,\dots)\). Thus, again using the result of Exercise 4.5.6, it follows that \(\iota(p) = \iota([[\pi_n(q)]]_-,[[\pi_n(q)]]_-,\dots, [[\pi_n(q_n)]]_-,\dots, [[\pi_n(q_n)]]_-,\dots)\), which completes also this last case.

**Example 5.10.3 (Projective sequences)** The projective sequence associated to the (BSP + PR)(A)-term \(p \equiv a.(b.0 + c.a.1)\) can be obtained in two ways, namely directly via the definition of the projective limit model and the accompanying interpretation \(\iota\) or via Proposition 5.10.2.

# (i) Interpretation of the operators and constants:

```
\(\iota(a.(b.0 + c.a.1))\)
\(= a^{\infty}.(b^{\infty} \triangleleft 0^{\infty} + c^{\infty}.a^{\infty} \triangleleft \infty)\)
\(\equiv_P a^{\infty}.(b^{\infty} \triangleleft 0\dots, \_\dots, \_\dots, \dots)^{\triangleleft \infty}\)
\(\equiv_P a^{\infty}.(b^{\infty} \triangleleft 0\dots, b\dots, b\dots, \dots)^{\triangleleft \infty}\)
\(\equiv_P a^{\infty}.(0\dots, 0\dots, 0\dots, c\dots, \_\dots, \_\dots, \dots)^{\triangleleft \infty}\)
\(\equiv_P a^{\infty}.(0\dots, b\dots, 0\dots, c\dots, \_\dots, \_\dots, \dots)^{\triangleleft \infty}\)
\(\equiv_P a^{\infty}.(0\dots, b\dots, 0\dots, c\dots, \_\dots, \_\dots, \dots)^{\triangleleft \infty}\)
\(\equiv_P a^{\infty}.(0\dots, [b.0 + c.a.1]|\dots, \dots)^{\triangleleft \infty}\)
\(\equiv_P ([0\dots], [b.0 + c.a.1]|\dots, \dots)^{\triangleleft \infty}\)
\(\equiv_P ([0\dots], [a.(b.0 + c.a.1)]|\dots, \dots)^{\triangleleft \infty}\)
\(\equiv_P ([0\dots], [a.(b.0 + c.a.1)]|\dots, \dots)^{\triangleleft \infty}\)
```