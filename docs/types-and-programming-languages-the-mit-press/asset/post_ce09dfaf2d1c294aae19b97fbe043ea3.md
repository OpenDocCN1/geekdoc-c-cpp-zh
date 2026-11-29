
## Algorithmic subtyping

Γ ⊢ S <: Top (SA-TOP)

Γ ⊢ X <: X (SA-REFL-TVAR)

X<:U ∈ Γ   Γ ⊢ U <: T
Γ ⊢ X <: T (SA-TRANS-TVAR)

Γ ⊢ T1 <: S1   Γ ⊢ S2 <: T2
Γ ⊢ S1 → S2 <: T1 → T2 (SA-ARROW)

Γ, X<:U1 ⊢ S2 <: T2
Γ ⊢ ∀X<:U1.S2 <: ∀X<:U1.T2 (SA-ALL)

Figure 28-3: Algorithmic subtyping for kernel F<:

that captures exactly this pattern of variable lookup followed by transitivity, and showing that replacing the transitivity and variable rules by this one does not change the set of derivable subtyping statements.

These changes lead us to the algorithmic subtype relation for kernel F<:, shown in Figure 28-3. We add an arrowhead to the turnstile symbol in algorithmic typing statements so that we can distinguish them from original typing statements in discussions involving both.

The fact that the new SA-REFL-TVAR and SA-TRANS-TVAR rules are sufficient replacements for the old reflexivity and transitivity rules is captured by the next two lemmas.

### 28.3.1 LEMMA [REFLEXIVITY OF THE ALGORITHMIC SUBTYPE RELATION]: Γ ⊢ T <: T is provable for every Γ and T.

Proof: By induction on T.

### 28.3.2 LEMMA [TRANSITIVITY OF THE ALGORITHMIC SUBTYPE RELATION]: If Γ ⊢ S <: Q and Γ ⊢ Q <: T, then Γ ⊢ S <: T.

Proof: By induction on the sum of the sizes of the two derivations. Given two derivations, we proceed by a case analysis of the final rules in both.

If the right-hand derivation is an instance of SA-Top, then we are done, since Γ ⊢ S <: Top by SA-Top. If the left-hand derivation is an instance of SA-Top, then Q = Top and by looking at the algorithmic rules we see that the right-hand derivation must also be an instance of SA-Top.

If either derivation is an instance of SA-REFL-TVAR, then we are again done since the other derivation is exactly the desired result.

If the left-hand derivation ends with an instance of SA-TRANS-TVAR, then S = Y with Y<:U ∈ Γ and we have a subderivation with conclusion Γ ⊢ U <: Q, By the induction hypothesis, Γ ⊢ U <: T, and, by SA-TRANS-TVAR again, Γ ⊢ Y <: T, as required.

If the left-hand derivation ends with an instance of SA-ARROW, then we have S = S1 → S2 and Q = Q1 → Q2, with subderivations Γ ⊢ Q1 <: S1 and Γ ⊢ S2 <: Q2. But since we have already considered the case where the right-hand derivation is SA-TOP, the only remaining possibility is that this derivation also ends with SA-ARROW; we therefore have T = T1 → T2 and two more subderivations Γ ⊢ T1 <: Q1 and Γ ⊢ Q2 <: T2. We now apply the induction hypothesis twice, obtaining Γ ⊢ T1 <: S1 and Γ ⊢ S2 <: T2. SA-ARROW now yields Γ ⊢ S1 → S2 <: T1 → T2, as required.

If the case where the left-hand derivation ends with an instance of SA-ALL, the argument is similar. We have S = ∀X<:U1.S2 and Q = ∀X<:U1.Q2, with a subderivation Γ, X<:U1 ⊢ S2 <: Q2. But again, since we have already considered the case where the right-hand derivation is SA-TOP, it must end with SA-ALL, so T = ∀X<:U1.T2 with a subderivation Γ, X<:U1 ⊢ Q2 <: T2. We apply the induction hypothesis to obtain Γ, X<:U1 ⊢ S2 <: T2, and SA-ALL to obtain Γ ⊢ ∀X<:U1.S2 <: ∀X<:U1.T2.

### 28.3.3 THEOREM [SOUNDNESS AND COMPLETENESS OF ALGORITHMIC SUBTYPING]: Γ ⊢ S <: T iff Γ ⊢ S <: T.

Proof: Both directions proceed by induction on derivations. Soundness (⇒) is routine. Completeness (⇐) relies on Lemmas 28.3.1 and 28.3.2.

Finally, we need to check that the subtyping rules define an algorithm that is total—i.e., that terminates on all inputs. We do this by assigning a weight to each subtyping statement and checking that the algorithmic rules all have conclusions with strictly greater weight than their premises.

### 28.3.4 DEFINITION: The weight of a type T in a context Γ, written weightΓ(T), is defined as follows:

- weightΓ(X) = weightΓ(U1) + 1 if Γ = Γ1, X<:U1, Γ2
- weightΓ(Top) = 1
- weightΓ(T1 → T2) = weightΓ(T1) + weightΓ(T2) + 1
- weightΓ(∀X<:T1.T2) = weightΓ,X<:T1(T2) + 1

The weight of a subtyping statement Γ ⊢ S <: T is the maximum weight of S and T in Γ.

### 28.3.5 THEOREM: The subtyping algorithm terminates on all inputs.

