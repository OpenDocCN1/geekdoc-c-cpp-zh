

## 附录

### A 精选习题解答

3.2.4 SOLUTION: \(|S_{i+1}| = |S_i|^3 + |S_i| \times 3 + 3\), and \(|S_0| = 0\). So \(|S_3| = 59439\).

3.2.5 SOLUTION: A straightforward inductive proof does the trick. When \(i = 0\), there is nothing to prove. Next, supposing that \(i = j + 1\), for some \(j \ge 0\), and that \(S_j \subseteq S_i\), we must show that \(S_i \subseteq S_{i+1}\)--that is, for any term \(t \in S_i\), we must show \(t \in S_{i+1}\). So suppose we have \(t \in S_i\). By the definition of \(S_i\) as the union of three sets, we know that \(t\) must have one of three forms:

- 1. \(t \in \{\text{true}, \text{false}, 0\}\). In this case, we obviously have \(t \in S_{i+1}\), by the definition of \(S_{i+1}\).
- 2. \(t = \text{succ } t_1\), \(\text{pred } t_1\), or \(\text{iszero } t_1\), where \(t_1 \in S_j\). Since \(S_j \subseteq S_i\) by the induction hypothesis, we have \(t_1 \in S_i\), so \(t \in S_{i+1}\) by definition of \(S_{i+1}\).
- 3. \(t = \text{if } t_1 \text{ then } t_2 \text{ else } t_3\), where \(t_1, t_2, t_3 \in S_j\). Again, since \(S_j \subseteq S_i\) by the induction hypothesis, we have \(t \in S_{i+1}\), by the definition of \(S_{i+1}\).

3.3.4 SOLUTION: (We give the argument just for the depth-induction principle; the others are similar.) We are told that, for each term \(s\), if \(P(r)\) for all \(r\) with smaller depth than \(s\), then \(P(s)\); we must now prove that \(P(s)\) holds for all \(s\). Define a new predicate \(Q\) on natural numbers as follows:

```
\(Q(n) = \forall s \text{ with } \text{depth}(s) = n. P(s)\)
```

Now use natural number induction (2.4.2) to prove that \(Q(n)\) holds for all \(n\).

3.5.5 Solution: Suppose \(P\) is a predicate on derivations of evaluation statements. If, for each derivation \(D\), given \(P(C)\) for all immediate subderivations \(C\) we can show \(P(D)\), then \(P(D)\) holds for all \(D\).

### 3.5.10 SOLUTION:

```
t → t'
───────
t →* t'

t →* t

t →* t'   t' → t''
─────────────────
   t →* t''

t →* t'
```

3.5.13 SOLUTION: (1) 3.5.4 and 3.5.11 fail. 3.5.7, 3.5.8, and 3.5.12 remain valid. (2) Now just 3.5.4 fails; the rest remain valid. The interesting fact in the second part is that, even though single-step evaluation becomes nondeterministic in the presence of this rule, the final results of multi-step evaluation are still deterministic: all roads lead to Rome. Indeed, a rigorous proof of this fact is not very hard, though it is not trivial as before. The main observation is that the single-step evaluation relation has the so-called diamond property:

### A.1 LEMMA [DIAMOND PROPERTY]: if r → s and r → t, with s ≠ t, then there is some term u such that s → u and t → u.

Proof: From the evaluation rules, it is clear that this situation can arise only when r has the form if r1 then r2 else r3. We proceed by induction on the pair of derivations used to derive r → s and r → t, with a case analysis on the final rules in both derivations.

### Case i: Suppose r → s by E-IFTRUE and r → t by E-FUNNY2. Then, from the forms of these rules, we know that s = r2 and that t = if true then r2' else r3, where r2 → r2'. But then choosing u = r2' gives us what we need, since we know that s → r2' and we can see that t → r2' by E-IFTRUE.

### Case ii: Suppose the final rule in the derivations of both r → s and r → t is E-IF. By the form of E-IF, we know s must have the form if r1' then r2 else r3 and t must have the form if r1' then r2 else r3, where r1 → r1' and r1 → r1'. But then, by the induction hypothesis, there is some term r1'' with r1 → r1'' and r1' → r1''. We can complete the argument for this case by taking u = if r1'' then r2 else r3 and observing that s → u and t → u by E-IF.

The arguments for the other cases are similar.

The proof of uniqueness of results now follows by a straightforward “diagram chase.” Suppose that r →* s and r →* t.

![](img/98337557cb307c5c7d8819675d41a501_518_0.png)

Then we can use Lemma A.1 to "pull together" s1 and t1

![](img/98337557cb307c5c7d8819675d41a501_518_1.png)

