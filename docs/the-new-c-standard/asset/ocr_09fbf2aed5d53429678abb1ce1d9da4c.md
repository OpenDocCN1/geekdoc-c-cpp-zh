after the invocation of M2 is expanded, the resulting sequence is M1. The rest of the source code is (17); Rescanning including this sequence of preprocessing tokens, in the assignment to ei_1, results in an invocation of the macro M1.

The rescanning rules incorporate an ambiguity. Given the definitions

```
#define f(a) a*g
#define g   f
```

it is clear (or at least unambiguous) that the expansion of f(2)(9) is 2*f(9), the f in the result being introduced during the expansion of the original f, and so is not further expanded.

However, given the definitions

```
#define f(a) a*g
#define f(a) f(a)
```

the expansion will to be either 2*f(9) or 2*9*g: there are no clear grounds for making a decision whether the f(9) token string resulting from the initial expansion of f and the examination of the rest of the source file should be considered as nested within the expansion of f or not. The C89 Committee intentionally left this behavior ambiguous as it saw no useful purpose in specifying all the quirks of preprocessing for such questionably useful constructs.

# Coding Guidelines

There are situations where it is intended that a replacement list include preprocessing tokens from the rest of the source file. For instance, if the name of a function needs to be unconditionally mapped to another name an object-like macro needs to be used. However, after expansion the mapped name might invoke a function-like macro:

```
1 #define isprint __PRINT_PROPERTY
2 #define __PRINT_PROPERTY(x) (((x < 0) || (x > 127)) ? 0 : __IS_PRINT(x))
3 int (__PRINT_PROPERTY)(int);
4
5 void f(void)
6 {
7   _Bool a_printable = isprint('a');
8 }
```

If the name of the macro being replaced is found during this scan of the replacement list (not including the rest of the source file's preprocessing tokens), it is not replaced.

# Commentary

A problem faced by many pre-C89 preprocessors is how to use a macro name in its expansion without suffering "recursive death." The C89 Committee agreed simply to turn off the definition of a macro for the duration of the expansion of that macro.

# Coding Guidelines

Whether or not a macro expansion that depends on this recursion-breaking rule requires significantly greater effort to comprehend than other macro expansions, involving similar numbers of preprocessing tokens but