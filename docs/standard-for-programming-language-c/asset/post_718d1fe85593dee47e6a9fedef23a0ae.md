
5 The point of declaration for an enumerator is immediately after its *enumerator-definition*. [ Example:
```
const int x = 12;
enum { x = x };
```
Here, the enumerator `x` is initialized with the value of the constant `x`, namely 12. — end example]

6 After the point of declaration of a class member, the member name can be looked up in the scope of its class. [Note: This is true even if the class is an incomplete class. For example,
```
struct X {
  enum E { x = 16 };
  int b[X::x]; // OK
};
```
— end note ]

7 The point of declaration of a class first declared in an *elaborated-type-specifier* is as follows:
(7.1) — for a declaration of the form
```
class-key attribute-specifier-seq_opt identifier ;
```
the *identifier* is declared to be a *class-name* in the scope that contains the declaration, otherwise
(7.2) — for an elaborated-*type-specifier* of the form
```
class-key identifier
```
if the *elaborated-type-specifier* is used in the *decl-specifier-seq* or *parameter-declaration-clause* of a function defined in namespace scope, the *identifier* is declared as a *class-name* in the namespace that contains the declaration; otherwise, except as a friend declaration, the *identifier* is declared in the smallest namespace or block scope that contains the declaration. [Note: These rules also apply within templates. — end note] [Note: Other forms of elaborated-*type-specifier* do not declare a new name, and therefore must refer to an existing *type-name*. See 3.4.4 and 7.1.7.3. — end note]

8 The point of declaration for an *injected-class-name* (Clause 9) is immediately following the opening brace of the class definition.

9 The point of declaration for a function-local predefined variable (8.4) is immediately before the *function-body* of a function definition.

10 The point of declaration for a template parameter is immediately after its complete *template-parameter*. [ Example:
```
typedef unsigned char T;
template<class T
  = T // lookup finds the typedef name of unsigned char
  , N = 0> struct A { };
```
— end example ]

11 [Note: Friend declarations refer to functions or classes that are members of the nearest enclosing namespace, but they do not introduce new names into that namespace (7.3.1.2). Function declarations at block scope and variable declarations with the *extern* specifier at block scope refer to declarations that are members of an enclosing namespace, but they do not introduce new names into that scope. — end note ]

12 [Note: For point of instantiation of a template, see 14.6.4.1. — end note ]

### 3.3.3 Block scope [basic.scope.block]

1 A name declared in a block (6.3) is local to that block; it has *block scope*. Its potential scope begins at its point of declaration (3.3.2) and ends at the end of its block. A variable declared at block scope is a *local variable*.

2 The potential scope of a function parameter name (including one appearing in a lambda-declarator) or of a function-local predefined variable in a function definition (8.4) begins at its point of declaration. If the function has a function-try-block the potential scope of a parameter or of a function-local predefined variable ends at the end of the last associated handler, otherwise it ends at the end of the outermost block of the function definition. A parameter shall not be redeclared in the outermost block of the function definition nor in the outermost block of any handler associated with a function-try-block.

3 The name declared in an exception-declaration is local to the handler and shall not be redeclared in the outermost block of the handler.

4 Names declared in the init-statement, the for-range-declaration, and in the condition of if, while, for, and switch statements are local to the if, while, for, or switch statement (including the controlled statement), and shall not be redeclared in a subsequent condition of that statement nor in the outermost block (or, for the if statement, any of the outermost blocks) of the controlled statement; see 6.4.

### 3.3.4 Function prototype scope [basic.scope.proto]

1 In a function declaration, or in any function declarator except the declarator of a function definition (8.4), names of parameters (if supplied) have function prototype scope, which terminates at the end of the nearest enclosing function declarator.

### 3.3.5 Function scope [basic.funscope]

1 Labels (6.1) have function scope and may be used anywhere in the function in which they are declared. Only labels have function scope.

### 3.3.6 Namespace scope [basic.scope.namespace]

1 The declarative region of a namespace-definition is its namespace-body. Entities declared in a namespace-body are said to be members of the namespace, and names introduced by these declarations into the declarative region of the namespace are said to be member names of the namespace. A namespace member name has namespace scope. Its potential scope includes its namespace from the name's point of declaration (3.3.2) onwards; and for each using-directive (7.3.4) that nominates the member's namespace, the member's potential scope includes that portion of the potential scope of the using-directive that follows the member's point of declaration. [Example:

```
namespace N {
  int i;
  int g(int a) { return a; }
  int j();
  void q();
}
namespace { int l=1; }
// the potential scope of l is from its point of declaration to the end of the translation unit
namespace N {
  int g(char a) { // overloads N::g(int)
    return 1;
  }
  int i;          // error: duplicate definition
  int j();        // OK: duplicate function declaration
  int j() {       // OK: definition of N::j()
    return g(i);  // calls N::g(int)
  }
  int q();        // error: different return type
}
-- end example]

A namespace member can also be referred to after the :: scope resolution operator (5.1) applied to the name of its namespace or the name of a namespace which nominates the member's namespace in a using-directive; see 3.4.3.2.

The outermost declarative region of a translation unit is also a namespace, called the global namespace. A name declared in the global namespace has global namespace scope (also called global scope). The potential scope of such a name begins at its point of declaration (3.3.2) and ends at the end of the translation unit that is its declarative region. A name with global namespace scope is said to be a global name.

### 3.3.7 Class scope

The potential scope of a name declared in a class consists not only of the declarative region following the name's point of declaration, but also of all function bodies, default arguments, noexcept-specifiers, and brace-or-equal-initializers of non-static data members in that class (including such things in nested classes).

A name N used in a class S shall refer to the same declaration in its context and when re-evaluated in the completed scope of S. No diagnostic is required for a violation of this rule.

A name declared within a member function hides a declaration of the same name whose scope extends to or past the end of the member function's class.

The potential scope of a declaration that extends to or past the end of a class definition also extends to the regions defined by its member definitions, even if the members are defined lexically outside the class (this includes static data member definitions, nested class definitions, and member function definitions, including the member function body and any part of the declarator part of such functions which follows the declarator-id, including a parameter-declaration-clause and any default arguments (8.3.6)).

- [Example:

```
typedef int c;
enum { i = 1 };
class X {
    char v[i];          // error: i refers to ::i but when reevaluated is X::i
    int f() { return sizeof(c); } // OK: X::c
    char c;
    enum { i = 2 };
};
typedef char* T;
struct Y {
    T a;                // error: T refers to ::T but when reevaluated is Y::T
    typedef long T;
    T b;
};
typedef int I;
class D {
    typedef I I;        // error, even though no reordering involved
};
```

-- end example]

The name of a class member shall only be used as follows:

- — in the scope of its class (as described above) or a class derived (Clause 10) from its class,
