![](bbox=[0.13, 0.13, 0.86, 0.23])

# Figure 26-2: "Full" bounded quantification

fiers, we carry the bound from the abstraction into the context during the typechecking of the body,

```
\(\frac{\Gamma, X<:T \vdash t_2 : T_2}{\Gamma \vdash \forall<: X:T. t_2 : \forall<: X:T. T_2}\) (T-TABS)
```

and in the elimination rule we check that the supplied type argument actually satisfies the bound:

```
\(\frac{\Gamma \vdash t_1 : \forall<: X:T_{11}. T_{12} \quad \Gamma \vdash t_2 : T_{11}}{\Gamma \vdash t_1 [T_2] : [X \mapsto T_2] T_{12}}\) (T-TAPP)
```

# Full F_<

In kernel F_<, two quantified types can be compared only if their upper bounds are identical. If we think of a quantifier as a sort of arrow type (whose elements are functions from types to terms), then the kernel rule corresponds to a "covariant" restriction of the standard subtyping rule for arrows, in which the domain of an arrow type is not allowed to vary in subtypes:

```
\(\frac{S_2 <: T_2}{U \to S_2 <: U \to T_2}\)
```

This restriction looks rather unnatural, both for arrows and for quantifiers. This analogy suggests that we should refine the kernel S-ALL rule to allow contravariant subtyping in the "left-hand side" of bounded quantifiers, as shown in Figure 26-2.

Intuitively, the full version of S-ALL can be understood as follows. A type T = \(\forall<: X:T_1. T_2\) describes a collection of functions from types to values, each mapping subtypes of T_1 to instances of T_2. If T_1 is a subtype of S_1, then the domain of T is smaller than that of S = \(\forall<: X:S_1. S_2\), so S is a stronger constraint and describes a smaller collection of polymorphic values. Moreover, if, for each type U that is an acceptable argument to the functions in both collections (i.e., one that satisfies the more stringent requirement U <: T_1), the