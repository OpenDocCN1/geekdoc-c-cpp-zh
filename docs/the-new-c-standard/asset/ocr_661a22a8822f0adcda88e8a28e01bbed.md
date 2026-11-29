```
#define EXPR(x, y) x * y

int glob = EXPR( a - b, c == d );
```

The ) preprocessing token is searched for in the source file without performing macro expansion (DR #017621):

```
#define i(x) 3
#define a i(yz
#define b )

a b ) ;
/*
 * Expands via the following stages:
 i(yz b )   delimits the argument list before b is expanded
 i(yz )     the argument to i is the two preprocessing tokens yz )
 3
 */
```

Within the sequence of preprocessing tokens making up an invocation of a function-like macro, new-line is considered a normal white-space character.

# Commentary

This specification only applies outside of preprocessing directives. The intent is for function-like macro invocations to have the same flexibility in their visual layout as function calls.

# Coding Guidelines

The issues associated with laying out source code are driven by its visible form, not its expanded form.

The sequence of preprocessing tokens bounded by the outside-most matching parentheses forms the list of arguments for the function-like macro.

# Commentary

This introduces the common usage term arguments to refer to these preprocessing token sequences. Limits on the number of arguments that may appear in an invocation of function-like macro are discussed elsewhere.

The individual arguments within the list are separated by comma preprocessing tokens, but comma preprocessing tokens between matching inner parentheses do not separate arguments.

# Commentary

The syntax of function-like macros does not specify which commas delimit the arguments. Hence the need for this wording. Skipping macros occurring between matched parentheses preprocessing tokens allows function call, which may themselves contain arguments, to be passed as arguments.

# Coding Guidelines

An argument whose evaluation causes a side effect can sometimes result in program behavior that is surprising to developers (because they failed to take account of the argument being evaluated more than once). For instance, in the following fragment:

```
#define M(a, b) ((a)>(b) + (a))

int glob = M(i++, j);
```

the object i is incremented twice. There are a number of possible guideline recommendations that prevent these surprises occurring, these include recommending that: