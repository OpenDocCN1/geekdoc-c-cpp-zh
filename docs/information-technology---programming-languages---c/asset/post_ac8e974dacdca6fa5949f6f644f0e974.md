
```
bp2->mi = 3;    // OK: access through a pointer to B.
}
— end note]
```

- 4 A base class B of N is accessible at R, if
  - an invented public member of B would be a public member of N, or
  - R occurs in a member or friend of class N, and an invented public member of B would be a private or protected member of N, or
  - R occurs in a member or friend of a class P derived from N, and an invented public member of B would be a private or protected member of P, or
  - there exists a class S such that B is a base class of S accessible at R and S is a base class of N accessible at R.

[Example:
class B {
public:
    int m;
};

class S : private B {
    friend class N;
};

class N : private S {
    void f() {
        B* p = this;    // OK because class S satisfies the fourth condition
                        // above: B is a base class of N accessible in f() because
                        // B is an accessible base class of S and S is an accessible
                        // base class of N.
    }
}
— end example]

- 5 If a base class is accessible, one can implicitly convert a pointer to a derived class to a pointer to that base class (4.10, 4.11). [Note: It follows that members and friends of a class X can implicitly convert an X* to a pointer to a private or protected immediate base class of X. — end note] The access to a member is affected by the class in which the member is named. This naming class is the class in which the member name was looked up and found. [Note: This class can be explicit, e.g., when a qualified-id is used, or implicit, e.g., when a class member access operator (5.2.5) is used (including cases where an implicit “this->” is added). If both a class member access operator and a qualified-id are used to name the member (as in p->T::m), the class naming the member is the class denoted by the nested-name-specifier of the qualified-id (that is, T). — end note] A member m is accessible at the point R when named in class N if
  - m as a member of N is public, or
  - m as a member of N is private, and R occurs in a member or friend of class N, or
  - m as a member of N is protected, and R occurs in a member or friend of class N, or in a member or friend of a class P derived from N, where m as a member of P is public, private, or protected, or
  - there exists a base class B of N that is accessible at R, and m is accessible at R when named in class B.

[Example:
class B;
class A {
  private:
    int i;
    friend void f(B*);
};
class B : public A { };
void f(B* p) {
  p->i = 1;       // OK: B* can be implicitly converted to A*,
                  //     and f has access to i in A
}
— end example]

- 6 If a class member access operator, including an implicit “this->”, is used to access a non-static data member or non-static member function, the reference is ill-formed if the left operand (considered as a pointer in the “.” operator case) cannot be implicitly converted to a pointer to the naming class of the right operand.
[Note: This requirement is in addition to the requirement that the member be accessible as named. — end note]

## § 11.2

## 11.3 Friends

1 A friend of a class is a function or class that is given permission to use the private and protected member names from the class. A class specifies its friends, if any, by way of friend declarations. Such declarations give special access rights to the friends, but they do not make the nominated members members of the befriending class. [Example: the following example illustrates the differences between members and friends:

```
class X {
  int a;
  friend void friend_set(X*, int);
public:
    void member_set(int);
};

void friend_set(X* p, int i) { p->a = i; }
void X::member_set(int i) { a = i; }

void f() {
    X obj;
    friend_set(&obj, 10);
    obj.member_set(10);
}
```

— end example]

2 Declaring a class to be a friend implies that the names of private and protected members from the class granting friendship can be accessed in the base-specifiers and member declarations of the befriended class.
[Example:
class A {
  class B { };
  friend class X;
};
— end example]

```
struct X : A : B {        // OK: A::B accessible to friend
    A::B mx;              // OK: A::B accessible to member of friend
    class Y {             //
        A::B my;          // OK: A::B accessible to nested member of friend
    };
};
```

— end example ] [ Example:

```
class X {
    enum { a=100 };
    friend class Y;
};

class Y {
    int v(X::a);          // OK, Y is a friend of X
};

class Z {
    int v(X::a);          // error: X::a is private
};
```

— end example ]

A class shall not be defined in a friend declaration. [ Example:

```
class A {
    friend class B {};    // error: cannot define class in friend declaration
};
```

— end example ]

