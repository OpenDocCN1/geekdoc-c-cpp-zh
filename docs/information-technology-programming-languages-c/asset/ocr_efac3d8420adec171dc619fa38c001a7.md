```
```cpp
struct X {
  void g() const;
  void h() const volatile;
};
```
```

X::g is a const member function and X::h is a const volatile member function. — end example]

+   5 A non-static member function may be declared with a ref-qualifier (11.3.5); see 16.3.1.

+   6 A non-static member function may be declared virtual (13.3) or pure virtual (13.4).

# 12.2.2.1 The this pointer [class.this]

+   1 In the body of a non-static (12.2.1) member function, the keyword this is a prvalue expression whose value is the address of the object for which the function is called. The type of this in a member function of a class X is X*. If the member function is declared const, the type of this is const X*, if the member function is declared volatile, the type of this is volatile X*, and if the member function is declared const volatile, the type of this is const volatile X*. [Note: Thus in a const member function, the object for which the function is called is accessed through a const access path. — end note] [Example:

```
```cpp
struct s {
  int a;
  int f() const;
  int g() { return a++; } // error
  int h() const { return a++; } // error
};
int s::f() const { return a; }
```
```

The a++ in the body of s::h is ill-formed because it tries to modify (a part of) the object for which s::h() is called. This is not allowed in a const member function because this is a pointer to const; that is, *this has const type. — end example]

+   2 Similarly, volatile semantics (10.1.7.1) apply in volatile member functions when accessing the object and its non-static data members.

+   3 A cv-qualified member function can be called on an object-expression (8.2.5) only if the object-expression is as cv-qualified or less-cv-qualified than the member function. [Example:

```
```cpp
void k(sk x, const sk y) {
  x.f();
  x.g();
  y.f();
  y.g(); // error
}
```
```

The call y.g() is ill-formed because y is const and s::g() is a non-const member function, that is, s::g() is less-qualified than the object-expression y. — end example]

+   4 Constructors (15.1) and destructors (15.4) shall not be declared const, volatile or const volatile. [Note: However, these functions can be invoked to create and destroy objects with cv-qualified types, see 15.1 and 15.4. — end note]

# 12.2.3 Static members [class.static]

+   1 A static member s of class X may be referred to using the qualified-id expression X::s; it is not necessary to use the class member access syntax (8.2.5) to refer to a static member. A static member may be referred to using the class member access syntax, in which case the object expression is evaluated. [Example:

```
```cpp
struct process {
  static void reschedule();
};
```
```