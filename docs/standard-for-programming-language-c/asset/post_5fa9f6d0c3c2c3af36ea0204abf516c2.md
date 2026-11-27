

## 5.1 Primary expressions

```
[Example:
typedef void *p;
typedef const int *q;
typedef int **ppi;
typedef const int **pci;
```

The composite pointer type of p and q is “pointer to const void”; the composite pointer type of ppi and pci is “pointer to const pointer to const int”. — end example]

### 5.1.1 Literals

1 A literal is a primary expression. Its type depends on its form (2.13). A string literal is an lvalue; all other literals are prvalues.

### 5.1.2 This

1 The keyword this names a pointer to the object for which a non-static member function (9.2.2.1) is invoked or a non-static data member’s initializer (9.2) is evaluated.

2 If a declaration declares a member function or member function template of a class X, the expression this is a prvalue of type “pointer to cv-qualifier-seq X” between the optional cv-qualifier-seq and the end of the function-definition, member-declarator, or declarator. It shall not appear before the optional cv-qualifier-seq and it shall not appear within the declaration of a static member function (although its type and value category are defined within a static member function as they are in a non-static member function). [Note: This is because declaration matching does not occur until the complete declarator is known. — end note] Unlike the object expression in other contexts, *this is not required to be of complete type for purposes of class member access (5.2.5) outside the member function body. [Note: Only class members declared prior to the declaration are visible. — end note] [Example:
struct A {
  char g();
  template<class T> auto f(T t) -> decltype(t + g())
  { return t + g(); }
};
template auto A::f(int t) -> decltype(t + g());
— end example]

3 Otherwise, if a member-declarator declares a non-static data member (9.2) of a class X, the expression this is a prvalue of type “pointer to X” within the optional default member initializer (9.2). It shall not appear elsewhere in the member-declarator.

4 The expression this shall not appear in any other context. [ Example:
class Outer {
  int a[sizeof(*this)]; // error: not inside a member function
  unsigned sz = sizeof(*this); // OK: in default member initializer
  void f() { }

int b[sizeof(*this)];   // OK
struct Inner {
    int c[sizeof(*this)];   // error: not inside a member function of Inner
};
};
— end example]

### 5.1.3 Parentheses

A parenthesized expression (E) is a primary expression whose type, value, and value category are identical to those of E. The parenthesized expression can be used in exactly the same contexts as those where E can be used, and with the same meaning, except as otherwise indicated.

### 5.1.4 Names

- id-expression:
  - qualified-id
  - unqualified-id

1 An id-expression is a restricted form of a primary-expression. [Note: An id-expression can appear after . and -> operators (5.2.5). — end note]
2 An id-expression that denotes a non-static data member or non-static member function of a class can only be used:
   (2.1) — as part of a class member access (5.2.5) in which the object expression refers to the member's class(65) or a class derived from that class, or
   (2.2) — to form a pointer to member (5.3.1), or
   (2.3) — if that id-expression denotes a non-static data member and it appears in an unevaluated operand. [ Example:
   struct S {
       int m;
   };
   int i = sizeof(S::m);   // OK
   int j = sizeof(S::m + 42);   // OK
   — end example]

### 5.1.4.1 Unqualified names

- unqualified-id:
  - identifier
  - operator-function-id
  - conversion-function-id
  - literal-operator-id
  - ~ class-name
  - ~ decltype-specifier
  - template-id

1 An identifier is an id-expression provided it has been suitably declared (Clause 7). [Note: For operator-function-ids, see 13.5; for conversion-function-ids, see 12.3.2; for literal-operator-ids, see 13.5.8; for template-ids, see 14.2. A class-name or decltype-specifier prefixed by ~ denotes a destructor; see 12.4. Within the definition of a non-static member function, an identifier that names a non-static member is transformed to a

(65) This also applies when the object expression is an implicit (*this) (9.2.2).

class member access expression (9.2.2). — end note ] The type of the expression is the type of the identifier. The result is the entity denoted by the identifier. The expression is an lvalue if the entity is a function, variable, or data member and a prvalue otherwise; it is a bit-field if the identifier designates a bit-field (8.5).

