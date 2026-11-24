the occurrence of x after the * is bound by a different lambda than the outer x. Also, the first occurrence of y is bound, while the second occurrence is free. In fact, applying the functions defined by the lambdas gives the following reduction:

```
(\lambda x. + (\lambda y. ((\lambda x. (* x y)) 2) x) y) =>

(\lambda x. + (\lambda y. (* 2 y)) x) y) =>

(\lambda x. + (* 2 x) y)
```

When reducing expressions that contain multiple bindings with the same name, care must be taken not to confuse the scopes of the bindings—sometimes renaming is necessary (discussed shortly).

We can view lambda calculus as modeling functional programming by considering a lambda abstraction as a function definition and the juxtaposition of two expressions as function application. As a model, however, lambda calculus is extremely general. For example, nothing prevents us in lambda calculus from applying a function to itself or even defining a function that takes a function parameter and applies it to itself: (x x) and (\lambda x. x x) are legal expressions in lambda calculus. A more restrictive form of lambda calculus, called the typed lambda calculus, includes the notion of data type from programming languages, thus reducing the set of expressions that are allowed. We will not consider the typed lambda calculus further.

Since lambda calculus is so general, however, very precise rules must be given for transforming expressions, such as substituting values for bound variables. These rules have historical names, such as “alpha-conversion” and “beta-conversion.” We will give a short overview to show the kinds of operations that can occur on lambda expressions.

The primary method for transforming lambda expressions is by substitution, or function application. We have seen a number of examples of this already: ((\lambda x. + x 1) 2) is equivalent to (+ 2 1), substituting 2 for x and eliminating the lambda. This is exactly like a call in a programming language to the function defined by the lambda abstraction, with 2 substituted for x as a value parameter. Historically, this process has been called beta-reduction in lambda calculus. One can also view this process in reverse, where (+ 2 1) becomes ((\lambda x. + x 1) 2), in which case it is called beta-abstraction. Beta-conversion refers to either beta-reduction or beta-abstraction and establishes the equivalence of the two expressions. Formally, beta-conversion says that ((\lambda x. E) F) is equivalent to E[F/x], where E[F/x] is E with all free occurrences of x in E replaced by F.

Care must be taken in beta-conversion when F contains variable names that occur in E. Consider the expression:

```
((\lambda x. (\lambda y. + x y)) y)
```

The first occurrence of y is bound, while the second is free. If we were to replace x by y blindly, we would get the incorrect reduction (\lambda y. + y y). This is called the name capture problem. What we have to do is change the name of y in the inner lambda abstraction so that the free occurrence will not conflict, as follows:

```
((\lambda x. (\lambda y. + x y)) y) => ((\lambda x. (\lambda z. + x z)) y) => (\lambda z. + y z)
```