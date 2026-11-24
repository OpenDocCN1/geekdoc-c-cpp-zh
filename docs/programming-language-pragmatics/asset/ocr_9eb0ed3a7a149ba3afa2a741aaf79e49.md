```
stmt -> id := expr
-> id ( argument.list ) -- procedure call
```

With id at the beginning of both right-hand sides, we cannot choose between them on the basis of the upcoming token.

Both left recursion and common prefixes can be removed from a grammar mechanically. The general case is a little tricky (Exercise 2.25), because the prediction problem may be an indirect one (e.g., S --> alpha A and A --> S beta, or S --> alpha A, S --> beta B, A --> gamma, and B --> delta c). We can see the general idea in the examples above, however.

# EXAMPLE 2.27 Eliminating left recursion

Our left-recursive definition of id.list can be replaced by the right-recursive variant we saw in Example 2.20:

```
id.list -> id id.list.tail
id.list.tail -> , id id.list.tail
id.list.tail -> ;
```

# EXAMPLE 2.28 Left factoring

Our common-prefix definition of stmt can be made LL(1) by a technique called left factoring:

```
stmt -> id stmt.list.tail
stmt.list.tail -> := expr | ( argument.list )
```

Of course, simply eliminating left recursion and common prefixes is not guaranteed to make a grammar LL(1). There are infinitely many non-LL languages—languages for which no LL grammar exists—and the mechanical transformations to eliminate left recursion and common prefixes work on their grammars just fine. Fortunately, the few non-LL languages that arise in practice can generally be handled by augmenting the parsing algorithm with one or two simple heuristics.

# EXAMPLE 2.29 Parsing a "dangling else"

The best known example of a "not quite LL" construct arises in languages like Pascal, in which the else part of an if statement is optional. The natural grammar fragment

```
stmt -> if condition then.clause else.clause | other.stmt
then.clause -> then stmt
else.clause -> else stmt | ;
```

is ambiguous (and thus neither LL nor LR); it allows the else in if C1 then if C2 then S1 else S2 to be paired with either then. The less natural grammar fragment

```
stmt -> balanced_stmt | unbalanced_stmt
balanced_stmt -> if condition then balanced_stmt else balanced_stmt | other.stmt
unbalanced_stmt -> if condition then stmt
| if condition then balanced_stmt else unbalanced_stmt
```