### 5.1.4.2 Qualified names

```
qualified-id:
  nested-name-specifier template_opt unqualified-id
nested-name-specifier:
  ::
  type-name ::
  namespace-name ::
  decltype-specifier ::
  nested-name-specifier identifier ::
  nested-name-specifier template_opt simple-template-id ::
```

- 1. The type of the entity denoted by a decltype-specifier in a nested-name-specifier shall be a class or enumeration type.
- 2. A nested-name-specifier that denotes a class, optionally followed by the keyword template (14.2), and then followed by the name of a member of either that class (9.2) or one of its base classes (Clause 10), is a qualified-id; 3.4.3.1 describes name lookup for class members that appear in qualified-ids. The result is the member. The type of the result is the type of the member. The result is an lvalue if the member is a static member function or a data member and a prvalue otherwise. [Note: A class member can be referred to using a qualified-id at any point in its potential scope (3.3.7). — end note ] Where class-name :: class-name is used, the two class-names shall refer to the same class; this notation names the destructor (12.4). The form ~ decltype-specifier also denotes the destructor, but it shall not be used as the unqualified-id in a qualified-id. [Note: A typedef-name that names a class is a class-name (9.1). — end note ]
- 3. The nested-name-specifier :: names the global namespace. A nested-name-specifier that names a namespace, optionally followed by the keyword template (14.2), and then followed by the name of a member of that namespace (or the name of a member of a namespace made visible by a using-directive), is a qualified-id; 3.4.3.2 describes name lookup for namespace members that appear in qualified-ids. The result is the member. The type of the result is the type of the member. The result is an lvalue if the member is a function or a variable and a prvalue otherwise.
- 4. A nested-name-specifier that denotes an enumeration (7.2), followed by the name of an enumerator of that enumeration, is a qualified-id that refers to the enumerator. The result is the enumerator. The type of the result is the type of the enumeration. The result is a prvalue.
- 5. In a qualified-id, if the unqualified-id is a conversion-function-id, its conversion-type-id shall denote the same type in both the context in which the entire qualified-id occurs and in the context of the class denoted by the nested-name-specifier.

### 5.1.5 Lambda expressions

```
lambda-expression:
  lambda-introducer lambda-declarator_opt compound-statement
lambda-introducer:
  [ lambda-capture_opt ]
lambda-capture:
  capture-default
  capture-list
  capture-default , capture-list
capture-default:
  &
  =
```

```
capture-list:
  capture ...opt
  capture-list , capture ...opt
capture:
  simple-capture
  init-capture
simple-capture:
  identifier
  & identifier
  this
  * this
init-capture:
  identifier initializer
  & identifier initializer
lambda-declarator:
  ( parameter-declaration-clause ) decl-specifier-seq_opt
  noexcept-specifier_opt attribute-specifier-seq_opt trailing-return-type_opt
```

1 Lambda expressions provide a concise way to create simple function objects. [ Example:

```
#include <algorithm>
#include <cmath>
void abssort(float* x, unsigned N) {
  std::sort(x, x + N, [](float a, float b) { return std::abs(a) < std::abs(b); });
}
```

— end example ]

2 In the decl-specifier-seq of the lambda-declarator, each decl-specifier shall either be mutable or constexpr. [ Example:

```
auto monoid = [](auto v) { return [v] { return v; }; };
auto add = [](auto m1) constexpr {
  auto ret = m1();
  return [r](auto m2) mutable {
    auto nil = [r]() mutable constexpr
      auto plus = [r]{ auto m2val = m2val; };
    ret = plus(m2());
    return monoid(ret);
  };
};

constexpr auto zero = monoid(0);
constexpr auto one = monoid(1);
static_assert(add(one)(zero) == one()); // OK

// Since two below is not declared constexpr, an evaluation of its constexpr member function call operator
// cannot perform an lvalue-to-rvalue conversion on one of its subobjects (that represents its capture)
// in a constant expression.
auto two = monoid(2);
assert((two == 2) // OK, not a constant expression.
static_assert(add(one)(one) == two()); // ill-formed: two() is not a constant expression
static_assert(add(one)(one) == monoid(2)()); // OK
```

— end example ]

