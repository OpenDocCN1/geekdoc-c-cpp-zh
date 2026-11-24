the whole expression. Thus, the second requirement for predictive parsing is that, for any optional part, no token beginning the optional part can also come after the optional part.

We can formalize this condition in the following way. For any string A of tokens and nonterminals that appears on the right-hand side of a grammar rule, define Follow(A) to be the set of tokens that can follow a. The second condition for predictive parsing can now be stated in terms of Follow sets. Given a grammar rule in EBNF with an optional a,

```
A → β [α] σ
```

we must have:

```
First(α) ∩ Follow(α) = ∅
```

As an example of the computation of Follow sets, consider the grammar of Figure 6.18. Follow sets for the nonterminals can be computed as follows. From the rule:

```
factor -> ( expr )
```

we get that the token ")" is in Follow(expr). Since expr can also comprise a whole expression, expr may be followed by the end of the input, which we indicate by the special symbol $. Thus, Follow(expr) S { ), $ }.

From the rule:

```
expr -> term { + term }
```

we obtain that "+" is in Follow(term). Since a term also appears as the last thing in an expr, anything that follows an expr can also follow a term. Thus,

```
Follow(term) = { ), $, + }
```

Finally, Follow(factor) = { ), $, +, * } by a similar computation.

Note that the grammar of Figure 6.18 automatically satisfies the second condition for predictive parsing, since there are no optional structures inside square brackets. A more instructive example comes from Figure 6.6 (a small part of a BNF grammar for C), where the grammar rule for a declaration in EBNF is written as:

```
declaration -> declaration-specifiers [ init-declarator-list ] ';'
```

By tracing through the rules for init-declarator-list in Figure 6.6, we can determine that First(init-declarator-list) = { ID, *, ( } and Follow(init-declarator-list) S { ';', ',', '}' }, so that:

```
First(init-declarator-list) ∩ Follow(init-declarator-list) = ∅
```

thus satisfying the second condition for predictive parsing in this case also.

The computation of First and Follow sets can also be useful in recursive-descent parsing to obtain appropriate tests; see Exercise 6.49.

We mentioned at the beginning of this section that the process of converting grammar rules into a parser can be performed by a program known as a parser generator, or compiler-compiler. A parser generator takes a version of BNF or EBNF rules as its input and then generates an output that is a parser program in some language. This program can then be compiled to provide an executable parser. Of course, providing only a grammar to the parser generator will result in a recognizer.