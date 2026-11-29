# Recursive Values from Recursive Types

A more surprising use of recursive types—and one that clearly reveals their expressive power—is a well-typed implementation of the fixed-point combinator. For any type T, we can define a fixed-point constructor for functions on T as follows.

```
fix_T = \Lambda f:T→T. (\lambda x:(\mu A.A→T). f (x x)) (\lambda x:(\mu A.A→T). f (x x));
```

+   fix_T : (T → T) → T

Note that, if we erase types, this term is precisely the untyped fixed point combinator that we saw on page 65.

The key trick here is using a recursive type to type the two occurrences of the subexpression x x. As we observed in Exercise 9.3.2, typing this term requires that x have an arrow type whose domain is the type of x itself. Clearly, there is no finite type with this property, but the infinite type \mu A.A→T does the job perfectly.

A corollary of this example is that the presence of recursive types breaks the strong normalization property: we can use the fix_T combinator to write a well-typed term whose evaluation (when applied to unit) will diverge.

```
diverge_T = \Lambda_:unit. fix_T (\lambda x:T. x);
```

+   diverge_T : Unit → T

Moreover, since we can obtain such terms for every type, it follows that every type in this system is inhabited, unlike \lambda_..3

# Untyped Lambda-Calculus, Redux

Perhaps the best illustration of the power of recursive types is the fact that we can embed the whole untyped lambda-calculus—in a well-typed way—into a statically typed language with recursive types. Let D be the following type:4

```
D = \mu X.X→X;
```

Define an “injection function” Iam mapping functions from D to D into elements of D as follows:

3. This fact makes systems with recursive types useless as logics: if we interpret types as logical propositions following the Curry-Howard correspondence (see §9.4) and read “type T is inhabited” as “proposition T is provable,” then the fact that every type is inhabited means that every proposition in the logic is provable—that is, the logic is inconsistent.

4. Readers familiar with denotational semantics will observe that D’s definition is precisely the defining property of the universal domains used in semantic models of the pure lambda-calculus.