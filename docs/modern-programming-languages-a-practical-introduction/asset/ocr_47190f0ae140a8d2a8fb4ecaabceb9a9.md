When you are reading EBNF language definitions, it is important to figure out what method is used by the authors to define the associativity of operators.

Here is a more complete example: our grammar G6 modified to use the EBNF extensions.

```
G7: <exp> ::= <mulexp> { '+' <mulexp> }
    <mulexp> ::= <rootexp> { '*' <rootexp> }
    <rootexp> ::= '(' <exp> ')' '^'
    | a | b | c
```

Notice how, by using the EBNF extensions, we have eliminated all the explicit recursion from the grammar. There is no longer any production in which the same non-terminal symbol occurs on both the left- and right-hand sides. Also, notice how the tokens '(' and ')' are now quoted. You have to do the same thing with '|', '[', ']', '{' and '}' if they occur as tokens in the language being defined, because (as we saw in the previous chapter) these are all metasymbols of the EBNF.

Most importantly, however, notice that this grammar is incomplete without some explanation of the intended associativity of the two binary operators. To tighten the definition, we could add note explaining that all operators in the language are left associative. Or, we could add a note explaining that in all right-hand sides of the form <b> <op> <b>, the operator op should be taken as left associative.

# ## 3.8 Abstract Syntax Trees

A grammar for any realistically large language usually has many non-terminal symbols. This is especially true of grammars that are in the cluttered but unambiguous form needed by parsing tools. As we have seen, these non-terminal symbols guide the construction of a unique parse tree corresponding to a particular computation. Once this computation is determined, however, the non-terminal symbols themselves are no longer of interest.

Language systems usually store an abbreviated version of a parse tree called the *abstract syntax tree* or AST. There is no universal definition for an AST—the details differ for every language system—but usually there is a node for every operation, with a subtree for every operand. For example, this is the parse tree for the expression a+b+c from our unambiguous grammar G6: