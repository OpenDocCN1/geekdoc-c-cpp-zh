
```cpp
void f() {
  [x]()->int {
    return operator()(this->x + y); // equivalent to S1::operator()(this->x + (*this).y)
    // this has type S1*
  };
};
};
```

— end example ] Further, a variable __func__ is implicitly defined at the beginning of the compound-statement of the lambda-expression, with semantics as described in 8.4.1.

9 If a lambda-capture includes a capture-default that is &, no identifier in a simple-capture of that lambda-capture shall be preceded by &. If a lambda-capture includes a capture-default that is =, each simple-capture of that lambda-capture shall be of the form "& identifier" or "* this". [Note: The form [&,this] is redundant but accepted for compatibility with ISO C++ 2014. — end note] Ignoring appearances in initializers of init-captures, an identifier or this shall not appear more than once in a lambda-capture. [Example:

```cpp
struct S2 { void f(int i) { };
void S2::f(int i) {
  [&, i] { // OK
  [&, i] {}; // error: i preceded by & when & is the default
  [=, *this] {}; // OK
  [=, this] {}; // error: this when = is the default
  [i, i] {}; // error: i repeated
  [this, this] {}; // error: this appears twice
}
```

— end example ]

10 A lambda-expression whose smallest enclosing scope (3.3.3) is a block scope (3.3.3) is a local lambda expression; any other lambda-expression shall not have a capture-default or simple-capture in its lambda-introducer. The reaching scope of a local lambda expression is the set of enclosing scopes up to and including the innermost enclosing function and its parameters. [Note: This reaching scope includes any intervening lambda-expressions. — end note]

11 The identifier in a simple-capture is looked up using the usual rules for unqualified name lookup (3.4.1); each such lookup shall find an entity. An entity that is designated by a simple-capture is said to be explicitly captured, and shall be *this (when the simple-capture is "this" or "* this") or a variable with automatic storage duration declared in the reaching scope of the local lambda expression.

12 An init-capture behaves as if it declares and explicitly captures a variable of the form "auto init-capture ;" whose declarative region is the lambda-expression's compound-statement, except that:

- (12.1) — if the capture is by copy (see below), the non-static data member declared for the capture and the variable are treated as two different ways of referring to the same object, which has the lifetime of the non-static data member, and no additional copy and destruction is performed, and

- (12.2) — if the capture is by reference, the variable's lifetime ends when the closure object's lifetime ends.

[Note: This enables an init-capture like "x = std::move(x)"; the second "x" must bind to a declaration in the surrounding context. — end note ] [Example:

```cpp
int x = 4;
auto y = [&r = x, x = x+1]()->int {
  r += 2;
  return x+2;
}(); // Updates :x to 6, and initializes y to 7.
```

— end example ]

13 A lambda-expression with an associated capture-default that does not explicitly capture *this* or a variable with automatic storage duration (this excludes any *id-expression* that has been found to refer to an init-capture's associated non-static data member), is said to implicitly capture the entity (i.e., *this* or a variable) if the compound-statement:

- (13.1) — odr-uses (3.2) the entity (in the case of a variable),
- (13.2) — odr-uses (3.2) *this* (in the case of the object designated by *this*), or
- (13.3) — names the entity in a potentially-evaluated expression (3.2) where the enclosing full-expression depends on a generic lambda parameter declared within the reaching scope of the *lambda-expression*.

[Example:
void f(int, const int (&)[2] = {}) { } // #1
void f(const int&, const int (&)[1]) { } // #2
void test() {
    const int x = 17;
    auto g = [](auto a) { // OK: calls #1, does not capture x
        f(x);
    };
    auto g2 = [=](auto a) {
        int selector[sizeof(a) == 1 ? 1 : 2]{};
        f(x, selector); // OK: is a dependent expression, so captures x
    };
}
```

— end example] All such implicitly captured entities shall be declared within the reaching scope of the lambda-expression. [Note: The implicit capture of an entity by a nested lambda-expression can cause its implicit capture by the containing lambda-expression (see below). Implicit odr-uses of *this* can result in implicit capture. — end note]

14 An entity is captured if it is captured explicitly or implicitly. An entity captured by a *lambda-expression* is odr-used (3.2) in the scope containing the *lambda-expression*. If *this* is captured by a local lambda expression, its nearest enclosing function shall be a non-static member function. If a *lambda-expression* or an instantiation of the function call operator template of a generic lambda odr-uses (3.2) *this* or a variable with automatic storage duration from its reaching scope, that entity shall be captured by the *lambda-expression*. If a *lambda-expression* captures an entity and that entity is not defined or captured in the immediately enclosing lambda expression or function, the program is ill-formed. [Example:

```cpp
void f1(int i) {
    int const N = 20;
    auto m1 = [=]{
        int const M = 30;
        auto m2 = [i]{
            int x[M][N]; // OK: N and M are not odr-used
            x[0][0] = i; // OK: i is explicitly captured by m2 and implicitly captured by m1
        };
    };
}
struct s1 {
    int f;
    void work(int n) {
        int m = *n;
        int j = 40;
        auto m3 = [this,m] { // error: j not captured by m3
            auto m4 = [&,j] { // error: n implicitly captured by m4 but not captured by m3
                int x = n;
                x += m;        // OK: m implicitly captured by m4 and explicitly captured by m3
                x += i;        // error: i is outside of the reaching scope
                x += f;        // OK: this captured implicitly by m4 and explicitly by m3
            };
        };
    };
};
```

```cpp
struct s2 {
  double ohseven = .007;
  auto f() {
    return [this] {
      return [*this] {
        return ohseven;   // OK
      }();
    };
  }
  auto g() {
    return [] {
      return [*this] {};  // error: *this not captured by outer lambda-expression
    };
  }
};
```

— end example]
15 [ A lambda-expression appearing in a default argument shall not implicitly or explicitly capture any entity.

[ Example:
void f2() {
  int i = 1;
  void g1(int = ([]{ return i; })());        // ill-formed
  void g2(int = ([]{ return 0; })());        // ill-formed
  void g3(int = ([]{ return i; })());        // ill-formed
  void g4(int = ([]{ return 0; })());        // OK
  void g5(int = ([]{ return sizeof i; })()); // OK
}
— end example]

16 — An entity is captured by copy if

- (16.1) — it is implicitly captured, the capture-default is =, and the captured entity is not *this, or
- (16.2) — it is explicitly captured with a capture that is not of the form this, & identifier, or & identifier initializer.

For each entity captured by copy, an unnamed non-static data member is declared in the closure type. The declaration order of these members is unspecified. The type of such a data member is the referenced type if the entity is a reference to an object, an lvalue reference to the referenced function type if the entity is a reference to a function, or the type of the corresponding captured entity otherwise. A member of an anonymous union shall not be captured by copy.

17 Every id-expression within the compound-statement of a lambda-expression that is an odr-use (3.2) of an entity captured by copy is transformed into an access to the corresponding unnamed data member of the closure type. [ Note: An id-expression that is not an odr-use refers to the original entity, never a member of the closure type. Furthermore, such an id-expression does not cause the implicit capture of the entity. — end note ] If *this is captured by copy, each odr-use of this is transformed into a pointer to the corresponding
