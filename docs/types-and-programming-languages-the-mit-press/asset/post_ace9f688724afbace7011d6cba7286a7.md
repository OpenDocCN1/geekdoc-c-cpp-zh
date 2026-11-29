
by the unqualified term “substitution.” We can achieve the desired effect by adding another side condition to the second clause of the abstraction case:

```
[x ↝ s]x       = s
[x ↝ s]y       = y                   if y ≠ x
[x ↝ s](λy . t₁) = { λy . t₁          if y = x
                   { λx . [x ↝ s]t₁    if y ≠ x and y ∉ FV(s)
[x ↝ s](t₁ t₂) = ([x ↝ s]t₁ [x ↝ s]t₂)
```

Now we are almost there: this definition of substitution does the right thing when it does *anything at all*. The problem now is that our last fix has changed substitution into a partial operation. For example, the new definition does not give any result at all for [x ↝ y z](λx . x y): the bound variable y of the term being substituted into is not equal to x, but it does appear free in (z y), so none of the clauses of the definition apply.

One common fix for this last problem in the type systems and lambda-calculus literature is to work with terms “up to renaming of bound variables” (Church used the term *alpha-conversion* for the operation of consistently renaming a bound variable in a term. This terminology is still common— we could just as well say that we are working with terms “up to alpha-conversion.”)

### 5.3.4 CONVENTION: Terms that differ only in the names of bound variables are interchangeable in all contexts.

What this means in practice is that the name of any λ-bound variable can be changed to another name (consistently making the same change in the body of the λ), at any point where this is convenient. For example, if we want to calculate [x ↝ y z](λy . x y), we first rewrite (λy . x y) as, say, (λw . x w). We then calculate [x ↝ y z](λw . x w), giving (λw . z w).

This convention renders the substitution operation as good as total” since whenever we find ourselves about to apply it to arguments for which it is undefined, we can rename as necessary, so that the side conditions are satisfied. Indeed, having adopted this convention, we can formulate the definition of substitution a little more tersely. The first clause for abstractions can be dropped, since we can always assume (renaming if necessary) that the bound variable y is different from both x and the free variables of s. This yields the final form of the definition.

### 5.3.5 DEFINITION [SUBSTITUTION]:

```
[x ↝ s]x       = s
[x ↝ s]y       = y                   if y ≠ x
[x ↝ s](λy . t₁) = λy . [x ↝ s]t₁    if y ≠ x and y ∉ FV(s)
[x ↝ s](t₁ t₂) = ([x ↝ s]t₁ [x ↝ s]t₂)
```

### Figure 5-3: Untyped lambda-calculus (λ)

| Syntax | Evaluation | |
|---|---|---|
| t ::= | | t --> t' |
| x | | |
| λx. t | t₁ --> t₁' | |
| t t | | (E-APP1) |
| | t₁ t₂ --> t₁' t₂ | |
| v ::= | | |
| λx. t | t₂ --> t₂' | |
| | | (E-APP2) |
| | v₁ t₂ --> v₁ t₂' | |
| terms: | | |
| variable | (λx. t₁₂) v₂ --> [x -> v₂]t₁₂ | (E-APPABS) |
| abstraction | | |
| application | | |
| values: | | |
| abstraction value | | |

### Operational Semantics

The operational semantics of lambda-terms is summarized in Figure 5-3. The set of values here is more interesting than we saw in the case of arithmetic expressions. Since (call-by-value) evaluation stops when it reaches a lambda, values can be arbitrary lambda-terms.

The evaluation relation appears in the right-hand column of the figure. As in evaluation for arithmetic expressions, there are two sorts of rules: the **computation rule** E-APPABS and the **congruence rules** E-APP1 and E-APP2.

