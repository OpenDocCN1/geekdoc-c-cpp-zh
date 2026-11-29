by the unqualified term “substitution.” We can achieve the desired effect by adding another side condition to the second clause of the abstraction case:

```
[x ↝ s]x       = s
[x ↝ s]y       = y                   if y ≠ x
[x ↝ s](λy . t₁) = { λy . t₁          if y = x
                   { λx . [x ↝ s]t₁    if y ≠ x and y ∉ FV(s)
[x ↝ s](t₁ t₂) = ([x ↝ s]t₁ [x ↝ s]t₂
```

Now we are almost there: this definition of substitution does the right thing when it does *anything at all*. The problem now is that our last fix has changed substitution into a partial operation. For example, the new definition does not give any result at all for [x − y z](λx . x y): the bound variable y of the term being substituted into is not equal to x, but it does appear free in (z y), so none of the clauses of the definition apply.

One common fix for this last problem in the type systems and lambda-calculus literature is to work with terms “up to renaming of bound variables,” (Church used the term *alpha-conversion* for the operation of consistently renaming a bound variable in a term. This terminology is still common— we could just as well say that we are working with terms “up to alpha-conversion.”)

# 5.3.4 CONVENTION: Terms that differ only in the names of bound variables are interchangeable in all contexts.

What this means in practice is that the name of any λ-bound variable can be changed to another name (consistently making the same change in the body of the λ), at any point where this is convenient. For example, if we want to calculate [x − y z](λy . x y), we first rewrite (λy . x y) as, say, (λw . x w). We then calculate [x − y z](λw . x w), giving (λw . z w).

This convention renders the substitution operation as good as total,” since whenever we find ourselves about to apply it to arguments for which it is undefined, we can rename as necessary, so that the side conditions are satisfied. Indeed, having adopted this convention, we can formulate the definition of substitution a little more tersely. The first clause for abstractions can be dropped, since we can always assume (renaming if necessary) that the bound variable y is different from both x and the free variables of s. This yields the final form of the definition.

# 5.3.5 DEFINITION [SUBSTITUTION]:

```
[x ↝ s]x       = s
[x ↝ s]y       = y                   if y ≠ x
[x ↝ s](λy . t₁) = λy . [x ↝ s]t₁    if y ≠ x and y ∉ FV(s)
[x ↝ s](t₁ t₂) = ([x ↝ s]t₁ [x ↝ s]t₂
```