then use it to pull together s2 and u2 and again to pull together u2 and t2

![](img/98337557cb307c5c7d8819675d41a501_518_2.png)

and so on until we have pulled together s and t, building a complete large diamond out of individual single-step diamonds.

It follows that, if r can be evaluated to v and to w, then they must be the same (they are both normal forms, so the only way they can evaluate to the same thing is to start out the same).

### 3.5.14 Solution: By induction on the structure of t.

### Case: t is a value

Since every value is in normal form, this case cannot occur.

### Case: t = succ t1

Looking at the evaluation rules, we find that only the rule E-SuccC could possibly be used to derive t → t′ and t → t′′ (all the other rules have left-hand sides whose outermost constructor is something other than succ). So there must be two subderivations with conclusions of the form t1 → t1′ and t1 → t1′′. By the induction hypothesis (which applies because t1 is a subterm of t), we obtain t1′ = t1′′. But then succ t1′ = succ t1′′, as required.

### Case: t = pred t1

Here there are three evaluation rules (E-Pred, E-PredZero, and E-PredSucc) that might have been used to reduce t to t′ and t′′. Notice, however, that these rules do not overlap: if t matches the left-hand side of one rule, then it definitely does not match the left-hand side of the others. For example, if t matches E-Pred, then t1 is definitely not a value, in particular not 0 or succ v.) This tells us that the same rule must have been used to derive t → t′ and t → t′′. If that rule was E-Pred, then we use the induction hypothesis as in the previous case. If it was E-PredZero or E-PredSucc, then the result is immediate.

### Case: Other cases

Similar.

### 3.5.16 SOLUTION: Let us use the metatable t to range over the new set of terms extended with wrong (including all terms with wrong as a subphrase), and g to range over the original set of "good" terms that do not involve wrong. Write t →w t′ for the new evaluation relation augmented with wrong transitions, and g →o g′ for the original form of evaluation. Now, the claim that the two treatments agree can be formulated precisely as follows: any (original) term whose evaluation gets stuck in the original semantics will evaluate to wrong in the new semantics, and vice versa. Formally:

### A.2 PROPOSITION: For all original terms g, (g →o g′, where g′ is stuck) iff (g →w wrong).

To prove this, we proceed in several steps. First, we remark that the new transitions we have added do not invalidate Theorem 3.5.14.

### A.3 LEMMA: The augmented evaluation relation is deterministic.

This means that whenever g can take a single step to g′ in the original semantics, it can also step to g′ in the augmented semantics, and furthermore that g′ is the only term g can step to in the new semantics.

Next, we show that a term that is (already) stuck in the original semantics will always evaluate to wrong in the augmented semantics.

### A.4 LEMMA: If g is stuck then g \xrightarrow{w}^* wrong.

Proof: By induction on the structure of g.

### Case: g = true, false, or 0

Can't happen (we assumed that g is stuck).

### Case: g = if g1 then g2 else g3

Since g is stuck, g1 must be in normal form (or else E-IF would apply). Clearly, g1 cannot be true or false (otherwise one of E-IFTRUE or E-IFFALSE would apply and g would not be stuck). Consider the remaining cases:

### Subcase: g1 = if g11 then g12 else g13

Since g1 is in normal form and obviously not a value, it is stuck. The induction hypothesis tells us that g1 \xrightarrow{w}^* wrong. From this, we can construct a derivation of g \xrightarrow{w}^* if wrong then g2 else g3. Adding a final instance of rule E-IF-WRONG yields g \xrightarrow{w}^* wrong, as required.

### Subcase: g1 = succ g11

If g11 is a numeric value, then g1 is a badbool and rule E-IF-WRONG immediately yields g \xrightarrow{w}^* wrong. Otherwise, by definition g1 is stuck, and the induction hypothesis tells us that g11 \xrightarrow{w}^* wrong. From this derivation, we construct a derivation of g \xrightarrow{w}^* succ wrong. Adding a final instance of rule E-SUCC-WRONG yields g \xrightarrow{w}^* wrong.

Other subcases: Similar.

### Case: g = succ g1

Since g is stuck, we know (from the definition of values) that g1 must be in normal form and not a numeric value. There are two possibilities: either g1 is true or false, or else g1 itself is not a value, hence stuck. In the first case, rule E-SUCC-WRONG immediately yields g \xrightarrow{w}^* wrong; in the second case, the induction hypothesis gives us g1 \xrightarrow{w}^* wrong and we proceed as before.

Other cases: Similar.

Lemmas A.3 and A.4 together give us the “only if” (=>) half of Proposition A.2. For the other half, we need to show that a term that is “about to go wrong” in the augmented semantics is stuck in the original semantics.

