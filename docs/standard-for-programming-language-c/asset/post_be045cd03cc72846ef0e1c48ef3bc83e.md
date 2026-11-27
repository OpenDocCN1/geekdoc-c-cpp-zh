
members and the function type of class member functions. [ Example:

```cpp
extern "C" typedef void FUNC_C();
class C {
    void mf1(FUNC_C*); // the name of the function mf1 and the member function's type have
    // C++ language linkage; the parameter has type "pointer to C function"
    FUNC_C mf2; // the name of the function mf2 and the member function's type have
    // C++ language linkage
    static FUNC_C* q; // the name of the data member q has C++ language linkage and
    // the data member's type is "pointer to C function"
};
extern "C" {
class X {
    void mf(); // the name of the function mf and the member function's type have
    // C++ language linkage
    void mf2(void(*)()); // the name of the function mf2 has C++ language linkage;
    // the parameter has type "pointer to C function"
};
}
```
— end example]

5 If two declarations declare functions with the same name and parameter-type-list (8.3.5) to be members of the same namespace or declare objects with the same name to be members of the same namespace and the declarations give the names different language linkages, the program is ill-formed; no diagnostic is required if the declarations appear in different translation units. Except for functions with C++ linkage, a function declaration without a linkage specification shall not precede the first linkage specification for that function. A function can be declared without a linkage specification after an explicit linkage specification has been seen; the linkage explicitly specified in the earlier declaration is not affected by such a function declaration.

6 At most one function with a particular name can have C language linkage. Two declarations for a function with C language linkage with the same function name (ignoring the namespace names that qualify it) that appear in different namespace scopes refer to the same function. Two declarations for a variable with C language linkage with the same name (ignoring the namespace names that qualify it) that appear in different namespace scopes refer to the same variable. An entity with C language linkage shall not be declared with the same name as a variable in global scope, unless both declarations denote the same entity; no diagnostic is required if the declarations appear in different translation units. A variable with C language linkage shall not be declared with the same name as a function with C language linkage (ignoring the namespace names that qualify the respective names); no diagnostic is required if the declarations appear in different translation units. [Note: Only one definition for an entity with a given name with C language linkage may appear in the program (see 3.2); this implies that such an entity must not be defined in more than one namespace scope. — end note] [Example:

```cpp
int x;
namespace A {
extern "C" int f();
extern "C" int g() { return 1; }
extern "C" int h();
extern "C" int x(); // ill-formed: same name as global-space object x
}
namespace B {
extern "C" int f();        // A::f and B::f refer to the same function
extern "C" int g() { return 1; } // ill-formed, the function g with C language linkage has two definitions
}
int A::f() { return 98; }        // definition for the function f with C language linkage
extern "C" int h() { return 97; } // definition of the function h with C language linkage
// A::h and ::h refer to the same function
```
— end example]

7 A declaration directly contained in a linkage-specification is treated as if it contains the extern specifier (7.1.1) for the purpose of determining the linkage of the declared name and whether it is a definition. Such a declaration shall not specify a storage class. [ Example:

```cpp
extern "C" double f();
static double f();        // error
extern "C" int i;         // declaration
extern "C" {
  int i;                  // definition
extern "C" static void g(); // error
```
— end example]

> [ Note: Because the language linkage is part of a function type, when indirecting through a pointer to C function, the function to which the resulting lvalue refers is considered a C function. — end note ]

9 Linkage from C++ to objects defined in other languages and to objects defined in C++ from other languages is implementation-defined and language-dependent. Only where the object layout strategies of two language implementations are similar enough can such linkage be achieved.

## 7.6 Attributes [dcl.attr]

### 7.6.1 Attribute syntax and semantics [dcl.attr.grammar]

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
attribute-token:
    identifier
    attribute-scoped-token
attribute-scoped-token:
    attribute-namespace :: identifier
attribute-namespace:
    identifier
attribute-argument-clause:
    ( balanced-token-seq_opt )
balanced-token-seq:
    balanced-token
    balanced-token-seq balanced-token
balanced-token:
    ( balanced-token-seq_opt )
    { balanced-token-seq_opt }
    [ balanced-token-seq_opt ]
    any token other than a parenthesis, a bracket, or a brace
```

2 If an attribute-specifier contains an attribute-using-prefix, the attribute-list following that attribute-using-prefix shall not contain an attribute-scoped-token and every attribute-token in that attribute-list is treated as if its identifier were prefixed with N::, where N is the attribute-namespace specified in the attribute-using-prefix. [Note: This rule imposes no constraints on how an attribute-using-prefix affects the tokens in an attribute-argument-clause. — end note] // Example:

```cpp
[using CC::opt(1), debug] // same as [CC::opt(1), CC::debug]
void f() {}
[using CC::opt(1)] [CC::debug] // same as [CC::opt(1)] [CC::debug]
void g() {}
[using CC::CC::opt(1)] // error: cannot combine using and scoped attribute token
void h() {}
```

— end note]

3 [Note: For each individual attribute, the form of the balanced-token-seq will be specified. — end note]

4 In an attribute-list, an ellipsis may appear only if that attribute's specification permits it. An attribute followed by an ellipsis is a pack expansion (14.5.3). An attribute-specifier that contains no attributes has no effect. The order in which the attribute-tokens appear in an attribute-list is not significant. If a keyword (2.11) or an alternative token (2.5) that satisfies the syntactic requirements of an identifier (2.10) is contained in an attribute-token, it is considered an identifier. No name lookup (3.4) is performed on any of the identifiers contained in an attribute-token. The attribute-token determines additional requirements on the attribute-argument-clause (if any).

5 Each attribute-specifier-seq is said to appertain to some entity or statement, identified by the syntactic context where it appears (Clause 6, Clause 7, Clause 8). If an attribute-specifier-seq that appertains to some entity or statement contains an attribute that is not allowed to apply to that entity or statement, the program is ill-formed. If an attribute-specifier-seq appertains to a friend declaration (11.3), that declaration shall be a definition. No attribute-specifier-seq shall appertain to an explicit instantiation (14.7.2).

6 For an attribute-token (including an attribute-scoped-token) not specified in this International Standard, the behavior is implementation-defined. Any attribute-token that is not recognized by the implementation is ignored. [Note: Each implementation should choose a distinctive name for the attribute-namespace in an attribute-scoped-token. — end note]

7 Two consecutive left square bracket tokens shall appear only when introducing an attribute-specifier or within the balanced-token-seq of an attribute-argument-clause. [Note: If two consecutive left square brackets appear
