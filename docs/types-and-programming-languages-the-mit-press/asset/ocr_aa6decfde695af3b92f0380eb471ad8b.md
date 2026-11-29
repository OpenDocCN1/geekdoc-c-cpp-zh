21.11.1 SOLUTION: There are lots. A trivial example is \(\mu X.T\) and \([X \mapsto \mu X.T]T\) for just about any T. A more interesting one is \(\mu X. \text{Nat} \times (\text{Nat} \times X)\) and \(\mu X. \text{Nat} \times X\).

22.3.9 SOLUTION: Here are the main algorithmic constraint generation rules:

\(\frac{\Gamma(X) = T}{\Gamma \vdash_F X : T \mid \{\}} \quad \text{(CT-VAR)}\)

\(\frac{\Gamma, X:T_1 \vdash_F t_2 : T_2 \mid C \quad X \notin dom(\Gamma)}{\Gamma \vdash_F \lambda X:T_1.t_2 : T_1 \to T_2 \mid C} \quad \text{(CT-ABS)}\)

\(\frac{\Gamma \vdash_F t_1 : T_1 \mid C_1 \quad \Gamma \vdash_F t_2 : T_2 \mid C_2 \quad F'' = X, F'''}{\Gamma \vdash_F t_1 t_2 : X \mid F'' \cup C_1 \cup C_2 \cup \{T_1 = T_2 \to X\}} \quad \text{(CT-APP)}\)

The remaining rules are similar. The equivalence of the original rules and the algorithmic presentation can be stated as follows:

+   1. (SOUNDNESS) If \(\Gamma \vdash_F t : T \mid C\) and the variables mentioned in \(\Gamma\) and \(t\) do not appear in \(F\), then \(\Gamma \vdash t : T \mid F \cup C\).

+   2. (COMPLETENESS) If \(\Gamma \vdash t : T \mid_X C\), then there is some permutation \(F\) of the names in \(X\) such that \(\Gamma \vdash_F t : T \mid \emptyset C\).

Both parts are proved by straightforward induction on derivations. For the application case in part 1, the following lemma is useful:

If the type variables mentioned in \(\Gamma\) and \(t\) do not appear in \(F\) and if \(\Gamma \vdash_F t : T \mid C\), then the type variables mentioned in \(T\) and \(C\) do not appear in \(F \mid F'\).

For the corresponding case in part 2, the following lemma is used:

If \(\Gamma \vdash_F t : T \mid_F C\), then \(\Gamma \vdash_{F.G} t : T \mid_{F.G} C\), where \(G\) is any sequence of fresh variable names.

22.3.10 SOLUTION: Representing constraint sets as lists of pairs of types, the constraint generation algorithm is a direct transcription of the inference rules given in the solution to 22.3.9.

```
let rec recon ctxt nexTVar t = match t with
  TmVar(fi, i, _) ->
    let tyT = getTypeFromContext fi ctx i in
    (tyT, nexTVar, [])
  | TmAbs(fi, x, tyT1, t2) ->
    let ctx' = addingbind ctx x (VarBind(tyT1)) in
    let (tyT2,nexTVar2,constr2) = recon ctx' nexTVar t2 in
    (TyArr(tyT1, tyT2), nexTVar2, constr2)
```