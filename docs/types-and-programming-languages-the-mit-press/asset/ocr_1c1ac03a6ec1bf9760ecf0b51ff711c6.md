Case T-APP: t = t1 t2 |- t1 : T11 -> T12 |- T = T12 |- t2 : T11
From the induction hypothesis, we obtain |- t1 : M1 and |- t2 : M2, with |- M1 <: T11 -> T12 and |- M2 <: T11. Let N1 be the least nonvariable supertype of M1 -> e, |- M1 |- N1. By part (2) of Lemma 28.1.1, |- N1 <: T11 -> T12. Since we know that N1 is not a variable, the inversion lemma for the subtype relation (26.4.10) tells us that N1 = N11 -> N12, with |- T11 <: N11 and |- T12 <: N12. By transitivity, |- M2 <: N11, so rule TA-TAPP applies to give us |- t1 t2 : N12, which satisfies the requirements.

Case T-TABS: t = \lambda<:X.T1 . T2 |- X:<:T1 |- t2 : T2 |- T = \forall X:<:T1 . T2
By the induction hypothesis, |- X:<:T1 |- t2 : M2 for some M2 with |- X:<:T1 |- M2 <: T2. By TA-TABS, |- t : \forall X:<:T1 . M2. By S-ALL, |- T = \forall X:<:T1 . M2 <: \forall X:<:T1 . T2.

Case T-TAPP: t = t1 [T2] |- t1 : \forall X:<:T11 . T12 |- T = [X -> T2]T12 |- T2 <: T11
By the induction hypothesis, we have |- t1 : M1, with |- M1 <: \forall X:<:T11 . T12. Let N1 be the least nonvariable supertype of M1 -> e, |- M1 |- N1. By the exercise (28.1.1), |- N1 <: \forall X:<:T1 . T12. But we know that N1 is not a variable, so the inversion lemma for the subtype relation (26.4.10) tells us that N1 = \forall X:<:T1 . N2, with |- X:<:T1 |- N2 <: T12. Rule TA-TAPP gives us |- t1 [T2] : [X -> T2]N12, and the preservation of subtyping under substitution (Lemma 26.4.8) yields |- [X -> T2]N12 <: [X -> T2]T12 = T.

Case T-SUB: |- t : S |- S <: T
By the induction hypothesis, |- t : M with |- M <: S. By transitivity, |- M <: T.

# 28.2.2 COROLLARY [DECIDABILITY OF TYPING]: The kernel F_<: typing relation is decidable, given a decision procedure for the subtype relation.

Proof. For any |- and t, we can check whether there is some T such that |- t : T by using the algorithmic typing rules to generate a proof of |- t : T. If we succeed, then this T is also a type for t in the original typing relation, by part (1) of 28.2.1. If not, then part (2) of 28.2.1 implies that t has no type in the original typing relation. Finally, note that the algorithmic typing rules correspond to a terminating algorithm, since they are syntax directed (at most one applies to a given term t) and they always reduce the size of t when read from bottom to top.

# 28.2.3 EXERCISE [**]: Where do the proofs above need to be changed for full F_<: ?