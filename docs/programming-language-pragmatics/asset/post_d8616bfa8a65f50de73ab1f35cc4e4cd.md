
to the left of the dot, the right of the dot, or both, and the exponent itself is given in decimal, with an optional leading + or - sign. An integer may end with an optional U or u (indicating “unsigned”), and/or L or l (indicating “long”) or LL or ll (indicating “long long”). A floating point value may end with an optional F or f (indicating “float”—single precision) or L or l (indicating “long”—double precision).

- (d) Floating-point constants in Ada. These match the definition of real in Example 2.3, except that (1) a digit is required on both sides of the decimal point, (2) an underscore is permitted between digits, and (3) an alternative numeric base may be specified by surrounding the nonexponent part of the number with pound signs, preceded by a base in decimal (e.g., 16#6.a7#r2). In this latter case, the letters a ... f (both upper- and lowercase) are permitted as digits. Use of these letters in an inappropriate (e.g., decimal) number is an error, but need not be caught by the scanner.

- (e) Inexact constants in Scheme. Scheme allows real numbers to be explicitly inexact (imprecise). A programmer who wants to express all constants using the same number of characters can use sharp signs (#) in place of any lower-significance digits whose values are not known. A base-10 number without exponent consists of one or more digits followed by zero or more sharp signs. An optional decimal point can be placed at the beginning, the end, or anywhere in-between. (For the record, numbers in Scheme are actually a good bit more complicated than this. For the purposes of this exercise, please ignore anything you may know about sign, exponent, radix, exactness and length specifiers, and complex or rational values.)

- (f) Financial quantities in American notation. These have a leading dollar sign ($), an optional string of asterisks (**—used on checks to discourage fraud), a string of decimal digits, and an optional fractional part consisting of a decimal point (.) and two decimal digits. The string of digits to the left of the decimal point may consist of a single zero (0). Otherwise it must not start with a zero. If there are more than three digits to the left of the decimal point, groups of three (counting from the right) must be separated by commas (,). Example: $**2,345.67. (Feel free to use “productions” to define abbreviations, so long as the language remains regular.)

## 2.2 Show (as “circles-and-arrows” diagrams) the finite automata for Exercise 2.1.

## 2.3 Build a regular expression that captures all nonempty sequences of letters other than file, for, and from.

For notational convenience, you may assume the existence of a not operator that takes a set of letters as argument and matches any other letter. Comment on the practicality of constructing a regular expression for all sequences of letters other than the keywords of a large programming language.

## 2.4
- (a) Show the NFA that results from applying the construction of Figure 2.7 to the regular expression `letter ( letter | digit ) *`.
- (b) Apply the transformation illustrated by Example 2.14 to create an equivalent DFA.
- (c) Apply the transformation illustrated by Example 2.15 to minimize the DFA.

## 2.5 Starting with the regular expressions for `integer` and `decimal` in Example 2.3, construct an equivalent NFA, the set-of-subsets DFA, and the minimal equivalent DFA. Be sure to keep separate the final states for the two different kinds of token (see Sidebar 2.4). You may find the exercise easier if you undertake it by modifying the machines in Examples 2.13 through 2.15.

## 2.6 Build an ad hoc scanner for the calculator language. As output, have it print a list, in order, of the input tokens. For simplicity, feel free to simply halt in the event of a lexical error.

## 2.7 Write a program in your favorite scripting language to remove comments from programs in the calculator language (Example 2.9).

## 2.8 Build a nested-case-statements finite automaton that converts all letters in its input to lower case, except within Pascal-style comments and strings. A Pascal comment is delimited by { and }, or by (* and *). Comments do not nest. A Pascal string is delimited by single quotes ( ' ... ' ). A quote character can be placed in a string by doubling it ( "Madam, I 'm Adam." ). This upper-to-lower mapping can be useful if feeding a program written in standard Pascal (which ignores case) to a compiler that considers upper- and lowercase letters to be distinct.

## 2.9
- (a) Describe in English the language defined by the regular expression `a* ( b a* b a* )*`. Your description should be a high-level characterization—one that would still make sense if we were using a different regular expression for the same language.
- (b) Write an unambiguous context-free grammar that generates the same language.
- (c) Using your grammar from part (b), give a canonical (right-most) derivation of the string `b a a b a a a b b`.

## 2.10 Give an example of a grammar that captures right associativity for an exponentiation operator (e.g., `**` in Fortran).

## 2.11 Prove that the following grammar is LL(1):

```
decl -> ID decl_tail
      -> , decl
decl_tail -> : ID ;
```

(The final ID is meant to be a type name.)

## 2.12 Consider the following grammar:

```
G -> S $$
S -> A M
M -> S | ε
A -> a E | b A
E -> a B | b A | ε
B -> b E | a B B
```

- (a) Describe in English the language that the grammar generates.
- (b) Show a parse tree for the string a b a a.
- (c) Is the grammar LL(1)? If so, show the parse table; if not, identify a prediction conflict.

## 2.13 Consider the following grammar:

```
stmt -> assignment
    -> subr_call
assignment -> id := expr
subr_call -> id ( arg_list )
expr -> primary expr_tail
expr_tail -> op expr
    -> ε
primary -> id
    -> subr_call
    -> ( expr )
op -> + | - | * | /
arg_list -> expr args_tail
args_tail -> , arg_list
    -> ε
```

- (a) Construct a parse tree for the input string foo(a, b).
- (b) Give a canonical (right-most) derivation of this same string.
- (c) Prove that the grammar is not LL(1).
- (d) Modify the grammar so that it is LL(1).

## 2.14 Consider the language consisting of all strings of properly balanced parentheses and brackets.

- (a) Give LL(1) and SLR(1) grammars for this language.
- (b) Give the corresponding LL(1) and SLR(1) parsing tables.
- (c) For each grammar, show the parse tree for ( [ ] ( ) ) [ ( ) ].
- (d) Give a trace of the actions of the parsers in constructing these trees.

## 2.15 Consider the following context-free grammar.

```
G -> G B
   -> G N
   -> ε
B -> ( E )
E -> E ( E )
   -> ε
N -> ( L ]
L -> L E
   -> L (
   -> ε
```

- (a) Describe, in English, the language generated by this grammar. (Hint: B stands for “balanced”; N stands for “nonbalanced”. (Your description should be a high-level characterization of the language—one that is independent of the particular grammar chosen.)
- (b) Give a parse tree for the string (( )).
- (c) Give a canonical (right-most) derivation of this same string.
- (d) What is FIRST(E) in our grammar? What is FOLLOW(E)? (Recall that FIRST and FOLLOW sets are defined for symbols in an arbitrary CFG, regardless of parsing algorithm.)
- (e) Given its use of left recursion, our grammar is clearly not LL(1). Does this language have an LL(1) grammar? Explain.

## 2.16 Give a grammar that captures all levels of precedence for arithmetic expressions in C, as shown in Figure 6.1. (Hint: This exercise is somewhat tedious. You’ll probably want to attack it with a text editor rather than a pencil.)

## 2.17 Extend the grammar of Figure 2.25 to include if and while loops, along the lines suggested by the following examples:

```
abs := n
if n < 0 then abs := 0 - abs fi

sum := 0
read count
while count > 0 do
    read n
    sum := sum + n
    count := count - 1
od
write sum
```

Your grammar should support the six standard comparison operations in conditions, with arbitrary expressions as operands. It should also allow an arbitrary number of statements in the body of an if or while statement.
