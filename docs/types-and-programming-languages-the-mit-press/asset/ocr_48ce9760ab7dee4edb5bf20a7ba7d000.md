the ordinary coinductive definition of subtyping between infinite types. §21.9 proves termination of the subtyping algorithm for \(\mu\)-types. §21.10 compares this algorithm with another algorithm due to Amadio and Cardelli. §21.11 briefly discusses iso-recursive types.

# ## 21.1 Induction and Coinduction

Assume we have fixed some universal set \(\mathcal{U}\) as the domain of discourse for our inductive and coinductive definitions. \(\mathcal{U}\) represents the set of “everything in the world,” and the role of an inductive or coinductive definition will be to pick out some subset of \(\mathcal{U}\). (Later on, we are going to choose \(\mathcal{U}\) to be the set of all pairs of types, so that subsets of \(\mathcal{U}\) are relations on types. For the present discussion, an arbitrary set \(\mathcal{U}\) will do.)

**21.1.1 DEFINITION:** A function \(F \in \mathcal{P}(\mathcal{U}) \to \mathcal{P}(\mathcal{U})\) is *monotone* if \(X \subseteq Y\) implies \(F(X) \subseteq F(Y)\). (Recall that \(\mathcal{P}(\mathcal{U})\) is the set of all subsets of \(\mathcal{U}\).) \(\square\)

In the following, we assume that \(F\) is some monotone function on \(\mathcal{P}(\mathcal{U})\). We often refer to \(F\) as a *generating function*.

**21.1.2 DEFINITION:** Let \(X\) be a subset of \(\mathcal{U}\).

+   1. \(X\) is \(F\)-*closed* if \(F(X) \subseteq X\).
+   2. \(X\) is \(F\)-*consistent* if \(X \subseteq F(X)\).
+   3. \(X\) is a *fixed point* of \(F\) if \(F(X) = X\).

A useful intuition for these definitions is to think of the elements of \(\mathcal{U}\) as some sort of statements or assertions, and of \(F\) as representing a “justification” relation that, given some set of statements (premises), tells us what new statements (conclusions) follow from them. An \(F\)-closed set, then, is one that cannot be made any bigger by adding elements justified by \(F\)—it already contains all the conclusions that are justified by its members. An \(F\)-consistent set, on the other hand, is one that is “self-justifying:” every assertion in it is justified by other assertions that are also in it. A fixed point of \(F\) is a set that is both closed and consistent: it includes all the justifications required by its members, all the conclusions that follow from its members, and nothing else.

**21.1.3 EXAMPLE:** Consider the following generating function on the three-element universe \(\mathcal{U} = \{a, b, c\}\):

| \(E_1(\emptyset) = \{c\}\) | \(E_1(\{a, b\}) = \{c\}\) |
|---|---|
| \(E_1(\{a\}) = \{c\}\) | \(E_1(\{a, c\}) = \{b, c\}\) |
| \(E_1(\{b\}) = \{c\}\) | \(E_1(\{b, c\}) = \{a, b, c\}\) |
| \(E_1(\{c\}) = \{b, c\}\) | \(E_1(\{a, b, c\}) = \{a, b, c\}\) |