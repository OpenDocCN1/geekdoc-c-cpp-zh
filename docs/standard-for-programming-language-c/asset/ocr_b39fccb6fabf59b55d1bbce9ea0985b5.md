a class X only has a copy assignment operator with a parameter of type X&, an expression of type const X cannot be assigned to an object of type X. [ Example:

```
struct X {
    X();
    X& operator=(X&);
};
const X cx;
X x;
void f() {
    x = cx; // error: X::operator=(X&) cannot assign cx into x
}
```

— end example ] — end note ]

+   2 If the class definition does not explicitly declare a copy assignment operator, one is declared implicitly. If the class definition declares a move constructor or move assignment operator, the implicitly declared copy assignment operator is defined as deleted; otherwise, it is defined as defaulted (8.4). The latter case is deprecated if the class has a user-declared copy constructor or a user-declared destructor. The implicitly-declared copy assignment operator for a class X will have the form

```
X& X::operator=(const X&)
```

if

+   (2.1) — each direct base class B of X has a copy assignment operator whose parameter is of type const B&, const volatile B& or B, and

+   (2.2) — for all the non-static data members of X that are of a class type M (or array thereof), each such class type has a copy assignment operator whose parameter is of type const M&, const volatile M& or M.[121]

Otherwise, the implicitly-declared copy assignment operator will have the form

```
X& X::operator=(X&)
```

+   3 A user-declared move assignment operator X::operator= is a non-static non-template member function of class X with exactly one parameter of type X&&, const X&&, volatile X&&, or const volatile X&&. [ Note: An overloaded assignment operator must be declared to have only one parameter; see 13.5.3. — end note ] [ Note: More than one form of move assignment operator may be declared for a class. — end note ]

+   4 If the definition of a class X does not explicitly declare a move assignment operator, one will be implicitly declared as defaulted if and only if

+   (4.1) — X does not have a user-declared copy constructor,

+   (4.2) — X does not have a user-declared move constructor,

+   (4.3) — X does not have a user-declared copy assignment operator, and

+   (4.4) — X does not have a user-declared destructor.

[ Example: The class definition

```
struct S {
    int a;
    S& operator=(const S&) = default;
};
```

will not have a default move assignment operator implicitly declared because the copy assignment operator has been user-declared. The move assignment operator may be explicitly defaulted.

```
struct S {
```

121) This implies that the reference parameter of the implicitly-declared copy assignment operator cannot bind to a volatile value; see C.1.9.