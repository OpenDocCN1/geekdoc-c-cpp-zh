# C90

The response to DR #009 proposed adding the requirement: “If, in a parameter declaration, an identifier can be treated as a typedef name or as a parameter name, it shall be taken as a typedef name.”

# Other Languages

Most languages do not allow the identifier being declared to be surrounded by parentheses. Neither do they have the C style declarators.

# Coding Guidelines

Developers are unlikely to be familiar with this edge case of the language. However, the types involved (actual and incorrectly deduced) will be sufficiently different that a diagnostic is very likely to be produced for uses of an argument or parameter based on the incorrect type.

If the function declarator is not part of a definition of that function, parameters may have incomplete type and may use the [*] notation in their sequences of declarator specifiers to specify variable length array types.

# Commentary

Functions declared with a parameter having an incomplete structure or union type will only be callable after the type is completed. For instance:

```
1 void f1(struct T); /* No prior declaration of T visible here, a new type that can never be completed. */
2
3 struct T;
4 void f2(struct T); /* Prior declaration of T visible here, refers to existing type. */
5
6 /*
7  * Cannot define an argument to have type struct T at
8  * this point so the function is not yet callable.
9 */
10 struct T {
11   int mem;
12 };
13
14 /* Can now define an object to pass as an argument to f_2.
15 */
```

The following declarations of f are all compatible with each other (the operand of sizeof does not need to be evaluated in this context):

```
1 int f(int n, int a[]);
2 int f(int n, int a[*[n]]);
3 int f(int n, int a[sizeof(int [n][n])]);
```

footnote 109 Use of incomplete types where the size is not needed is discussed elsewhere.

# C90

Support for the [*] notation is new in C99.

# C++

The wording:

> If the type of a parameter includes a type of the form “pointer to array of unknown bound of T” or “reference to array of unknown bound of T”, the program is ill-formed.

does not contain an exception for the case of a function declaration.

Support for the [*] notation is new in C99 and is not specified in the C++ Standard.

# Other Languages

Most languages require that structure types appearing in function declarations be complete. A number of languages provide some form of [*] notation to indicate parameters having a variable length array type.