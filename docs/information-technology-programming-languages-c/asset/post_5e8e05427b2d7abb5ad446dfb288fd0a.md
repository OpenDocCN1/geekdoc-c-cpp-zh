
If a class member access operator, including an implicit “this->”, is used to access a non-static data member or non-static member function, the reference is ill-formed if the left operand (considered as a pointer in the “.” operator case) cannot be implicitly converted to a pointer to the naming class of the right operand. [Note: This requirement is in addition to the requirement that the member be accessible as named. — end note]

## 14.3 Friends

A friend of a class is a function or class that is given permission to use the private and protected member names from the class. A class specifies its friends, if any, by way of friend declarations. Such declarations give special access rights to the friends, but they do not make the nominated friends members of the befriending class. [Example: The following example illustrates the differences between members and friends:

```
class X {
  int x;
  friend void friend_set(X*, int);
public:
  void member_set(int);
};

void friend_set(X* p, int i) { p->x = i; }
void X::member_set(int i) { x = i; }

void f() {
  X obj;
  friend_set(&obj, 10);
  obj.member_set(10);
}
— end example]
```

Declaring a class to be a friend implies that the names of private and protected members from the class granting friendship can be accessed in the base-specifiers and member declarations of the befriended class. [Example:

```
class A {
  class B { };
  friend class X;
};

struct X : A::B {        // OK: A::B accessible to friend
  A::B mx;               // OK: A::B accessible to member of friend
  class Y {
    A::B my;             // OK: A::B accessible to nested member of friend
  };
};
— end example ]
```

[Example:
class X {
  enum { a=100 };
  friend class Y;
};

class Y {
  int v[X::a];           // OK, Y is a friend of X
};

class Z {
    int v[X::a];        // error: X::a is private
};
— end example]

A class shall not be defined in a friend declaration. [ Example:

```
class A {
    friend class B { };     // error: cannot define class in friend declaration
};
```

— end example]

3 A friend declaration that does not declare a function shall have one of the following forms:
- friend elaborated-type-specifier ;
- friend simple-type-specifier ;
- friend typename-specifier ;

[ Note: A friend declaration may be the declaration in a template-declaration (Clause 17, 17.5.4). — end note ] If the type specifier in a friend declaration designates a (possibly cv-qualified) class type, that class is declared as a friend; otherwise, the friend declaration is ignored. [ Example:

```
class C;
typedef C Ct;
```

```
class X1 {
    friend C;             // OK: class C is a friend
};
```

```
class X2 {
    friend Ct;            // OK: class C is a friend
    friend D;             // error: no type-name D in scope
    friend class D;       // OK: elaborated-type-specifier declares new class
};
```

```
template <typename T> class R {
    friend T;
};
```

```
R<> cR;                  // class C is a friend of R<>
R<int> Ri;              // OK: "friend int;" is ignored
```

— end example]

4 A function first declared in a friend declaration has the linkage of the namespace of which it is a member (6.5). Otherwise, the function retains its previous linkage (10.1.1).

5 When a friend declaration refers to an overloaded name or operator, only the function specified by the parameter types becomes a friend. A member function of a class X can be a friend of a class Y. [ Example:

```
class Y {
    friend char* X::foo(int);
    friend X::X(char);    // constructors can be friends
    friend X::~X();       // destructors can be friends
};
```

— end example]

6 A function can be defined in a friend declaration of a class if and only if the class is a non-local class (12.4), the function name is unqualified, and the function has namespace scope. [ Example:

```
class M {
    friend void f() { }    // definition of global f, a friend of M.
};                         // not the definition of a member function
— end example —
```

7 Such a function is implicitly an inline function (10.1.6). A friend function defined in a class is in the (lexical) scope of the class in which it is defined. A friend function defined outside the class is not (6.4.1).

8 No storage-class-specifier shall appear in the decl-specifier-seq of a friend declaration.

9 A name nominated by a friend declaration shall be accessible in the scope of the class containing the friend declaration. The meaning of the friend declaration is the same whether the friend declaration appears in the private, protected or public (12.2) portion of the class member-specification.

10 Friendship is neither inherited nor transitive. [Example:

```
class A {
    friend class B;
    int a;
};

class B {
    friend class C;
};

class C {
    void f(A* p) {
        p->a++;    // error: C is not a friend of A despite being a friend of a friend
    }
};

class D : public B {
    void f(A* p) {
        p->a++;    // error: D is not a friend of A despite being derived from a friend
    }
};
— end example —
```

11 If a friend declaration appears in a local class (12.4) and the name specified is an unqualified name, a prior declaration is looked up without considering scopes that are outside the innermost enclosing non-class scope. For a friend function declaration, if there is no prior declaration, the program is ill-formed. For a friend class declaration, if there is no prior declaration, the class that is specified belongs to the innermost enclosing non-class scope, but if it is subsequently referenced, its name is not found by name lookup until a matching declaration is provided in the innermost enclosing non-class scope. [Example:

```
class X;
void f();

class Y {
    extern void b();
    class A {
        friend class X;    // OK, but X is a local class, not ::X
        friend class Y;    // OK
        friend class Z;    // OK, introduces local class Z
        friend void a();   // error: ::a is not considered
        friend void b();   // OK
    };
};

friend void c0(); // error
};
X* px; // OK, but ::X is found
Z* pz; // error, no Z is found
}
— end example]
```

## 14.4 Protected member access [class.protected]

1 An additional access check beyond those described earlier in Clause 14 is applied when a non-static data member or non-static member function is a protected member of its naming class (14.2).115 As described earlier, access to a protected member is granted because the reference occurs in a friend or member of some class C. If the access is to form a pointer to member (8.3.1), the nested-name-specifier shall denote C or a class derived from C. All other accesses involve a (possibly implicit) object expression (8.2.5). In this case, the class of the object expression shall be C or a class derived from C. [Example:

```
class B {
protected:
int i;
static int j;
};
```

```
class D1 : public B {
};
```

```
class D2 : public B {
friend void fr(B*,D1*,D2*);
void mem(B*,D1*);
};
```

```
void fr(B* pb, D1* p1, D2* p2) {
pb->i = 1; // ill-formed
p1->i = 2; // ill-formed
p2->i = 3; // OK (access through a D2)
p2->B::i = 4; // OK (access through a D2, even though naming class is B)
int B::* pmi_B = &B::i; // ill-formed
int B::* pmi_B = &D2::i; // OK (type of &D2::i is int B::*)
B::j = 5; // ill-formed (not a friend of naming class B)
D2::j = 6; // OK (because refers to static member)
}
```

```
void D2::mem(B* pb, D1* p1) {
pb->i = 1; // ill-formed
p1->i = 2; // ill-formed
i = 3; // OK (access through this)
B::i = 4; // OK (access through this, qualification ignored)
int B::* pmi_B = &B::i; // ill-formed
int B::* pmi_B = &D2::i; // OK
j = 5; // OK (because j refers to static member)
D2::j = 6; // OK (because B::j refers to static member)
}
```

```
void g(B* pb, D1* p1, D2* p2) {
pb->i = 1; // ill-formed
}
```

115) This additional check does not apply to other members, e.g., static data members or enumerator member constants.
