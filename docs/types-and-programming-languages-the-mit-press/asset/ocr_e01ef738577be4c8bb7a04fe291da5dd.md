{t_i}^{i \in I, n} \subseteq {k_j}^{j \in I, m}
\forall i \in I, n, \exists j \in I, m. t_i = k_j \text{ and } \vdash p_i : T_j \Rightarrow \Delta_i
\vdash \{r_i = p_i\}^{i \in I, n} \in \{k_j : T_j\}^{j \in I, m} \Rightarrow \Delta_1, ..., \Delta_n (P-RCD')

If we adopt this rule, we can eliminate the record projection form as a primitive construct, since it can now be treated as syntactic sugar:

t . l \stackrel{\text{def}}{=} \text{let } \{l=x\} = t \text{ in } x

Proving preservation for the extended system is almost the same as for the simply typed lambda-calculus. The only extension that we need is a lemma connecting the pattern typing relation with the run-time matching operation. If \(\sigma\) is a substitution and \(\Delta\) is a context with the same domain as \(\sigma\), then \(\Gamma \vdash \sigma = \Delta\) means that, for each \(x \in \text{dom}(\Delta)\), we have \(\Gamma \vdash \sigma(x) : \Delta(x)\).

LEMMA: If \(\Gamma \vdash t : T\) and \(\vdash p : T \Rightarrow \Delta\), then \(\text{match}(p, t) = \sigma\), with \(\Gamma \vdash \sigma = \Delta\).

The extra notations we've introduced require a slight generalization of the standard substitution lemma (9.3.8):

LEMMA: \(\Gamma, \Delta \vdash t : T\) and \(\Gamma \vdash \sigma = \Delta\), then \(\Gamma \vdash \sigma t : T\).

The preservation argument for the C-LET rule now follows the same pattern as before, using these lemmas for the C-LET case.

# 11.9.1 SOLUTION:

Bool \stackrel{\text{def}}{=} Unit+Unit
true \stackrel{\text{def}}{=} inl unit
false \stackrel{\text{def}}{=} inr unit
if t0 then t1 else t2 \stackrel{\text{def}}{=} case t0 of inl x1 => t1 | inr x2 => t2 where x1 and x2 are fresh.

# 11.11.1 SOLUTION:

```
equal =
fix
(Aeq:Nat->Nat->Bool.
\m:Nat. \n:Nat.
if iszero m then iszero n
else if iszero n then false
else eq (pred m) (pred n));
► equal : Nat -> Nat -> Bool
```