Proof: The weight of the conclusion in an instance of any of the algorithmic subtyping rules is strictly greater than the weight of any of the premises.

### 28.3.6 COROLLARY: Subtyping in kernel F<: is decidable.

| Left Column | Right Column |
| :--- | :--- |
| **Algorithmic subtyping** | |
| Γ ⊢ S <: Top (SA-TOP) | Γ ⊢ T1 <: S1   Γ ⊢ S2 <: T2 (SA-ARROW)<br>Γ ⊢ S1 → S2 <: T1 → T2 |
| Γ ⊢ X <: X (SA-REFL-TVAR) | |
| X<:U ∈ Γ   Γ ⊢ U <: T (SA-TRANS-TVAR) | Γ ⊢ T1 <: S1   Γ, X<:T1 ⊢ S2 <: T2 (SA-ALL) |
| Γ ⊢ X <: T | Γ ⊢ ∀X<:S1 . S2 <: ∀X<:T1 . T2 |

Figure 28-4: Algorithmic subtyping for full F<:

## 28.4 Subtyping in Full F<:

The subtype checking algorithm for full F<:, summarized in Figure 28-4, is nearly the same as for kernel F<:: the only change is replacing SA-ALL with its more flexible variant. As with kernel F<:, the soundness and completeness of this algorithmic relation with respect to the original subtyping relation follow directly from the fact that the algorithmic relation is reflexive and transitive.

For reflexivity, the argument is exactly the same as before, but transitivity is a bit more delicate. To see why, recall the proof of transitivity for kernel F<: from the previous section (Lemma 28.3.2). The idea there was to take two subtyping derivations ending with the statements Γ ⊢ S <: Q and Γ ⊢ Q <: T, and to show how to rearrange their subderivations to construct a derivation of Γ ⊢ S <: T without using the transitivity rule, given (as an induction hypothesis) that it is possible to do the same with pairs of smaller derivations. Now, suppose we have two derivations ending with the new SA-ALL rule:

::
Γ ⊢ Q1 <: S1   Γ, X<:Q1 ⊢ S2 <: Q2
-----------------------------------------------
Γ ⊢ ∀X<:S1 . S2 <: ∀X<:Q1 . Q2

::
Γ ⊢ T1 <: Q1   Γ, X<:T1 ⊢ Q2 <: T2
-----------------------------------------------
Γ ⊢ ∀X<:Q1 . Q2 <: ∀X<:T1 . T2

Following the pattern of the earlier proof, we would like to use the induction hypothesis to combine the left- and right-hand subderivations and finish with a single use of SA-ALL with the conclusion Γ ⊢ ∀X<:S1 . S2 <: ∀X<:T1 . T2. For the left-hand subderivations, there is no problem; the induction hypothesis gives us a transitivity-free derivation of Γ ⊢ T1 <: S1. For the right-hand subderivations, however, the induction hypothesis does not apply because the contexts in the subderivations are different—the upper bound for X is Q1 in one and T1 in the other.

Fortunately, we know a way to make the contexts the same: the narrowing property from Chapter 26 (Lemma 26.4.5) tells us that a valid subtyping statement remains valid if we replace a bound in the context by one of its subtypes. So it would seem we can just narrow the subderivation of Γ, X:Q1 ⊢ S2 <: Q2 to Γ, X:T1 ⊢ S2 <: Q2, thereby enabling the induction hypothesis.

However, we need to be a little careful. Lemma 26.4.5 shows that we can take any derivation and construct a derivation with a narrowed conclusion, but it does not guarantee that the new derivation will be the same size as the old one. Indeed, if we examine the lemma's proof, it is clear that narrowing generally yields a bigger derivation, since it involves splicing in a copy of an arbitrarily large derivation at each place where the S-TVAR axiom is used to look up the variable being narrowed. Moreover, this splicing operation involves creating new instances of transitivity, which is precisely the rule that we are trying to show is admissible in the present system.

The solution to these difficulties is to prove transitivity and narrowing together, using an induction hypothesis based on the size of the intermediate type Q in the transitivity property and the original bound Q in the narrowing property.

We preface this argument with an easy lemma recording the fact that permuting the order or adding fresh type variable bindings to the context does not invalidate any derivable subtyping statements.

### 28.4.1 LEMMA [PERMUTATION AND WEAKENING]:

- 1. Suppose that Δ is a well-formed permutation of Γ (cf. 26.4.1). If Γ ⊢ S <: T, then Δ ⊢ S <: T.
- 2. If Γ ⊢ S <: T and dom(Δ) ∩ dom(Γ) = ∅, then Γ, Δ ⊢ S <: T.

Proof: Routine inductions. Part (1) is used in the SA-ALL case of part (2).

### 28.4.2 LEMMA [TRANSITIVITY AND NARROWING FOR FULL F<:]:

- 1. If Γ ⊢ S <: Q and Γ ⊢ Q <: T, then Γ ⊢ S <: T.
- 2. If Γ, X<:Q, Δ ⊢ M <: N and Γ ⊢ P <: Q then Γ, X<:P, Δ ⊢ M <: N.

Proof: The two parts are proved simultaneously, by induction on the size of Q. At each stage of the induction, the argument for part (2) assumes that part (1) has been established already for the Q in question; part (1) uses part (2) only for strictly smaller Qs.

- 1. We proceed by an inner induction on the size of the first given derivation, with a case analysis on the final rules in both derivations. All but one of the
