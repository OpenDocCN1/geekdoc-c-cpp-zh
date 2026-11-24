```
expr -> id | number | - expr | ( expr )
      | expr op expr
op -> + | - | * | /
```

Here the ability to define a construct in terms of itself is crucial. Among other things, it allows us to ensure that left and right parentheses are matched, something that cannot be accomplished with regular expressions (see Section C-2.4.3 for more details). The arrow symbol (→) means “can have the form”; for brevity it is sometimes pronounced “goes to.”

Each of the rules in a context-free grammar is known as a production. The symbols on the left-hand sides of the productions are known as variables, or non-terminals. There may be any number of productions with the same left-hand side. Symbols that are to make up the strings derived from the grammar are known as terminals (shown here in typewriter font). They cannot appear on the left-hand side of any production. In a programming language, the terminals of the context-free grammar are the language’s tokens. One of the nonterminals, usually the one on the left-hand side of the first production, is called the start symbol. It names the construct defined by the overall grammar.

The notation for context-free grammars is sometimes called Backus-Naur Form (BNF), in honor of John Backus and Peter Naur, who devised it for the definition of the Algol-60 programming language [NBN’63]. Strictly speaking, the Kleene star and meta-level parentheses of regular expressions are not allowed in BNF, but they do not change the expressive power of the notation, and are commonly included for convenience. Sometimes one sees a “Kleene plus” (+) as well; it indicates one or more instances of the symbol or group of symbols in front of it. When augmented with these extra operators, the notation is often called extended BNF (EBNF). The construct

# EXAMPLE 2.5 Extended BNF (EBNF)

```
id.list -> id ( , id )*
is shorthand for
id.list -> id
id.list -> id.list , id
```

“Kleene plus” is analogous. Note that the parentheses here are metasymbols. In Example 2.4 they were part of the language being defined, and were written in fixed-width font.8