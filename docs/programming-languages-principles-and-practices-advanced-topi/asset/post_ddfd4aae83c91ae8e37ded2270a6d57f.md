
### 6.22
To eliminate the left recursion in the simple integer arithmetic grammar, one might be tempted to write:
expr → term + term

### 6.23
Why is this wrong? Modify the YACC/Bison program of Figure 6.25 to use the grammar of Figure 6.26 and the scanner of Figure 6.1 (so that the calculator also skips blanks appropriately). This will require some additions to the YACC definition and changes to the scanner, as follows. First, YACC already has a global variable similar to the numval variable of Figure 6.1, with the name yyval, so numval must be replaced by this variable. Second, YACC must define the tokens itself, rather than use an enum such as in Figure 6.1; this is done by placing a definition as follows in the YACC definition:

```
%{ /* code to insert at the beginning of the parser */
%}
#token NUMBER PLUS TIMES ...
%%
etc...
```

### 6.24
Add subtraction and division to either (a) the YACC/Bison program of Figure 6.25, or (b) your answer to the previous exercise.

### 6.25
Add the remainder and power operations as described in Exercise 6.12 to (a) the YACC/Bison program of Figure 6.25, (b) your answer to Exercise 6.23, or (c) your answer to Exercise 6.24.

### 6.26
Repeat Exercise 6.21 for the YACC/Bison program of Figure 6.25. This will require that the type of the parsing result be redefined to double, and this requires the insertion of a new definition into the YACC definition as follows:

```
%{
#define YYSTYPE double
...
%}
...
%%
etc...
```

### 6.27
(a) Explain why the code for a command in Figure 6.24 (lines 23–29) does not call match('\n').
(b) Explain what the behavior of the code of Figure 6.24 would be if command did call match('\n').

### 6.28
The YACC/Bison code of Figure 6.25 could be simplified by using a newline to end the parse, as in the code of Figure 6.24. We would simply change the grammar rule for command (Figure 6.25, line 5) to remove the newline:
command : expr { printf("The result is: %d\n",$1); }

and change the yylex procedure (Figure 6.25, lines 35–42) to:

```
int yylex(void){
    int c;
    c = getchar();
    if (c == '\n') return 0; /* newline will end parse */
    return c;
}
```

Unfortunately, this changes the behavior of the YACC/Bison parser so that it is no longer the same as that of the recursive-descent version.

- (a) Describe the different behavior. (Hint: Consider a missing operator, as in "3 4.")
- (b) Explain why you think this different behavior occurs.

### 6.29
Capitalization of articles at the beginning of a sentence was viewed as a context sensitivity in the text. However, in the simple English grammar of Figure 6.2, capitalization can be achieved by adding only context-free rules. How would you do this?

### 6.30
It was stated in this chapter that it is not possible to include in the BNF description the rule that there should be no redeclaration of variables. Strictly speaking, this is not true if only finitely many variable names are allowed. Describe how one could include the requirement that there be no redeclaration of variables in the grammar for a language, if only finitely many identifiers are allowed. Why isn't it a good idea?

### 6.31
The text notes that it is more efficient to let a scanner recognize a structure such as an unsigned integer constant, which is just a repetition of digits. However, an expression is also just a repetition of terms and pluses:

expr -> term { + term }

Why can't a scanner recognize all expressions?

### 6.32
Write a BNF description for a statement-sequence as a sequence of statements separated by semicolons. (Assume that statements are defined elsewhere.) Then, translate your BNF into EBNF and/or syntax diagrams.

### 6.33
Write a BNF description for a statement-sequence as a sequence of statements in which each statement is terminated by a semicolon. (Assume that statements are defined elsewhere.) Then, translate your BNF into EBNF and/or syntax diagrams.

### 6.34
C uses the semicolon as a statement terminator (as in the previous exercise) but also allows a statement to be empty (that is, consisting of only a semicolon), so that the following is a legal C program:

```
main(){
    .........
    .........
    return 0;
}
```

Discuss the advantages and disadvantages of this.

