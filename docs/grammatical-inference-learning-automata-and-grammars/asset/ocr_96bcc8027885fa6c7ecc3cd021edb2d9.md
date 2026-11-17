![](bbox=[0.313, 0.086, 0.686, 0.246])

Fig. 5.3. Graphical representation of a DFA.

But, in the deterministic case, one should note that $\delta_P(q, \lambda, q) = 1$ is not referring to the introduction of a $\lambda$-loop with weight 1 (and therefore the loss of determinism), but to the fact that the probability of having $\lambda$ as a prefix is 1.

The size of a DFA depends on the number $n$ of states, the size $|\Sigma|$ of the alphabet and the number of bits needed to encode the probabilities. This is also the case when dealing with a PFA or $\lambda$-PFA.

In the DFA depicted in Figure 5.3, the initial probabilities need not be represented: there is a unique initial state (here $q_1$) with probability of being initial equal to 1.

# 5.2.3 Parsing with a PFA

PFAs are adequate probabilistic machines to generate strings of finite length. Given a PFA (or $\lambda$-PFA) $\mathcal{A}$, the process is described in Algorithm 5.1. For this we suppose we have two functions:

```
**Algorithm 5.1:** Generating a string with a PFA.

**Data:** a PFA $\mathcal{A} = (\Sigma, Q, \mathbb{I}_P, \mathbb{F}_P, \delta_P)$, $\text{\textbf{Random}}_Q$, $\text{\textbf{Random}}_{\mathbb{I}_P}$
**Result:** a string $x$

\( x \leftarrow \lambda \);
\( q \leftarrow \text{\textbf{Random}}_{\mathbb{I}_P}(\mathcal{A}) \);
\( (a, q') \leftarrow \text{\textbf{Random}}_Q(q, \mathcal{A}) \);
while \( a \neq H \) do  /* generate another symbol */
  \( x \leftarrow x \cdot a \);
  \( q \leftarrow q' \);
  \( (a, q') \leftarrow \text{\textbf{Random}}_Q(q, \mathcal{A}) \)
end
return \( x \)
```