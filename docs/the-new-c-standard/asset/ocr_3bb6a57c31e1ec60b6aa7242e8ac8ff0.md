# 1627 EXAMPLE The constructions

```
```
(a)     int
(b)     int *
(c)     int (*)[3]
(d)     int (*)[3]
(e)     int (*[])()
(f)     int (*)
(g)     int (*)(void)
(h)     int (*const [])(unsigned int, ...)
```
```

name respectively the types (a) int, (b) pointer to int, (c) array of three pointers to int, (d) pointer to an array of three ints, (e) pointer to a variable length array of ints, (f) function with no parameter specification returning a pointer to int, (g) pointer to function with no parameters returning an int, and (h) array of an unspecified number of constant pointers to functions, each with one parameter that has type unsigned int and an unspecified number of other parameters, returning an int.

# Commentary

The following is one algorithm for locating where the omitted identifier occurs in an abstract declarator. Starting on the left and working right:

+   1. skip all keywords, identifiers, and any matched pairs of braces along with their contents (the latter are `struct/union/enum` declarations), then
+   2. skip all open parentheses, asterisks, and type qualifiers. The first unskipped token provides the context that enables the location of the omitted identifier to be deduced:
+      * A [ token is the start of an array specification that appears immediately after the omitted identifier.
+      * A `type-specifier` is the start of the `declaration-specifier` of the first parameter of a parameter list. The omitted identifier occurs immediately before the last skipped open parenthesis.
+      * A ) token immediately after a ( token is an empty parameter list. The omitted identifier occurs immediately before the last skipped open parenthesis.
+      * A ) token that is not immediately after a ( token is the end of a parenthesized abstract declarator with no array or function specification. The omitted identifier occurs immediately before this ) token.

# C90

Support for variably length arrays is new in C99.

# C++

Support for variably length arrays is new in C99 and is not specified in the C++ Standard.

1628 126) As indicated by the syntax, empty parentheses in a type name are interpreted as “function with no parameter specification”, rather than redundant parentheses around the omitted identifier.

# Commentary

That is in the following declaration of f:

```
```
typedef char x;
void f(int (x); /* Function returning int having a single char parameter. */
       int ();   /* Function returning int with no parameter information specified. */
void g(int (y) /* Parameter having type int and name y. */
       );
```
```

The behavior of parentheses around an identifier is also described elsewhere.