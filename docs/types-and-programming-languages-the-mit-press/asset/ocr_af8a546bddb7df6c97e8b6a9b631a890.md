Formally, we define the syntax of nameless terms almost exactly like the syntax of ordinary terms (5.3.1). The only difference is that we need to keep careful track of how many free variables each term may contain. That is, we distinguish the sets of terms with no free variables (called the 0-terms), terms with at most one free variable (1-terms), and so on.

# 6.1.2 DEFINITION [TERMS]: Let T be the smallest family of sets {T0, T1, T2, ...} such that

+   1. k ∈ Tn whenever 0 ≤ k < n;
+   2. if t1 ∈ Tn and n > 0, then λ.t1 ∈ Tn-1;
+   3. if t1 ∈ Tn and t2 ∈ Tn, then (t1 t2) ∈ Tn.

(Note that this is a standard inductive definition, except that what we are defining is a family of sets indexed by numbers, rather than a single set). The elements of each Tn are called n-terms.

The elements of Tn are terms with at most n free variables, numbered between 0 and n - 1 : a given element of Tn need not have free variables with all these numbers, or indeed any free variables at all. When T is closed, for example, it will be an element of Tn for every n.

Note that each (closed) ordinary term has just one de Bruijn representation, and that two ordinary terms are equivalent modulo renaming of bound variables iff they have the same de Bruijn representation.

To deal with terms containing free variables, we need the idea of a naming context. For example, suppose we want to represent λx. y x as a nameless term. We know what to do with x, but we cannot see the binder for y, so it is not clear what “far away” it might be and we do not know what number to assign to it. The solution is to choose, once and for all, an assignment (called a naming context) of de Bruijn indices to free variables, and use this assignment consistently when we need to choose numbers for free variables. For example, suppose that we choose to work under the following naming context:

```
Γ = x |- 4
    y |- 3
    z |- 2
    a |- 1
    b |- 0
```

Then x (y z) would be represented as 4 (3 2), while λw. y w would be represented as λ. 4 0 and λw. λa. x as λ.λ.6.

Since the order in which the variables appear in Γ determines their numerical indices, we can write it compactly as a sequence.