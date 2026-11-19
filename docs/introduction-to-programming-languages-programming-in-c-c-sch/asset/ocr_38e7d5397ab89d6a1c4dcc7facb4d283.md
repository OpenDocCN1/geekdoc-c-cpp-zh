```
<expression> ::= <item> | <expression>
<expression><operator><expression>
<branch> ::= if <expr> then {<block>} |
if <expr> then {<block>} else {<block>}
<switch> ::= switch<expr> {<sbody>}
<sbody> ::= cases | <cases>; default :<block>
<cases> ::= case value :<block> | <cases> ; case<value> :<block>
<loop> ::= while <expr> do {<block>}
<assignment> ::= <identifier> := <expression>;
<statement> ::= <assignment> | <branch> | <loop>
<block> ::= <statement> | <block> ; <statement>
```

Now we use the definition to check which of the following statements are syntactically correct.

```
sum1 = 0; 1.
while sum1 <= 100 do { 2
sum1 = sum1 + (a1 + a2) * (3b & 4*b); } 3
if sum1 == 120 then 2sum - sum1 else sum2 + sum1; 4
p4#rd_2 = ((1a + a2) * (b3 & b4)) / (c7 - c8); 5
_foo.bar = (a1 + a2 - b3 - b4); 6
(a1 / a2) = (c3 - c4); 7
```

According to the BNF definition of the language, statements 1 and 2 are correct. Statements 3 and 4 are incorrect because 3b and 2sum are neither acceptable identifiers nor acceptable expressions. Statement 5 is incorrect. Statement 6 is incorrect because an identifier must start with a letter. Statement 7 is incorrect because the left-hand side of an assignment statement must be an identifier.

# 1.2.6 Syntax graph

BNF notation provides a concise way to define the lexical and syntactic structures of programming languages. However, BNF notations, especially the recursive definitions, are not always easy to understand. A graphic form, called a syntax graph, also known as railroad tracks, is often used to supplement the readability of BNF notation. For example, the identifier and the if-then-else statement corresponding to the BNF definitions can be defined using the syntax graphs in Figure 1.1. The syntax graph for the identifier requires that an identifier start with a letter, may exit with only one letter, or follow the loops to include any number of letters, digits, or symbols. In other words, to check the legitimacy of an identifier, we need to travel through the syntax graph following the arrows and see whether we can find a path that matches the given identifier. For instance, we can verify that len_23 is a legitimate identifier as follows. We travel through the first <letter> once, travel through the second <letter> on the back track twice, travel through the <symbol> once, and finally travel through the <digit> twice, and then we exit the definition. On the other hand, if you try to verify that 23_len is a legitimate identifier, you will not be able to find a path to travel through the syntax graph.

Using the if-then-else syntax graph in Figure 1.1, we can precisely verify whether a given statement is a legitimate if-then-else statement. The alternative route that bypasses the else branch signifies that the else branch is optional. Please note that the definition of the if-then-else statement here is not the same as the if-then-else statement in C language. The syntax graph definitions of various C statements can be found in Chapter 2.