### 6.35
- (a) List the predefined identifiers in Python and describe their meanings.
- (b) Does C have predefined identifiers? Explain.
- (c) Does Ada have predefined identifiers? Explain.

### 6.36
- (a) One measure of the complexity of a language is the number of reserved words in its syntax. Compare the number of reserved words in C, C++, Ada, and Java.
- (b) One could argue that the preceding comparison is misleading because of the use of predefined identifiers in Pascal and standard (predefined) libraries in C++, Java, and Ada. Discuss the pros and cons of adding the number of predefined identifiers or the number of library identifiers into the comparison.

### 6.37
Here is a legal Pascal program:

```
program yech;
var true, false: boolean;
begin
  true := 1 = 0;
  false := true;
  ...
  ...
end.
```

What values do true and false have in this program? What design principle does this violate? Is this program possible in Ada? In C? In C++? In Java?

### 6.38
Is it possible to have a language without any reserved words? Discuss.

### 6.39
Some languages use format to distinguish the beginning and ending of structures, as follows:

```
if (x == 0)
  (* all indented statements here are part of the if *)
else
  (* all indented statements here are part of the else *)
  (* statements that are not indented are outside the else *)
```

Discuss the advantages and disadvantages of this for (a) writing programs in the language, and (b) writing a translator. (This rule, sometimes called the Offside rule, is used in Haskell; see Landin [1966].)

### 6.40
A number is defined in the grammar of Figure 6.17 using a left-recursive rule. However, it could also be defined using a right-recursive rule:
number → digit number | digit
Which is better, or does it matter? Why?

### 6.41
In Exercise 6.21, a decimal constant was defined using the rule:
decimal-number → number [ . number ]

This causes a problem when computing the value of the fractional part of a decimal number (to the right of the decimal point), because of the left-recursive rule for a number.

- (a) Describe the problem. Is this problem as significant when a scanner recognizes a decimal number as it is when a parser does the recognition?
- (b) A solution to the problem of part (a) is to write the fractional number as a right-recursive rule, as in the previous exercise. Write out BNF rules expressing this solution, and explain why it is better.
- (c) Implement your solution of part (b) in the code of Exercise 6.21 or Exercise 6.26.

### 6.42
Given the following BNF:

```
expr -> ( list ) | a
      list -> list , expr | expr
```

- (a) Write EBNF rules and/or syntax diagrams for the language.
- (b) Draw the parse tree for ((a, a), a, (a)).
- (c) Write a recursive-descent recognizer for the language.

### 6.43
One way of defining the abstract syntax for the expressions of Figure 6.17 is as follows:

```
expr -> expr + expr | expr * expr | number
number -> digit { digit }
digit -> 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9
```

- (a) Why are there no precedences or associativities expressed in this grammar?
- (b) Why are there no parentheses in this grammar?
- (c) The rule for number is written in EBNF in this grammar, yet we stated in the text that this obscures the structure of the parse tree. Why is the use of EBNF legitimate here? Why did we not use EBNF in the rule for expr?

### 6.44
Write data type definitions in C, C++, or Java for an expr abstract syntax tree, as given in the text and the previous exercise.

### 6.45
Some languages, like ML and Haskell, allow the abstract syntax tree to be defined in a way that is virtually identical to syntax rules. Write data type definitions in ML or Haskell that follow the abstract syntax for expr described in Exercise 6.43.

### 6.46
Compute First and Follow sets for the nonterminals of the grammar of Exercise 6.42.

### 6.47
Show that any left-recursive grammar does not satisfy the first condition for predictive parsing.

### 6.48
Show that the following grammar does not satisfy the second rule of predictive parsing:

```
stmt -> if-stmt | other
      if-stmt -> if stmt [else stmt ]
```

### 6.49
Given the following grammar in EBNF:

```
expr -> ( list ) | a
      list -> expr [ , list ]
```

- (a) Show that the two conditions for predictive parsing are satisfied.
- (b) Write a recursive-descent recognizer for the language.
