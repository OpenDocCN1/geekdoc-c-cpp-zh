# # 16 Metatheory of Subtyping

The definition in the previous chapter of the simply typed lambda-calculus with subtyping is not immediately suitable for implementation. Unlike the other calculi we have seen, the rules of this system are not syntax-directed—they cannot just be “read from bottom to top” to yield a typechecking algorithm. The main culprits are the rules of subsumption (T-Sub) in the typing relation and transitivity (S-TRANS) in the subtype relation.

The reason T-Sub is problematic is that the term in its conclusion is specified as a bare metavariable t:

![](bbox=[0.45, 0.46, 0.6, 0.5])

Every other typing rule specifies a term of some specific form—T-App applies only to lambda-abstractions, T-Var only to variables, etc.—while T-Sub can be applied to *any* kind of term. This means that, if we are given a term t whose type we are trying to calculate, it will always be possible to apply either T-Sub or the other rule whose conclusion matches the shape of t.

S-TRANS is problematic for the same reason—its conclusion overlaps with the conclusions of all the other rules.

![](bbox=[0.45, 0.66, 0.6, 0.7])

Since S and T are bare metavariables, we can potentially use S-TRANS as the final rule in a derivation of any subtyping statement. Thus, a naive “bottom to top” implementation of the subtyping rules would never know whether to try using this rule or whether to try another rule whose more specific conclusion also matches the two types whose membership in the subtype relation we are trying to check.

The calculus studied in this chapter is the simply typed lambda-calculus with subtyping (Figure 15-1 and records (15-3). The corresponding OCaml implementation is rcdsub, §16.3 also deals with booleans and conditionals (8-1); the OCaml implementation for this section is joinsub. §16.4 extends the discussions to Bot; the corresponding implementation is bot.