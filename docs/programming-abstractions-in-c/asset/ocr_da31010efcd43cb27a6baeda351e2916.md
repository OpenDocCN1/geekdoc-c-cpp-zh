An expression is then either of the following:

+   - A term
+   - Two expressions separated by an operator

This informal definition can be translated directly into the following grammar, presented in what programmers call BNF, which stands for Backus-Naur Form after its inventors John Backus and Peter Naur:

```
E → T
E → E op E

T → integer
T → identifier
T → ( E )
```

In the grammar, uppercase letters like E and T are called nonterminal symbols and stand for an abstract linguistic class, such as an expression or a term. The specific punctuation marks and the italicized words represent the terminal symbols, which are those that appear in the token stream. Explicit terminal symbols, such as the parentheses in the last rule, must appear in the input exactly as written. The italicized words represent placeholders for tokens that fit their general description. Thus, the notation integer stands for any string of digits returned by the scanner as a token. Each terminal corresponds to exactly one token in the scanner stream. Nonterminals typically correspond to an entire sequence of tokens.

Like the informal rules for defining expressions presented in the section on “A recursive definition of expressions” earlier in the chapter, grammars can be used to generate parse trees. Just like those rules, this grammar is ambiguous as written and can generate several different parse trees for the same sequence of tokens. Once again, the problem is that the grammar does not take into account the precedence of the operators and is therefore not immediately useful in constructing a parser.

# Parsing without precedence

Before considering how it might be possible to add precedence to the grammar, it helps to think about circumventing this problem in a simpler way. What if there were no precedence in the language? Would that make parsing easier? Throwing away precedence is not as crazy an idea as it might seem. In the 1960s, Ken Iverson designed a language called APL (an abbreviation for A Programming Language). Instead of using standard rules of precedence, APL operators all have equal precedence and are executed in strictly right-to-left order. Thus, the expression

```
2 * x + y
```

is interpreted in APL as if it had been written

```
2 * (x + y)
```