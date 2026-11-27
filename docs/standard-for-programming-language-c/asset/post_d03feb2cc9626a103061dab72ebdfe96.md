
```
A::A() {}
B::B() {}

B::B a; // object of type A
A::A a; // error; A::A is not a type name
struct A::A a2; // object of type A
- end example -
```

A class member name hidden by a name in a nested declarative region or by the name of a derived class member can still be found if qualified by the name of its class followed by the :: operator.

## 3.4.3.2 Namespace members [namespace.qual]

- If the nested-name-specifier of a qualified-id nominates a namespace (including the case where the nested-name-specifier is ::, i.e., nominating the global namespace), the name specified after the nested-name-specifier is looked up in the scope of the namespace. The names in a template-argument of a template-id are looked up in the context in which the entire postfix-expression occurs.

- For a namespace X and name m, the namespace-qualified lookup set S(X,m) is defined as follows: Let S'(X,m) be the set of all declarations of m in X and the inline namespace set of X (7.3.1). If S'(X,m) is not empty, S(X,m) is S'(X,m); otherwise, S(X,m) is the union of S(Ni, m) for all namespaces Ni nominated by using-directives in X and its inline namespace set.

- Given X::m (where X is a user-declared namespace), or given ::m (where X is the global namespace), if S(X,m) is the empty set, the program is ill-formed. Otherwise, if S(X,m) has exactly one member, or if the context of the reference is a using-declaration (7.3.3.4), S(X,m) is the required set of declarations of m. Otherwise if the use of m is not one that allows a unique declaration to be chosen from S(X,m), the program is ill-formed. [Example:

```
int x;
namespace Y {
void f(float);
void h(int);
}

namespace Z {
void h(double);
}

namespace A {
using namespace Y;
void f(int);
void g(int);
int i;
}

namespace B {
using namespace Z;
void f(char);
int i;
}

namespace AB {
using namespace A;
using namespace B;
void g();
}
}
void h()
{
    AB::g();    // g is declared directly in AB, therefore S is {AB::g()} and AB::g() is chosen
    AB::f(1);   // f is not declared directly in AB so the rules are applied recursively to A and B;
                // namespace Y is not searched and Y::f(float) is not considered;
                // S is {A::f(int), B::f(char)} and overload resolution chooses A::f(int)
    AB::f('c'); // as above but resolution chooses B::f(char)
    AB::x;    // x is not declared directly in A or B, so the rules
                // are applied recursively to Y and Z, and S is {} so the program is ill-formed
    AB::i;    // i is not declared directly in AB so the rules are applied recursively to A and B,
                // S is {A::i,B::i} so the use is ambiguous and the program is ill-formed
    AB::h(16.8);// h is not declared directly in AB and not declared directly in A or B so the rules
                // are applied recursively to Y and Z, S is {Y::h(int), Z::h(double)} and
                // overload resolution chooses Z::h(double)
}
// end example
```

4 [ Note: The same declaration found more than once is not an ambiguity (because it is still a unique declaration). Example:

```
namespace A {
    int a;
}

namespace B {
    using namespace A;
}

namespace C {
    using namespace A;
}

namespace BC {
    using namespace B;
    using namespace C;
}

void f()
{
    BC::a;    // OK: S is {A::a,A::a}
}

namespace D {
    using A::a;
}

namespace BD {
    using namespace B;
    using namespace D;
}
}
void g()
{
BD::a++; // OK: S is {A::a}
}
— end example ]
— end note ]
```

- 5 [ Example: Because each referenced namespace is searched at most once, the following is well-defined:

```
namespace B {
int b;
}
namespace A {
using namespace B;
int a;
}
namespace B {
using namespace A;
}
void f()
{
A::a++; // OK: a declared directly in A, S is {A::a}
A::b++; // OK: both A and B searched (once), S is {A::a}
A::b++; // OK: both A and B searched (once), S is {B::b}
B::b++; // OK: b declared directly in B, S is {B::b}
}
— end example ]
```

- 6 During the lookup of a qualified namespace member name, if the lookup finds more than one declaration of the member, and if one declaration introduces a class name or enumeration name and the other declarations either introduce the same variable, the same enumerator or a set of functions, the non-type name hides the class or enumeration name if and only if the declarations are from the same namespace; otherwise (the declarations are from different namespaces), the program is ill-formed. [ Example:

```
namespace A {
struct x {};
int x;
int y;
}
namespace B {
struct y {};
}
namespace C {
using namespace A;
using namespace B;
int i = C::x; // OK: A::x (of type int)
int j = C::y; // ambiguous, A::y or B::y
}
— end example ]
```

7 In a declaration for a namespace member in which the declarator-id is a qualified-id, given that the qualified-id for the namespace member has the form nested-name-specifier unqualified-id the unqualified-id shall name a member of the namespace designated by the nested-name-specifier or of an element of the inline namespace set (7.3.1) of that namespace. [ Example:

```
namespace A {
  namespace B {
    void f1(int);
  }
}
using namespace B;
}
void A::f1(int) { } // ill-formed, f1 is not a member of A
```

— end example ] However, in such namespace member declarations, the nested-name-specifier may rely on using-directives to implicitly provide the initial part of the nested-name-specifier. [ Example:

```
namespace A {
  namespace B {
    void f1(int);
  }
}
namespace C {
  namespace D {
    void f1(int);
  }
}
using namespace A;
using namespace C::D;
void B::f1(int) { } // OK, defines A::B::f1(int)
— end example ]
```

## 3.4.4 Elaborated type specifiers [basic.lookup.elab]

- 1 An elaborated-type-specifier (7.1.7.3) may be used to refer to a previously declared class-name or enum-name even though the name has been hidden by a non-type declaration (3.3.10).

- 2 If the elaborated-type-specifier has no nested-name-specifier, and unless the elaborated-type-specifier appears in a declaration with the following form:

```
class-key attribute-specifier-seq_opt identifier ;
```

the identifier is looked up according to 3.4.1 but ignoring any non-type names that have been declared. If the elaborated-type-specifier is introduced by the enum keyword and this lookup does not find a previously declared type-name, the elaborated-type-specifier is ill-formed. If the elaborated-type-specifier is introduced by the class-key and this lookup does not find a previously declared type-name, or if the elaborated-type-specifier appears in a declaration with the form:

```
class-key attribute-specifier-seq_opt identifier ;
```

the elaborated-type-specifier is a declaration that introduces the class-name as described in 3.3.2.

- 3 If the elaborated-type-specifier has a nested-name-specifier, qualified name lookup is performed, as described in 3.4.3, but ignoring any non-type names that have been declared. If the name lookup does not find a previously declared type-name, the elaborated-type-specifier is ill-formed. [ Example:

```
struct Node {
struct Node* Next;            // OK: Refers to Node at global scope
struct Data* Data;            // OK: Declares type Data
};                            // at global scope and member Data

struct Data {
    struct Node* Node;        // OK: Refers to Node at global scope
    friend struct ::Glob;     // error: Glob is not declared, cannot introduce a qualified type (7.1.7.3)
    friend struct Glob;       // OK: Refers to (as yet) undeclared Glob at global scope.
    /* ... */                 //
};

struct Base {
    struct Data;              // OK: Declares nested Data
    struct ::Data* thatData;  // OK: Refers to ::Data
    struct Base::Data* thisData; // OK: Refers to nested Data
    friend class ::Data;      // OK: global Data is a friend
    friend class Data;        // OK: nested Data is a friend
    struct Data { /* ... */ }; // Defines nested Data
};

struct Data;                  // OK: Redeclares Data at global scope
struct ::Data;                // error: cannot introduce a qualified type (7.1.7.3)
struct Base::Data;            // error: cannot introduce a qualified type (7.1.7.3)
struct Base::Datum;           // error: Datum undefined
struct Base::Data* pbase;     // OK: refers to nested Data
— end example]
```

## 3.4.5 Class member access [basic.lookup.classref]

1 In a class member access expression (5.2.5), if the . or -> token is immediately followed by an identifier followed by a <, the identifier must be looked up to determine whether the < is the beginning of a template argument list (14.2) or a less-than operator. The identifier is first looked up in the class of the object expression. If the identifier is not found, it is then looked up in the context of the entire postfix-expression and shall name a class template.

2 If the id-expression in a class member access (5.2.5) is an unqualified-id, and the type of the object expression is of a class type C, the unqualified-id is looked up in the scope of class C. For a pseudo-destructor call (5.2.4), the unqualified-id is looked up in the context of the complete postfix-expression.

3 If the unqualified-id is ~type-name, the type-name is looked up in the context of the entire postfix-expression. If the type T of the object expression is of a class type C, the type-name is also looked up in the scope of class C. At least one of the lookups shall find a name that refers to cv T. [Example:

```
struct A { };

struct B {
    struct A { };
    void f(::A* a);
};

void B::f(::A* a) {
    a->~A();              // OK: lookup in *a finds the injected-class-name
}
— end example]
```
