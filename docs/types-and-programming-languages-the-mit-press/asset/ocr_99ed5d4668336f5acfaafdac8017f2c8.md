```
Algorithmic typing

x : T \in \Gamma
---------------- (TA-VAR)
\Gamma \vdash x : T

\Gamma, x : T_1 \vdash t_2 : T_2
-------------------------------- (TA-ABS)
\Gamma \vdash \lambda x : T_1 . t_2 : T_1 \to T_2

\Gamma \vdash t_1 : T_1   \Gamma \vdash t_2 : T_2
-------------------------------- (TA-APP)
\Gamma \vdash t_1 t_2 : T_2

for each i \Gamma \vdash t_i : T_i
------------------------------------------------ (TA-RCD)
\Gamma \vdash {l_1 = t_1, ..., l_n = t_n} : {l_1 : T_1, ..., l_n : T_n}

\Gamma \vdash t_1 : R_1   R_1 = {l_1 : T_1, ..., l_n : T_n}
---------------------------------------------------------------- (TA-PROJ)
\Gamma \vdash t_1 . l_j : T_j
```

Figure 16-3: Algorithmic typing

This transformation yields a syntax-directed set of typing rules that assigns types to the same terms as the original typing rules. These rules are summarized in the following definition. As we did for the algorithmic subtyping rules, we write the algorithmic relation with a funny turnstile, \(\Gamma \vdash t : T\), to distinguish it from the declarative relation.

**16.2.2 DEFINITION:** The algorithmic typing relation is the least relation closed under the rules in Figure 16-3. The premise \(T_1 = T_{11} \to T_{12}\) in the application rule is simply an explicit reminder of the sequencing of operations during type-checking: first we calculate a type \(T_1\) for \(t_1\); then we check that \(T_1\) has the form \(T_{11} \to T_{12}\), etc. The rule would have exactly the same force if we dropped this premise and instead wrote the first premise as \(\Gamma \vdash t_1 : T_{11} \to T_{12}\). Similarly for TA-PROJ. Also, the subtyping premise in the application rule is written with a funny turnstile; since we know that the algorithmic and declarative presentations of subtyping are equivalent, this choice is a matter of taste. \(\square\)

**16.2.3 EXERCISE [\* +]:** Show that the type assigned to a term by the algorithmic rules can decrease during evaluation by finding two terms s and t with algorithmic types S and T such that s \(\to^*\) t and T <: S, but S \(\not<\): T. \(\square\)

We now need to check formally that the algorithmic typing rules correspond to the original declarative rules. (The transformations on typing derivations that we enumerated above are too informal to be considered a proof. They could be turned into one, but it would be longer and heavier than necessary: it is simpler just to argue by induction on derivations, as usual.) As