Notice how the choice of metavariables in these rules helps control the order of evaluation. Since v₂ ranges only over values, the left-hand side of rule E-APPABS can match any application whose right-hand side is a value. Similarly, rule E-APP1 applies to any application whose left-hand side is _not_ a value, since t₁ can match any term whatsoever, but the premise further requires that t₁ can take a step. E-APP2, on the other hand, cannot fire until the left-hand side is a value so that it can be bound to the value-metavariable v. Taken together, these rules completely determine the order of evaluation for an application t₁ t₂: we first use E-APP1 to reduce t₁ to a value, then use E-APP2 to reduce t₂ to a value, and finally use E-APPABS to perform the application itself.

- 5.3.6 EXERCISE [**]*: Adapt these rules to describe the other three strategies for evaluation—full beta-reduction, normal-order, and lazy evaluation. □

Note that, in the pure lambda-calculus, lambda-abstractions are the only possible values, so if we reach a state where E-APP1 has succeeded in reducing t₁ to a value, then this value must be a lambda-abstraction. This observation fails, of course, when we add other constructs such as primitive booleans to the language, since these introduce forms of values other than abstractions.

- 5.3.7 EXERCISE [**]*: Exercise 3.5.16 gave an alternative presentation of the operational semantics of booleans and arithmetic expressions in which stuck terms are defined to evaluate to a special constant wrong. Extend this semantics to ΔNB.

- 5.3.8 EXERCISE [**]*: Exercise 4.2.2 introduced a “big-step” style of evaluation for arithmetic expressions, where the basic evaluation relation is “term t evaluates to final result v.” Show how to formulate the evaluation rules for lambda-terms in the big-step style.

## 5.4 Notes

The untyped lambda-calculus was developed by Church and his co-workers in the 1920s and ’30s (Church, 1941). The standard text for all aspects of the untyped lambda-calculus is Barendregt (1984); Hindley and Seldin (1986) is less comprehensive, but more accessible. Barendregt’s article (1990) in the Handbook of Theoretical Computer Science is a compact survey. Material on lambda-calculus can also be found in many textbooks on functional programming languages (e.g. Abelson and Sussman, 1985; Friedman, Wand, and Haynes, 2001; Peyton Jones and Lester, 1992) and programming language semantics (e.g. Schmidt, 1986; Gunter, 1992; Winskel, 1993; Mitchell, 1996). A systematic method for encoding a wide variety of data structures as lambda-terms can be found in Böhm and Berarducci (1985).

Despite its name, Curry denied inventing the idea of currying. It is commonly credited to Schönfinkel (1924), but the underlying idea was familiar to a number of 19th-century mathematicians, including Frege and Cantor.

## 6 Nameless Representation of Terms

In the previous chapter, we worked with terms “up to renaming of bound variables,” introducing a general convention that bound variables can be renamed, at any moment, to enable substitution or because a new name is more convenient for some other reason. In effect, the “spelling” of a bound variable name is whatever we want it to be. This convention works well for discussing basic concepts and for presenting proofs cleanly, but for building an implementation we need to choose a single representation for each term; in particular, we must decide how occurrences of variables are to be represented. There is more than one way to do this:

- 1. We can represent variables symbolically, as we have done so far, but replace the convention about implicit renaming of bound variables with an operation that explicitly replaces bound variables with “fresh” names during substitution as necessary to avoid capture.

- 2. We can represent variables symbolically, but introduce a general condition that the names of all bound variables must all be different from each other and from any free variables we may use. This convention (sometimes called the _Barendregt convention_) is more stringent than ours, since it does not allow renaming “on the fly” at arbitrary moments. However, it is not stable under substitution (or beta-reduction): since substitution involves copying the term being substituted, it is easy to construct examples where the result of substitution is a term in which some $\lambda$-abstractions have the same bound variable name. This implies that each evaluation step involving substitution must be followed by a step of renaming to restore the invariant.

- 3. We can devise some “canonical” representation of variables and terms that does not require renaming.

The system studied in this chapter is the pure untyped lambda-calculus, $\lambda$ (Figure 5-3). The associated OCaml implementation is fulluntyped.
