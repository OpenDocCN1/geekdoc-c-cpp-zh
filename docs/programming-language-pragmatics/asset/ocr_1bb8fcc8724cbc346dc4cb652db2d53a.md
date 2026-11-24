```
procedure factor(tail)
case input.token of
  *, / : mult.op(); factor(tail)
  +, -, ), id, read, write, $$ :
    skip        -- epsilon production
  otherwise parse.error
```

```
procedure factor()
case input.token of
  id : match(id)
  number : match(number)
  ( : match(; expr(); match())
  otherwise parse.error
```

```
procedure add.op()
case input.token of
  + : match(+)
  - : match(-)
  otherwise parse.error
```

```
procedure mult.op()
case input.token of
  * : match(*)
  / : match(/)
  otherwise parse.error
```

# Figure 2.17 (continued)

save the parse tree or some other representation of program fragments as an explicit data structure. To save the parse tree itself, we can allocate and link together records to represent the children of a node immediately before executing the recursive subroutines and match invocations that represent those children. We shall need to pass each recursive routine an argument that points to the record that is to be expanded (i.e., whose children are to be discovered). Procedure match will also need to save information about certain tokens (e.g., character-string representations of identifiers and literals) in the leaves of the tree.

As we saw in Chapter 1, the parse tree contains a great deal of irrelevant detail that need not be saved for the rest of the compiler. It is therefore rare for a parser to construct a full parse tree explicitly. More often it produces an abstract syntax tree or some other more terse representation. In a recursive descent compiler, a syntax tree can be created by allocating and linking together records in only a subset of the recursive calls.

The trickiest part of writing a recursive descent parser is figuring out which tokens should label the arms of the case statements. Each arm represents one production: one possible expansion of the symbol for which the subroutine was named. The tokens that label a given arm are those that predict the production. A token X may predict a production for either of two reasons: (1) the right-hand