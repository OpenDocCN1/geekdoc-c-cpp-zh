9.3.2 SOLUTION: Suppose, for a contradiction, that the term x x does have a type T. Then, by the inversion lemma, the left-hand subterm (x) must have a type T1 -> T2 and the right-hand subterm (also x) must have type T1. Using the various case of the inversion lemma, we find that x:T1 -> T2 and x:T1 must both come from assumptions in Gamma. Since there can only be one binding for x in Gamma, this means that T1 -> T2 = T1. But this means that size(T1) is strictly greater than size(T1 -> T2), an impossibility, and we have our contradiction.

Notice that if types were allowed to be infinitely large, then we could construct a solution to the equation T1 -> T2 = T1. We will return to this point in detail in Chapter 20.

9.3.3 SOLUTION: Suppose that Gamma |- t : S and Gamma |- t : T. We show, by induction on a derivation of Gamma |- t : T, that S = T.

Case T-VAR:
t = x
with x:T in Gamma

By case (1) of the inversion lemma (9.3.1), the final rule in any derivation of Gamma |- t : S must also be T-VAR, and S = T.

Case T-ABS:
t = \lambda y:T2. t1
T = T2 -> T1
Gamma, y:T2 |- t1 : T1

By case (2) of the inversion lemma, the final rule in any derivation of Gamma |- t : S must also be T-ABS, and this derivation must have a subderivation with conclusion Gamma, y:T2 |- t1 : S1, with S = T2 -> S1. By the induction hypothesis (on the subderivation with conclusion Gamma, y:T2 |- t1 : T1), we obtain S1 = T1, from which S = T is immediate.

Case T-APP, T-TRUE, T-FALSE, T-IF:
Similar.

9.3.9 SOLUTION: By induction on a derivation of Gamma |- t : T. At each step of the induction, we assume that the desired property holds for all subderivations (i.e., that if Gamma |- s : S and s ---> s', then Gamma |- s' : S, whenever Gamma |- s : S is proved by a subderivation of the present one) and proceed by case analysis on the last rule used in the derivation.

Case T-VAR:
t = x
x:T in Gamma

Can't happen (there are no evaluation rules with a variable as the left-hand side).

Case T-ABS:
t = \lambda x:T1. t2

Can't happen.