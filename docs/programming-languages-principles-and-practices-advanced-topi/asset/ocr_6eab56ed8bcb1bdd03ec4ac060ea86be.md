This causes a problem when computing the value of the fractional part of a decimal number (to the right of the decimal point), because of the left-recursive rule for a number.

+   (a) Describe the problem. Is this problem as significant when a scanner recognizes a decimal number as it is when a parser does the recognition?

+   (b) A solution to the problem of part (a) is to write the fractional number as a right-recursive rule, as in the previous exercise. Write out BNF rules expressing this solution, and explain why it is better.

+   (c) Implement your solution of part (b) in the code of Exercise 6.21 or Exercise 6.26.

# 6.42 Given the following BNF:

```
```
expr -> ( list ) | a
      list -> list , expr | expr
```
```

+   (a) Write EBNF rules and/or syntax diagrams for the language.

+   (b) Draw the parse tree for ((a, a), a, (a)).

+   (c) Write a recursive-descent recognizer for the language.

# 6.43 One way of defining the abstract syntax for the expressions of Figure 6.17 is as follows:

```
```
expr -> expr + expr | expr * expr | number
number -> digit { digit }
digit -> 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9
```
```

+   (a) Why are there no precedences or associativities expressed in this grammar?

+   (b) Why are there no parentheses in this grammar?

+   (c) The rule for number is written in EBNF in this grammar, yet we stated in the text that this obscures the structure of the parse tree. Why is the use of EBNF legitimate here? Why did we not use EBNF in the rule for expr?

# 6.44 Write data type definitions in C, C++, or Java for an expr abstract syntax tree, as given in the text and the previous exercise.

# 6.45 Some languages, like ML and Haskell, allow the abstract syntax tree to be defined in a way that is virtually identical to syntax rules. Write data type definitions in ML or Haskell that follow the abstract syntax for expr described in Exercise 6.43.

# 6.46 Compute First and Follow sets for the nonterminals of the grammar of Exercise 6.42.

# 6.47 Show that any left-recursive grammar does not satisfy the first condition for predictive parsing.

# 6.48 Show that the following grammar does not satisfy the second rule of predictive parsing:

```
```
stmt -> if-stmt | other
      if-stmt -> if stmt [else stmt ]
```
```

# 6.49 Given the following grammar in EBNF:

```
```
expr -> ( list ) | a
      list -> expr [ , list ]
```
```

+   (a) Show that the two conditions for predictive parsing are satisfied.

+   (b) Write a recursive-descent recognizer for the language.