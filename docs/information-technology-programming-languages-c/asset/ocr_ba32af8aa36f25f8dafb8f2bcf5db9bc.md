```
struct B : A { using A::A; };

struct C1 : B { using B::B; };
struct C2 : B { using B::B; };

struct D1 : C1, C2 {
    using C1::C1;
    using C2::C2;
};

struct V1 : virtual B { using B::B; };
struct V2 : virtual B { using B::B; };
```

```
struct D2 : V1, V2 {
    using V1::V1;
    using V2::V2;
};
```

```
D1 d1(0);     // ill-formed: ambiguous
D2 d2(0);     // OK: initializes virtual B base class, which initializes the A base class
              // then initializes the V1 and V2 base classes as if by a defaulted default constructor
```

```
struct M { M(); M(int); };
struct N : M { using M::M; };
struct O : M { };
struct P : N, O { using N::N; using O::O; };
P p(0);       // OK: use M(O) to initialize N's base class,
              // use M() to initialize O's base class
```

— end example ]

3 When an object is initialized by an inherited constructor, initialization of the object is complete when the initialization of all subobjects is complete.

# 15.7 Construction and destruction [class.cdtor]

1 For an object with a non-trivial constructor, referring to any non-static member or base class of the object before the constructor begins execution results in undefined behavior. For an object with a non-trivial destructor, referring to any non-static member or base class of the object after the destructor finishes execution results in undefined behavior. [Example:

```
struct X { int i; };
struct Y { Y() {} };
struct A { int i; };          // non-trivial
struct B : public A { int j; Y y; }; // non-trivial
```

```
extern B bobj;
B* pb = &bobj;        // OK
int* p1 = &bobj.a;    // undefined, refers to base class member
int* p2 = &bobj.y.j;  // undefined, refers to member's member

A* pa = &bobj;        // undefined, upcast to a base class type
B bobj;               // definition of bobj

extern X xobj;
int* p3 = &xobj.i;    // OK, X is a trivial class
X xobj;
```