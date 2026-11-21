because < is non-associative. Explicit parentheses are required, as in the expression 1 < ( 2 < 3 ). (Even with parentheses, the expression is nonsense and cannot be evaluated, but without parentheses it cannot even be parsed.)

# 3.5 Other Ambiguities

The grammars G4 and G5 generated two different parse trees for the same string. Grammars like that are called ambiguous grammars.

A grammar is ambiguous if it allows the construction of two different parse trees for the same string.

The structure of a parse tree should reflect the meaning of the program, so grammars certainly should be unambiguous. The last two sections showed how to eliminate ambiguities related to precedence and associativity. The resulting grammar G6 was unambiguous. So far so good. But although precedence and associativity are important concerns for expressions, other programming-language constructs can have ambiguous grammars as well.

Consider, for example, the case of the dangling else—a classic problem that shows up in many different languages, including Pascal, PL/I, and the C-family languages. Here is a grammar for a simple language with an if-then-else statement that has an optional else part:

```
<stmt> ::= <if-stmt> | e1 | s2
<if-stmt> ::= if <expr> then <stmt>
           | if <expr> then <stmt> else <stmt>
<expr> ::= e1 | e2
```

(For the sake of the example, this grammar treats s1 and s2 as statements, and it treats e1 and e2 as expressions.) This grammar is ambiguous, since it generates both of these parse trees for the statement if e1 then if e2 then s1 else s2: