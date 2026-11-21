![](bbox=[0.395, 0.155, 0.575, 0.235])

How can the AST be represented? In ML, a datatype might be used to define this language of parse trees:

```
datatype AST =
  Const of int |
  Plus of AST * AST |
  Times of AST * AST;
```

In Java, classes for Const, Plus, and Times might be defined that all extend a common AST base class (or implement a common AST interface). In Prolog, compound terms for plus, const, and times could be used. For example, the AST illustrated above could be represented by this Prolog term:

```
plus(const(1),times(const(2),const(3)))
```

This chapter will implement interpreters using Prolog, so the Prolog representation for an AST will be used.

The language of legal ASTs is sometimes called the *abstract syntax* of the language, and it can be defined by a grammar. Here is a grammar for the abstract syntax of Language One, given as Prolog terms:

```
<exp> ::= plus(<exp>,<exp>)
| times(<exp>,<exp>)
| const(<constant>)
```

At any rate, construction of an AST is where syntax ends—where syntax meets semantics. Now you are ready to think about how to continue the story. How can a definition be given of what such tree structure means—what happens when an AST from Language One is evaluated?

# An Interpreter

One way to define it is to give an interpreter for the ASTs of the language. Then the interpreter can be treated as definitive. It can say to the world, “Language One programs behave the way *this interpreter* says they behave.” This purpose requires a simple interpreter. It should not do anything tricky for the sake of efficiency, for example. The simpler it is, the more likely it is to be correct, and the more understandable it will be.