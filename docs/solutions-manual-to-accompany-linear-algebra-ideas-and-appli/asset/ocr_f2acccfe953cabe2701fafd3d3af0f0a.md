As we progress in our study of linear algebra, it will be important to keep track of exactly which facts can be proved directly from the vector space properties and which require additional structure. We do this with the concept of “vector space.”

# Definition 1.6 A set V is a vector space if it has a rule of addition and a rule of scalar multiplication defined on it so that all the vector space properties (a)–(j) of Theorem 1.1 hold. By a rule of addition we mean a well-defined process for taking an arbitrary pair of elements X and Y from V and producing a third element X + Y in V. (Note that the sum must lie in V.) By a rule of scalar multiplication we mean a well-defined process for taking an arbitrary scalar c and an arbitrary element X of V and producing a second element cX of V.

The following theorem summarizes our discussion of functions. We leave most of the proof as an exercise.

# Theorem 1.2 The set F(R) of real valued functions on R is a vector space under the operations defined by formula (1.6).

# EXAMPLE 1.5 Prove vector space property (h) for F(R).

Solution. Let f(x) and g(x) be real-valued functions and let k ∈ R. Then

```
(k(f + g))(x) = k(f + g)(x)
= k(f(x) + g(x))
= kf(x) + kg(x)
= (kf + kg)(x)
```

showing that k(f + g) = kf + kg, as desired.

Any concept defined for M(m, n) solely in terms of addition and scalar multiplication will be meaningful in any vector space V. One simply replaces M(m, n) by V where V is a general vector space. Specifically:

+   (a) The concept an element C in V depending on a set S = {A1, A2, ..., Ak} of elements of V is defined as in Definition 1.3.
+   (b) The concepts of linear independence/dependence for a set S = {A1, A2, ..., Ak} of elements of V are defined as in Definition 1.4.
+   (c) The concept of the span of a set S = {A1, A2, ..., Ak} of elements of V is defined as in Definition 1.5.

# EXAMPLE 1.6 Show that the set of functions {sin^2 x, cos^2 x, 1} is linearly dependent in F(R).