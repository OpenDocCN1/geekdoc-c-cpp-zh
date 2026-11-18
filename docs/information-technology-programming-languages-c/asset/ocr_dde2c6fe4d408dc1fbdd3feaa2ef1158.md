```
};
const X cx;
X x = x; // error: X::X(X&) cannot copy cx into x
```

— end example ] — end note ]

5 A declaration of a constructor for a class X is ill-formed if its first parameter is of type (optionally cv-qualified) X and either there are no other parameters or else all other parameters have default arguments. A member function template is never instantiated to produce such a constructor signature. [ Example:

```
struct S {
  template<typename T> S(T);
  S();
};

S g;

void h() {
  S a(g); // does not instantiate the member template to produce S::S<S>(g);
  // uses the implicitly declared copy constructor
}
```

— end example ]

6 If the class definition does not explicitly declare a copy constructor, a non-explicit one is declared implicitly. If the class definition declares a move constructor or move assignment operator, the implicitly declared copy constructor is defined as deleted; otherwise, it is defined as defaulted (11.4). The latter case is deprecated if the class has a user-declared copy assignment operator or a user-declared destructor.

7 The implicitly-declared copy constructor for a class X will have the form
X::X(const X&)
if each potentially constructed subobject of a class type M (or array thereof) has a copy constructor whose first parameter is of type const M& or const volatile M&.119) Otherwise, the implicitly-declared copy constructor will have the form
X::X(X&)

8 If the definition of a class X does not explicitly declare a move constructor, a non-explicit one will be implicitly declared as defaulted if and only if

+   (8.1) — X does not have a user-declared copy constructor,
+   (8.2) — X does not have a user-declared copy assignment operator,
+   (8.3) — X does not have a user-declared move assignment operator, and
+   (8.4) — X does not have a user-declared destructor.

[ Note: When the move constructor is not implicitly declared or explicitly supplied, expressions that otherwise would have invoked the move constructor may instead invoke a copy constructor. — end note ]

9 The implicitly-declared move constructor for class X will have the form
X::X(X&&)

10 An implicitly-declared copy/move constructor is an inline public member of its class. A defaulted copy/move constructor for a class X is defined as deleted (11.4.3) if X has:

+   (10.1) — a variant member with a non-trivial corresponding constructor and X is a union-like class,

119) This implies that the reference parameter of the implicitly-declared copy constructor cannot bind to a volatile value; see C.1.9.