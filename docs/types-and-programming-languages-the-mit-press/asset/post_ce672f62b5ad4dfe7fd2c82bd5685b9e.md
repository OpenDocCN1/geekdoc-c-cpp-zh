
## Figure 16-1: Subtype relation with records (compact version)

S <: S (S-REFL) | T1 <: S1   S2 <: T2 (S-ARROW)
S <: U   U <: T | S1 -> S2 <: T1 -> T2
----------------------- (S-TRANS) -----------------------
S <: T
S <: Top (S-TOP)
{l_i : T_i} ... (k_j : S_j) ...
k_j = T_j implies S_j <: T_j
{k_j : S_j} ... <: {l_i : T_i} ... (S-RCD)

derivations for records involving combinations of depth, width, and permutation subtyping. Before we can drop S-TRANS, we must first add a rule that bundles depth, width, and permutation subtyping into one:

{l_i : T_i} ... (k_j : S_j) ...
k_j = T_j implies S_j <: T_j
----------------------- (S-RCD)
{k_j : S_j} ... <: {l_i : T_i} ...

## 16.1.1 LEMMA: If S <: T is derivable from the subtyping rules including S-RCD-DEPTH, S-RCD-WIDTH, and S-RCD-PERM (but not S-RCD), then it can also be derived using S-RCD (and not S-RCD-DEPTH, S-RCD-WIDTH, or S-RCD-PERM), and vice versa.

Proof: Straightforward induction on derivations.

Lemma 16.1.1 justifies eliminating rules S-RCD-DEPTH, S-RCD-WIDTH, and S-RCD-PERM in favor of S-RCD. Figure 16-1 summarizes the resulting system.

Next, we show that, in the system of Figure 16-1, the reflexivity and transitivity rules are inessential.

- 1. S <: S can be derived for every type S without using S-REFL.
- 2. If S <: T is derivable, then it can be derived without using S-TRANS.

Proof: EXERCISE [RECOMMENDED, ***].

## 16.1.3 EXERCISE [*]: If we add the type Bool, how do these properties change?

This brings us to the definition of the algorithmic subtype relation.

## 16.1.4 DEFINITION: The algorithmic subtyping relation is the least relation on types closed under the rules in Figure 16-2.

![](img/98337557cb307c5c7d8819675d41a501_235_0.png)

## Figure 16-2: Algorithmic subtyping

We say that the algorithmic rules are sound because every statement that can be derived from algorithmic rules can also be derived from the declarative rules (the algorithmic rules do not prove anything new), and complete because every statement that can be derived from the declarative rules can also be derived from the algorithmic rules (the algorithmic rules prove everything that could be proved before).

## 16.1.5 PROPOSITION [SOUNDNESS AND COMPLETENESS]: S <: T iff S >>: T.

Proof: Each direction proceeds by induction on derivations, using one of the two previous lemmas.

Now the algorithmic rules, being syntax directed, can be read directly as an algorithm for checking the algorithmic subtype relation (and hence also the declarative subtype relation). In a more conventional pseudocode notation, the algorithm looks like this:

```
subtype(S, T) = if T = Top, then true
                else if S = S1 -> S2 and T = T1 -> T2
                then subtype(T1, S1) ^ subtype(S2, T2)
                else if S = {k_j : S_j | j \in 1..m} and T = {l_i : T_i | i \in 1..n}
                then {l_i | i \in 1..n} \subseteq {k_j | j \in 1..m}
                     ^ for all i there is some j \in 1..m with k_j = l_i
                     and subtype(S_j, T_i)
                else false.
```

A concrete realization of this algorithm in ML appears in Chapter 17.

Finally, we need to verify that the algorithmic subtype relation is total--i.e., that the recursive function subtype derived from the algorithmic rules returns either true or false, for every pair of inputs, after a finite amount of time.

## 16.1.6 PROPOSITION [TERMINATION]: If ⊢ S <: T is derivable, then subtype(S,T) will return true. If not, then subtype(S,T) will return false.

This theorem, together with the soundness and completeness of the algorithmic rules, essentially asserts that the subtype function is a *decision procedure* for the declarative subtype relation.

*Proof:* The first claim is easy to check (by a straightforward induction on a derivation of ⊢ S <: T). Conversely, it is also easy to check that, if subtype(S, T) returns *true*, then ⊢ S <: T. Thus, to establish the second claim, it suffices to show that subtype(S, T) must always return *something*—i.e., that it cannot diverge. This we can do by observing that the sum of the sizes of the input pair S and T is always strictly larger than the sum of the sizes of the arguments to any recursive call that algorithm makes. Since this sum is always positive, an infinite sequence of recursive calls is not possible.

The reader may wonder whether we could have saved ourselves all the work in this section by simply taking the algorithmic definition of the subtype relation as the official definition and never even mentioning the declarative version. The answer is a qualified “Yes.” We can certainly take the algorithmic definition as the official one when defining the calculus, if we prefer. However, this does not actually save much work, because, to show that the typing relation (which depends on the subtype relation) is well-behaved, we will need to know that subtyping is reflexive and transitive, and these proofs involve more or less the same work as we have done here. (On the other hand, language definitions do often adopt an algorithmic presentation of the typing relation. We will see one example of this in Chapter 19.)

