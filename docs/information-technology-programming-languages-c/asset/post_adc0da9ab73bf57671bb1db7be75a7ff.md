
the entity is a class, the definitions of members of the class appearing outside the class's member-specification.

[Note: This access also applies to implicit references to constructors, conversion functions, and destructors. — end note]

- 7 [Example:
class A {
  typedef int I; // private member
  I f();
  friend I g(I);
  static I x;
  template<int> struct Q;
  template<int> friend struct R;
protected:
  struct B {};
};

A::I A::f() { return 0; }
A::I g(A::I p = A::x);
A::I g(A::I p) { return 0; }
A::I A::x = 0;
template<A::I> struct A::Q {};
template<A::I> struct R {};

struct D : A::B; A {};

Here, all the uses of A::I are well-formed because A::f, A::x, and A::Q are members of class A and g and R are friends of class A. This implies, for example, that access checking on the first use of A::I must be deferred until it is determined that this use of A::I is as the return type of a member of class A. Similarly, the use of A::B as a base-specifier is well-formed because D is derived from A, so checking of base-specifiers must be deferred until the entire base-specifier-list has been seen. — end example]

- 8 The names in a default argument (11.3.6) are bound at the point of declaration, and access is checked at that point rather than at any points of use of the default argument. Access checking for default arguments in function templates and in member functions of class templates is performed as described in 17.7.1.

- 9 The names in a default template-argument (17.1) have their access checked in the context in which they appear rather than at any points of use of the default template-argument. [Example:
class B { };
template <class T> class C {
protected:
  typedef T TT;
};

template <class U, class V = typename U::TT>
class D : public U { };

D<C<CB>> d; // access error, C::TT is protected
— end example]

## 14.1 Access specifiers [class.access.spec]

- 1 Member declarations can be labeled by an access-specifier (Clause 13):
access-specifier: member-specification_opt

An access-specifier specifies the access rules for members following it until the end of the class or until another access-specifier is encountered. [Example:

```
class X {
 int a; // X::a is private by default: class used
 public:
 int b; // X::b is public
 int c; // X::c is public
};
— end example]
```

- 2 Any number of access specifiers is allowed and no particular order is required. [Example:

struct S {
 int a; // S::a is public by default: struct used
 protected:
 int b; // S::b is protected
 private:
 int c; // S::c is private
 public:
 int d; // S::d is public
};
— end example]

- 3 [Note: The effect of access control on the order of allocation of data members is described in 12.2. — end note]

- 4 When a member is redeclared within its class definition, the access specified at its redeclaration shall be the same as at its initial declaration. [Example:

struct S {
 class A;
 enum E : int;
 private:
 class A { }; // error: cannot change access
 enum E : int { e0 }; // error: cannot change access
};
— end example]

- 5 [Note: In a derived class, the lookup of a base class name will find the injected-class-name instead of the name of the base class in the scope in which it was declared. The injected-class-name might be less accessible than the name of the base class in the scope in which it was declared. — end note]

[Example:

class A { };
class B : private A { };
class C : public B {
 class C : public A { }; // error: injected-class-name A is inaccessible
 ::A* q; // OK
};
— end example]

## 14.2 Accessibility of base classes and base class members [class.access.base]

- 1 If a class is declared to be a base class (Clause 13) for another class using the public access specifier, the public members of the base class are accessible as public members of the derived class and protected members of the base class are accessible as protected members of the derived class. If a class is declared to be a base class for another class using the protected access specifier, the public and protected members of the base class are accessible as protected members of the derived class. If a class is declared to be a base class for another class using the private access specifier, the public and protected members of the base class are accessible as private members of the derived class 114).

- 2 In the absence of an access-specifier for a base class, public is assumed when the derived class is defined with the class-key struct and private is assumed when the class is defined with the class-key class. [ Example:

```
class B { /* ... */ };
class D1 : private B { /* ... */ };
class D2 : public B { /* ... */ }; // B private by default
class D3 : B { /* ... */ };
struct D4 : public B { /* ... */ };
struct D5 : private B { /* ... */ }; // B public by default
struct D6 : B { /* ... */ }; // B public by default
class D7 : protected B { /* ... */ };
struct D8 : protected B { /* ... */ };
```

Here B is a public base of D2, D4, and D6, a private base of D1, D3, and D5, and a protected base of D7 and D8. — end example]

- 3 [Note: A member of a private base class might be inaccessible as an inherited member name, but accessible directly. Because of the rules on pointer conversions (7.11) and explicit casts (8.4), a conversion from a pointer to a derived class to a pointer to an inaccessible base class might be ill-formed if an implicit conversion is used, but well-formed if an explicit cast is used. For example,

```
class B {
public:
  int mi; // non-static member
  static int si; // static member
};
class D : private B { };
class DD : public D {
  void f();
};
```

```
void DD::f() { // error: mi is private in D
  mi = 3; // error: si is private in D
  si = 3; // OK (b.mi is different from this->mi)
  B::b = 3; // OK (b.si is different from this->si)
  ::B::si = 3; // OK
  ::B::bpl = this; // error: B is a private base class
  ::B* bp2 = (::B*)this; // OK with cast
  bp2->mi = 3; // OK: access through a pointer to B.
}
```

- 4 A base class B of N is accessible at R, if
  - (4.1) — an invented public member of B would be a public member of N, or
  - (4.2) — R occurs in a member or friend of class N, and an invented public member of B would be a private or protected member of N, or
  - (4.3) — R occurs in a member or friend of a class P derived from N, and an invented public member of B would be a private or protected member of P, or

114) As specified previously in Clause 14, private members of a base class remain inaccessible even to derived classes unless friend declarations within the base class definition are used to grant access explicitly.

  - (4.4) — there exists a class S such that B is a base class of S accessible at R and S is a base class of N accessible at R.

[Example:
class B {
public:
  int m;
};
class S: private B {
  friend class N;
};
class N: private S {
  void f() {
    B* p = this;   // OK because class S satisfies the fourth condition above: B is a base class of N
                   // accessible in f() because B is an accessible base class of S and S is an accessible
                   // base class of N.
  }
};
[end example]

- 5 If a base class is accessible, one can implicitly convert a pointer to a derived class to a pointer to that base class (7.11, 7.12). [Note: It follows that members and friends of a class X can implicitly convert an X* to a pointer to a private or protected immediate base class of X. — end note] The access to a member is affected by the class in which the member is named. This naming class is the class in which the member name was looked up and found. [Note: This (8.2.5) is used to name the member (as in p->f; m), e.g., when a class member access operator (8.2.5) is used (including cases when an implicit “this->” is added). If both a class member access operator and a qualified-id are used to name the member (as in p->T::m), the class naming the member is the class denoted by the nested-name-specifier of the qualified-id (that is, T). — end note] A member m is accessible at the point R when named in class N if
  - (5.1) — m as a member of N is public, or
  - (5.2) — m as a member of N is private, and R occurs in a member or friend of class N, or
  - (5.3) — m as a member of N is protected, and R occurs in a member or friend of class N, or in a member of a class P derived from N, where m as a member of P is public, private, or protected, or
  - (5.4) — there exists a base class B of N that is accessible at R, and m is accessible at R when named in class B.

[Example:
class B;
class A {
  private:
    int i;
    friend void f(B*);
};
class B : public A {
  void f(B* p) {
    p->i = 1;   // OK: B* can be implicitly converted to A*, and f has access to i in A
  }
}
[end example]
