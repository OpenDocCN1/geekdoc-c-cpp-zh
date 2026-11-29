A declaration shall declare at least a declarator (other than the parameters of a function or the members of a structure or union), a tag, or the members of an enumeration.

# Commentary

It is C's unusual declaration syntax that makes it possible to write a declaration that declares no identifier in the scope of the declaration. A declaration that did not declare a declarator might be regarded as simply redundant. However, such usage is suspicious; it is likely that the developer has made a mistake. This wording requires that a declaration declares an identifier that is visible in the scope of the declaration.

# C90

# 6.5 A declaration shall declare at least a declarator, a tag, or the members of an enumeration.

The response to DR #155 pointed out that the behavior was undefined and that a diagnostic need not be issued for the examples below (which will cause a C99 implementation to issue a diagnostic).

```
1 struct { int mbr; }; /* Diagnostic might not appear in C90. */
2 union { int mbr; }; /* Diagnostic might not appear in C90. */
```

Such a usage is harmless in that it will not have affected the output of a program and can be removed by simple editing.

# Other Languages

The declaration syntax of most languages does not support a declaration that does not declare an identifier.

# Example

```
1 struct {
2 int ml; /* Constraint violation. */
3 };
4 struct {
5 struct T (int ml); ml; /* Declares a tag. */
6 };
7
8 typedef enum E { E1 }; /* Pointless use of a typedef. */
9
10 long int; /* No declarator. */
11
12 ; /* Syntactically a statement. */
```

If an identifier has no linkage, there shall be no more than one declaration of the identifier (in a declarator or type specifier) with the same scope and in the same name space, except for tags as specified in 6.7.2.3.

# Commentary

Identifiers with no linkage include those having block and function prototype scope, those in the label name space, and typedef names. The special case for tags is needed to handle recursive declarations, which are discussed elsewhere.

# C++

This requirement is called the one definition rule (3.2) in C++. There is no C++ requirement that a typedef name be unique within a given scope. Indeed 7.1.3p2 gives an explicit example where this is not the case (provided the redefinition refers to the type which it already refers).

A program, written using only C constructs, could be acceptable to a conforming C++ implementation, but not be acceptable to a C implementation.