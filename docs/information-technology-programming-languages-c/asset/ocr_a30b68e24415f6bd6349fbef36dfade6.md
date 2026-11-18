class for another class using the private access specifier, the public and protected members of the base class are accessible as private members of the derived class114).

+   2 In the absence of an access-specifier for a base class, public is assumed when the derived class is defined with the class-key struct and private is assumed when the class is defined with the class-key class. [ Example:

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

+   3 [Note: A member of a private base class might be inaccessible as an inherited member name, but accessible directly. Because of the rules on pointer conversions (7.11) and explicit casts (8.4), a conversion from a pointer to a derived class to a pointer to an inaccessible base class might be ill-formed if an implicit conversion is used, but well-formed if an explicit cast is used. For example,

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

+   4 A base class B of N is accessible at R, if

+   (4.1) — an invented public member of B would be a public member of N, or

+   (4.2) — R occurs in a member or friend of class N, and an invented public member of B would be a private or protected member of N, or

+   (4.3) — R occurs in a member or friend of a class P derived from N, and an invented public member of B would be a private or protected member of N, or

114) As specified previously in Clause 14, private members of a base class remain inaccessible even to derived classes unless friend declarations within the base class definition are used to grant access explicitly.