- 3 A friend declaration that does not declare a function shall have one of the following forms:
  - friend elaborated-type-specifier;
  - friend simple-type-specifier;
  - friend typename-specifier;

[Note: A friend declaration may be the declaration in a template-declaration (Clause 14, 14.5.4). — end note] If the type specifier in a friend declaration designates a (possibly cv-qualified) class type, that class is declared as a friend; otherwise, the friend declaration is ignored. [ Example:

```
class C;
typedef C Ct;

class X1 {
    friend C;             // OK: class C is a friend
};

class X2 {
    friend Ct;            // OK: class C is a friend
    friend D;             // error: no type-name D in scope
    friend class D;       // OK: elaborated-type-specifier declares new class
};

template <typename T> class R {
    friend T;
};
```

};
R<> rc; // class C is a friend of R<>
R<int> Ri; // OK: "friend int;" is ignored
— end example ]

- 4 A function first declared in a friend declaration has external linkage (3.5). Otherwise, the function retains its previous linkage (7.1.1).

- 5 When a friend declaration refers to an overloaded name or operator, only the function specified by the parameter types becomes a friend. A member function of class X can be a friend of a class Y. [ Example:
```cpp
class Y {
    friend char* X::foo(int);
    friend X::X(char); // constructors can be friends
    friend X::~X(); // destructors can be friends
};
```
— end example ]

- 6 A function can be defined in a friend declaration of a class if and only if the class is a non-local class (9.8), the function name is unqualified, and the function has namespace scope. [ Example:
```cpp
class M {
    friend void f() { } // definition of global f, a friend of M,
                        // not the definition of a member function
};
```
— end example ]

- 7 Such a function is implicitly inline. A friend function defined in a class is in the (lexical) scope of the class in which it is defined. A friend function defined outside the class is not (3.4.1).

- 8 No storage-class-specifier shall appear in the decl-specifier-seq of a friend declaration.

- 9 A name nominated by a friend declaration shall be accessible in the scope of the class containing the friend declaration. The meaning of the friend declaration is the same whether the friend declaration appears in the private, protected or public (9.2) portion of the class member-specification.

- 10 Friendship is neither inherited nor transitive. [ Example:
```cpp
class A {
    friend class B;
    int a;
};
class B {
    friend class C;
};
class C {
    void f(A* p) { // error: C is not a friend of A
        p->a++; // despite being a friend of a friend
    }
};
```

```
class D : public B {
void f(A* p) {
p->a++; // error: D is not a friend of A
// despite being derived from a friend
}
};
— end example]

- 11 If a friend declaration appears in a local class (9.8) and the name specified is an unqualified name, a prior declaration is looked up without considering scopes that are outside the innermost enclosing non-class scope. For a friend function declaration, if there is no prior declaration, the program is ill-formed. For a friend class declaration, if there is no prior declaration, the class that is specified belongs to the innermost enclosing non-class scope, but if it is subsequently referenced, its name is not found by name lookup until a matching declaration is provided in the innermost enclosing nonclass scope. [ Example:

```
class X;
void a();
void f() {
class Y;
extern void b();
class A {
friend class X; // OK, but X is a local class, not ::X
friend class Y; // OK
friend class Z; // OK, introduces local class Z
friend void a(); // error; ::a is not considered
friend void b(); // OK
friend void c(); // error
};
X xp; // OK, but ::X is found
Z *zp; // error, no Z is found
}
— end example]

## 11.4 Protected member access [class.protected]

- 1 An additional access check beyond those described earlier in Clause 11 is applied when a non-static data member or non-static member function is a protected member of its naming class (11.2)115. As described earlier, access to a protected member is granted because the reference occurs in a friend or member of some class C. If the access is to form a pointer to member (5.3.1), the nested-name-specifier shall denote C or a class derived from C. All other accesses involve a (possibly implicit) object expression (5.2.5). In this case, the class of the object expression shall be C or a class derived from C. [ Example:

```
class B {
protected:
int i;
static int j;
};
class D1 : public B {
};
class D2 : public B {
```

115) This additional check does not apply to other members, e.g., static data members or enumerator member constants.
