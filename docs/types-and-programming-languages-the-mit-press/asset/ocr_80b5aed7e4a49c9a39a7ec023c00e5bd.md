![](bbox=[0.285, 0.1, 0.85, 0.355])

# 29.1.1 EXERCISE [*]: What is the difference in meaning between the type-level expressions ∀X.X→X and ∀X.X→X?

# 29.1.2 EXERCISE [*]: Why doesn't an arrow type like Nat→Nat have an arrow kind like *⇒*?

A natural question at this point is “Why stop at three levels of expressions?” Couldn’t we go on to introduce functions from kinds to kinds, application at the level of kinds, etc., add a fourth level to classify kind expressions according to their functionality, and continue on in this way ad infinitum? Such systems have been investigated by the pure type systems community (Terlouw, 1989; Berardi, 1988; Barendregt, 1991, 1992; Jutting, McKinna, and Pollack, 1994; McKinna and Pollack, 1993; Pollack, 1994). For programming languages, however, three levels have proved sufficient.

Indeed, while type operators can be found, in some form, in essentially all statically typed programming languages, it is relatively rare for language designers to offer programmers even the full power of the present formulation. Some languages (e.g., Java) offer only a few built-in type operators like Array, with no facilities for defining new ones. Others bundle type operators together with other language features; in ML, for example, type operators are provided as part of the datatype mechanism; we can define parametric datatypes like^2

2. We’re ignoring ML’s conventions for capitalization of identifiers for the sake of the example. In OCaml, this definition would really be written

```
type 'a tyop = Typtag of ('a -> 'a);
```