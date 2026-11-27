{c:Nat, a:Nat} ---> {Nat,Top,Nat}  i.e., (Nat, (Top,(Nat,Top)))

The encoding of record values doesn't change at all. It is easy (and instructive) to check that the subtyping rules above are validated by the encoding.

# Exercises

# Exercise: 2 stars, standard (variations)

Each part of this problem suggests a different way of changing the definition of the STLC with Unit and subtyping. (These changes are not cumulative: each part starts from the original language.) In each part, list which properties (Progress, Preservation, both, or neither) become false. If a property becomes false, give a counterexample.

+   - Suppose we add the following typing rule:
+     Gamma |- t : S1->S2
+     S1 <: T1   T1 <: S1   S2 <: T2
+     -------------------------------
+     Gamma |- t : T1->T2   (T_Funny1)

+   - Suppose we add the following reduction rule:
+     unit --> (\x:Top. x)   (ST_Funny21)

+   - Suppose we add the following subtyping rule:
+     Unit <: Top->Top   (S_Funny3)

+   - Suppose we add the following subtyping rule:
+     Top->Top <: Unit   (S_Funny4)

+   - Suppose we add the following reduction rule:
+     (unit t) --> (t unit)   (ST_Funny5)

+   - Suppose we add the same reduction rule and a new typing rule:
+     (unit t) --> (t unit)   (ST_Funny5)
+     empty   unit   Top->Top   (T_Funny6)

+   - Suppose we change the arrow subtyping rule to: