```
multiplicative-expression:
cast-expression
multiplicative-expression * cast-expression
multiplicative-expression / cast-expression
multiplicative-expression % cast-expression
```

# Commentary

The use of the term multiplicative is based on the most commonly occurring of the three operators. Table 338.2 lists various results based on operating on infinities and NaNs; annex F (of the C Standard) discusses some of the expression optimizing transformations these results may prohibit.

When two values are multiplied or divided the result may have a probability distribution that differs from the one from which the values were drawn. For instance, multiplication of two independent values drawn from a uniform distribution, sharing the same range of possible values, has a logarithmic distribution (one of the reasons why some samples of numeric values follow Benford's law[569]) and division of two independent values drawn from a normal distribution has a Cauchy distribution.[1201] An algorithm for calculating the probability distributions of the products of two random variables is given by Glen, Leemis and Drew.[566]

# C++

In C++ there are two operators (pointer-to-member operators, .* and ->*) that form an additional precedence level between cast-expression and multiplicative-expression. The nonterminal name for such expressions is pm-expression, which appears in the syntax for multiplicative-expression.

# Other Languages

Many languages designed before C did not support a remainder operator. Pascal uses rem to denote this operator, while Ada uses both rem and mod (corresponding to the two interpretations of its behavior).

# Common Implementations

Multiplicative operators often occur in the bodies of loops with one of their operands being a loop counter. It is sometimes possible to transform the loop, by making use of a regular pattern of loop increments; multiplicative operations can be replaced by additive operations,[289] while replacing division, remainder, or modulo operations requires the introduction of a nested loop.[1240]

# Coding Guidelines

No deviation is listed in the parenthesizing guideline recommendation for the remainder operator because developers are very unlikely to have received any significant practice in its usage (compared to the other two operators, which will have been encountered frequently during their schooling).

Unlike multiplication, people do not usually learn division tables at school. The published studies of multiplicative operators have not been as broad and detailed as those for the additive operators. Many of those that have been performed investigated mental multiplication, with a few studies of mental division (those that have been performed involved operands that gave an exact integer result, unlike division operations in source code which may not be exact), and your author could find not investigating the remainder operation.

+   - A study by Parkman[1075] showed subjects a series of simple multiplication problems of the form p x q = n and asked them to respond as quickly as possible as to whether the value n was correct (both p and q were single-digit values). The time taken for subjects to respond was measured.

The results followed the pattern found in an earlier study involving addition; that is, it was possible to fit the results to a number of straight lines (i.e., RT = ax + b). In one case x was determined by the value min(p, q), in the other by p * q.

+   - A study by LeFevre, Bisanz, Daley, Buffone, Greenham, and Sadesky[838] gave subjects single-digit multiplication problems to solve and then asked them what procedure they had used to solve the