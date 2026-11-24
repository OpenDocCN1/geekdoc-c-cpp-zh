together to make a valid program. The structure relies on a set of potentially recursive rules known as a *context-free grammar*. Each rule has an arrow sign (→) with the construct name on the left and a possible expansion on the right.9 In C, for example, a while loop consists of the keyword `while` followed by a parenthesized Boolean expression and a statement:

```
iteration-statement → while ( expression ) statement
```

The statement, in turn, is often a list enclosed in braces:

```
statement → compound-statement
compound-statement → { block-item-list-opt }
```

where

```
block-item-list-opt → block-item-list
```

or

```
block-item-list-opt → ε
```

and

```
block-item-list → block-item
block-item-list → block-item-list block-item
block-item → declaration
block-item → statement
```

Here ε represents the empty string; it indicates that block-item-list-opt can simply be deleted. Many more grammar rules are needed, of course, to explain the full structure of a program.

A context-free grammar is said to define the *syntax* of the language; parsing is therefore known as *syntax analysis*. There are many possible grammars for C (an infinite number, in fact); the fragment shown above is taken from the sample grammar contained in the official language definition [Int99]. A full parse tree for our GCD program (based on a full grammar not shown here) appears in Figure 1.5. While the size of the tree may seem daunting, its details aren't particularly important at this point in the text. What is important is that (1) each individual branching point represents the application of a single grammar rule, and (2) the resulting complexity is more a reflection of the grammar than it is of the input program. Much of the bulk stems from (a) the use of such artificial “constructs” as block-item-list and block-item-list-opt to generate lists of arbitrary

EXAMPLE 1.23
GCD program parse tree

9 Theorists also study *context-sensitive* grammars, in which the allowable expansions of a construct (the applicable rules) depend on the context in which the construct appears (i.e., on constructs to the left and right). Context sensitivity is important for natural languages like English, but it is almost never used in programming language design.