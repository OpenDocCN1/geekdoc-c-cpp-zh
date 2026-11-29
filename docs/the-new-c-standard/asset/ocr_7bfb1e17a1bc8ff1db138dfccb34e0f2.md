![](bbox=[0.33, 0.05, 0.7, 0.24])

Figure 289.1: Number of function calls containing a given number of arguments. Based on the translated form of this book's benchmark programs.

# — 127 parameters in one macro definition

# Commentary

Function-like macro definitions are sometimes used to provide an alternative to an actual function call. These limits ensure that such definitions can handle at least as many parameters as function definitions.

# C90

```
31 parameters in one macro definition
```

# C++

The following is a non-normative specification.

```
Parameters in one macro definition [256]
```

# Common Implementations

A few implementations used fixed-size data structures for macro definitions. The extent to which these will be increased to support the new C99 limit is not known.

# Coding Guidelines

In the case where the macro body is not syntactically a function body, a large number of parameters may be the most reliable method of ensuring that the intended objects are accessed. Because macro bodies are expanded at the point of reference, the objects visible at that point (not the point of definition) are accessed.

# — 127 arguments in one macro invocation

# Commentary

It is now possible, in C99, to define macros taking a variable number of arguments, using a similar principle to that used in function definitions. Although the arguments corresponding to the ... notation are treated as a single parameter, inside the body of the macro definition, not individual ones.

# C90

```
31 arguments in one macro invocation
```