## 16.2 Algorithmic Typing

Having gotten the subtype relation under control, we need to do the same with the typing relation. As we saw on page 209, the only non-syntax-directed typing rule is T-SUB, so this is the one we must deal with. As with S-TRANS in the previous section, we cannot simply delete the subsumption rule: we must first examine where it plays a critical role in typing and enrich the other typing rules to achieve the same effects in a more syntax-directed way.

Clearly, one critical use of subsumption is bridging gaps between the types expected by functions and the actual types of their arguments. A term like

```
(Λr:{x:Nat}. r x) {x=0,y=1}
```

is not typable without subsumption.

Perhaps surprisingly, this is the *only* situation where subsumption plays a crucial role in typing. In every other case where subsumption is used in a typing proof, the same statement can be proved by a different derivation in which subsumption is “postponed” by moving it down the tree toward the root. To see why this works, it is instructive to experiment a little with typing derivations involving subsumption, taking each typing rule in turn and thinking about how a derivation ending with this rule can be reorganized if one of its immediate subderivations ends with T-SUB.

For example, suppose we are given a typing derivation ending with T-ABS, whose immediate subderivation ends with T-SUB.

```
Γ, x:S1 |- S2 : S2   S2 <: T2
--------------------------- (T-SUB)
Γ, x:S1 |- S2 : T2
--------------------------- (T-ABS)
Γ |- λx:S1.S2 : S1 -> T2
```

Such a derivation can be rearranged so that subsumption is used *after* the abstraction rule to achieve the same conclusion:

```
Γ, x:S1 |- S2 : S2
--------------------------- (T-ABS)
Γ |- λx:S1.S2 : S1 -> S2   S1 <: S1   S2 <: T2
                                                (S-REFL) (S-ARROW)
                                                S1 -> S2 <: S1 -> T2
Γ |- λx:S1.S2 : S1 -> S2   S1 -> S2 <: S1 -> T2
----------------------------------------------- (T-SUB)
Γ |- λx:S1.S2 : S1 -> T2
```

A more interesting case is the application rule T-APP. Here there are two subderivations, either of which might end with T-SUB. Consider first the case where subsumption appears at the end of the left-hand subderivation.

```
Γ |- S1 : S11 -> S12   S11 -> S12 <: T11 -> T12
                                                (S-ARROW)
Γ |- S1 : T11 -> T12   (T-SUB)
Γ |- S2 : T11
------------------- (T-APP)
Γ |- S1 S2 : T12
```

From the results in the previous section, we may assume that the final rule in the derivation of S11 -> S12 <: T11 -> T12 is neither S-REFL nor S-TRANS. Given the form of its conclusion, this rule can then only be S-ARROW.

...
...
T11 <: S11   S12 <: T12
--------------------------- (S-ARROW)
S11 -> S12 <: T11 -> T12
--------------------------- (T-SUB)
Γ |- S1 : S11 -> S12   S11 -> S12 <: T11 -> T12
--------------------------------------------------- (T-APP)
Γ |- S1 : T11 -> T12
...
--------------------------- (T-APP)
Γ |- S2 : T12
---------------------------
Γ |- S1 S2 : T12
```

Rewriting to eliminate the instance of T-Sub has an interesting effect.

```
...
...
Γ |- S2 : T11   T11 <: S11
------------------------------- (T-SUB)
Γ |- S1 : S11 -> S12   Γ |- S2 : S11
----------------------------------------------- (T-APP)
Γ |- S1 S2 : S12   S12 <: T12
----------------------------------------------- (T-SUB)
Γ |- S1 S2 : T12
```

The right-hand subderivation of the original instance of S-ARROW has been pushed down to the bottom of the tree, where a new instance of T-SUB raises the type of the whole application node. On the other hand, the left-hand subderivation has been pushed up into the derivation for the argument S2.

Suppose instead that the instance of T-Sub that we want to relocate occurs at the end of the right-hand subderivation of an instance of T-APP.

```
...
...
Γ |- S2 : T2   T2 <: T11
------------------------------- (T-SUB)
Γ |- S1 : T11 -> T12   Γ |- S2 : T11
----------------------------------------------- (T-APP)
Γ |- S1 S2 : T12
```

The only thing we can do with this instance of T-SUB is to move it over into the left-hand subderivation—partly reversing the previous transformation.

```
...
...
T2 <: T11   T12 <: T12
--------------------------- (S-REFL)
T11 -> T12 <: T2 -> T12   ...
--------------------------- (S-ARROW)
Γ |- S1 : T11 -> T12   Γ |- S2 : T2
----------------------------------------------- (T-SUB)
Γ |- S1 S2 : T12
```

So we see that the use of subsumption for promoting the result type of an application can be moved down past the T-APP rule, but that the use of subsumption for matching the argument type and the domain type of the function cannot be eliminated. It can be moved from one premise to the other—we
