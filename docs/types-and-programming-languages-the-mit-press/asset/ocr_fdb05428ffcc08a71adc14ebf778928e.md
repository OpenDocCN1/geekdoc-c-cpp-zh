without subscripts) to stand for an arbitrary term.3 Similarly, x (as well as y and z) stands for an arbitrary variable. Note, here, that x is a metavariable ranging over variables! To make matters worse, the set of short names is limited, and we will also want to use x, y, etc. as object-language variables. In such cases, however, the context will always make it clear which is which. For example, in a sentence like “The term \(\lambda x. \lambda y. x y\) has the form \(\lambda z. s\), where z = x and s = \(\lambda y. x y\),” the names z and s are metavariables, whereas x and y are object-language variables.

# Scope

A final point we must address about the syntax of the lambda-calculus is the scopes of variables.

An occurrence of the variable x is said to be bound when it occurs in the body of t of an abstraction \(\lambda x. t\). (More precisely, it is bound by this abstraction. Equivalently, we can say that \(\lambda x\) is a binder whose scope is t.) An occurrence of x is free if it appears in a position where it is not bound by an enclosing abstraction on x. For example, the occurrences of x in x y and \(\lambda y. x y\) are free, while the ones in \(\lambda x. x\) and \(\lambda z. \lambda x. x\) (y z) are bound. In (\(\lambda x. x\)) x, the first occurrence of x is bound and the second is free.

A term with no free variables is said to be closed; closed terms are also called combinators. The simplest combinator, called the identity function,

```
id = \lambda x.x;
```

does nothing but return its argument.

# Operational Semantics

In its pure form, the lambda-calculus has no built-in constants or primitive operators—no numbers, arithmetic operations, conditionals, records, loops, sequencing, I/O, etc. The sole means by which terms “compute” is the application of functions to arguments (which themselves are functions). Each step in the computation consists of rewriting an application whose left-hand component is an abstraction, by substituting the right-hand component for the bound variable in the abstraction’s body. Graphically, we write

```
(\lambda x. t12) t2 -> [x -> t2]t12,
```

where [x -> t2]t12 means “the term obtained by replacing all free occurrences of x in t12 by t2.” For example, the term (\lambda x. x) y evaluates to y and