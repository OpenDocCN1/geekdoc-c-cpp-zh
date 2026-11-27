$S_2$ and $S_1 \rightarrow S_2 <: T$.

(Notice that the lemma does *not* say, "then T itself is an arrow type" — this is tempting, but false!)

Proof: Let Gamma, x, S1, t2 and T be given as described. Proceed by induction on the derivation of Gamma \\ x:S1.t2 T. Cases T_Var, T_App, are vacuous as those rules cannot be used to give a type to a syntactic abstraction.

+   - If the last step of the derivation is a use of T_Abs then there is a type T12 such that T = S1 -> T12 and x:S1 |- Gamma t2 T12. Picking T12 for S2 gives us what we need: S1 -> T12 <: S1 -> T12 follows from S_Refl.

+   - If the last step of the derivation is a use of T_Sub then there is a type S such that S <: T and Gamma \\ x:S1.t2 S. The IH for the typing subderivation tells us that there is some type S2 with S1 -> S2 <: S and x:S1 |- Gamma t2 S2. Picking type S2 gives us what we need, since S1 -> S2 <: T then follows by S_Trans.

# Formally:

```
Lemma typing_inversion_abs : Gamma x S1 t2 T,
Gamma (abs x S1 t2) T ->
S2,
Arrow S1 S2 <: T
(x > S1 ; Gamma) t2 S2.
```

# Similarly...

```
Lemma typing_inversion_var : Gamma x T,
Gamma (var x) T ->
S,
Gamma x = Some S S <: T.
```

```
Lemma typing_inversion_app : Gamma t1 t2 T2,
Gamma (app t1 t2) T2 ->
T1,
Gamma t1 (Arrow T1 T2)
Gamma t2 T1.
```

```
Lemma typing_inversion_true : Gamma T,
Gamma tru T ->
Bool <: T.
```

```
Lemma typing_inversion_false : Gamma T,
Gamma fls T ->
```