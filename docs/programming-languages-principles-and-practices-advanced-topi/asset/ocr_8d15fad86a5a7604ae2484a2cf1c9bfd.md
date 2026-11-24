language mechanisms in which all of the foregoing properties become questionable without further conditions. (Fortunately, such situations are rare.)

# 12.4.2 Axiomatic Semantics of the Sample Language

We are now ready to give an axiomatic specification for our sample language. We note first that the specification of the semantics of expressions alone is not something that is commonly included in an axiomatic specification. In fact, the assertions involved in an axiomatic specifier are primarily statements about the side effects of language constructs; that is, they are statements involving identifiers and environments. For example, the assertion Q = {x > 0} is an assertion about the value of x in an environment. Logically, we could think of Q as being represented by the set of all environments for which Q is true. Then logical operations can be represented by set theoretic operations. For example, P → Q is the same as saying that every environment for which P is true is in the set of environments for which Q is true—in other words, that P is contained in Q as sets.

We will not pursue this translation of logic into set theory. We will also skip over the specification of expression evaluation in terms of weakest preconditions and proceed directly to statements, environments, and control.

The abstract syntax for which we will define the wp operator is the following:

```
P -> L
L -> L1 ';' L2 | S
S -> I := '=' E
   | 'if' E 'then' L1 'else' L2 'fi'
   | 'while' E 'do' L 'od'
```

Syntax rules such as P -> L and L -> S do not need separate specifications,1 since these grammar rules simply state that the wp operator for a program P is the same as for its associated statement-list L, and similarly, if a statement-list L is a single statement S, then L has the same axiomatic semantics as S. The remaining four cases are treated in order. To simplify the description we will suppress the use of quotes; code will be distinguished from assertions by the use of a different typeface.

# Statement-lists.

For lists of statements separated by a semicolon, we have

wp(L1 ; L2, Q) = wp(L1, wp(L2, Q))

This states that the weakest precondition of a series of statements is essentially the composition of the weakest preconditions of its parts. Note that since wp works “backward” the positions of L1 and L2 are not interchanged, as they are in denotational semantics.

**Assignment Statements.** The definition of wp for the assignment statement is as follows:

wp(I := E, Q) = Q[E/I]

This rule involves a new notation: Q[E/I], Q[E/I] is defined to be the assertion Q, with E replacing all free occurrences of the identifier I in Q. The notion of “free occurrences” was discussed in Chapter 4; it also

If we did have to write semantics for a program, we would have to change its designation from P to Prog, say, since we have been using P to refer to a precondition.