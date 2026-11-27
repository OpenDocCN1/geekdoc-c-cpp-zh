```
extern "C" int f();        // A::f and B::f refer to the same function
extern "C" int g() { return 1; } // ill-formed, the function g with C language linkage has two definitions
}
int A::f() { return 98; }        // definition for the function f with C language linkage
extern "C" int h() { return 97; } // definition of the function h with C language linkage
// A::h and ::h refer to the same function
- end example]
```

7 A declaration directly contained in a linkage-specification is treated as if it contains the extern specifier (7.1.1) for the purpose of determining the linkage of the declared name and whether it is a definition. Such a declaration shall not specify a storage class. [ Example:

```
extern "C" double f();
static double f();        // error
extern "C" int i;         // declaration
extern "C" {
  int i;                  // definition
extern "C" static void g(); // error
- end example]
```

> [ Note: Because the language linkage is part of a function type, when indirecting through a pointer to C function, the function to which the resulting lvalue refers is considered a C function. — end note ]

9 Linkage from C++ to objects defined in other languages and to objects defined in C++ from other languages is implementation-defined and language-dependent. Only where the object layout strategies of two language implementations are similar enough can such linkage be achieved.

# 7.6 Attributes [dcl.attr]

# 7.6.1 Attribute syntax and semantics [dcl.attr.grammar]

1 Attributes specify additional information for various source constructs such as types, variables, names, blocks, or translation units.

```
attribute-specifier-seq:
  attribute-specifier-seq_opt attribute-specifier
attribute-specifier:
  [ [ attribute-using-prefix_opt attribute-list ] ]
  alignment-specifier
alignment-specifier:
  alignas ( type-id ... opt )
  alignas ( constant-expression ... opt )
attribute-using-prefix:
  using-attribute-namespace :
attribute-list:
  attribute_opt
  attribute-list , attribute_opt
  attribute-list ,
  attribute-list , attribute ...
attribute:
  attribute-token attribute-argument-clause_opt
```