
lookup (8.3.5) continues. If the result of the lookup is ambiguous or inaccessible, or if the lookup selects a placement deallocation function, the program is ill-formed.

5 Any deallocation function for a class X is a static member (even if not explicitly declared static). [ Example:

```cpp
class X {
  void operator delete(void*);
  void operator delete[](void*, std::size_t);
};
```

```cpp
class Y {
  void operator delete(void*, std::size_t);
  void operator delete[](void*);
};
```

— end example ]

6 Since member allocation and deallocation functions are static they cannot be virtual. [ Note: However, when the cast-expression of a delete-expression refers to an object of class type, because the deallocation function actually called is looked up in the scope of the class that is the dynamic type of the object, if the destructor is virtual, the effect is the same. For example,

```cpp
struct B {
  virtual ~B();
  void operator delete(void*, std::size_t);
};
```

```cpp
struct D : B {
  void operator delete(void*);
};
```

```cpp
void f() {
  B* bp = new D;
  delete bp; // 1: uses D::operator delete(void*)
}
```

Here, storage for the non-array object of class D is deallocated by D::operator delete(), due to the virtual destructor. — end note ] [ Note: Virtual destructors have no effect on the deallocation function actually called when the cast-expression of a delete-expression refers to an array of objects of class type. For example,

```cpp
struct B {
  virtual ~B();
  void operator delete[](void*, std::size_t);
};
```

```cpp
struct D : B {
  void operator delete[](void*, std::size_t);
};
```

```cpp
void f(int i) {
  D* dp = new D[i];
  delete [] dp; // uses D::operator delete[](void*, std::size_t)
  B* bp = new D[i];
  delete[] bp; // undefined behavior
}
```

— end note ]

7 Access to the deallocation function is checked statically. Hence, even though a different one might actually be executed, the statically visible deallocation function is required to be accessible. [Example: For the call on line 1 above, if B::operator delete() had been private, the delete expression would have been ill-formed. — end example]

8 [Note: If a deallocation function has no explicit *noexcept-specifier*, it has a non-throwing exception specification (18.4). — end note]

## 15.6 Initialization [class.init]

1 When no initializer is specified for an object of (possibly cv-qualified) class type (or array thereof), or the initializer has the form (), the object is initialized as specified in 11.6.

2 An object of class type (or array thereof) can be explicitly initialized; see 15.6.1 and 15.6.2.

3 When an array of class objects is initialized (either explicitly or implicitly) and the elements are initialized by constructor, the constructor shall be called for each element of the array, following the subscript order; see 11.3.4. [Note: Destructors for the array elements are called in reverse order of their construction. — end note]

### 15.6.1 Explicit initialization [class.expl.init]

1 An object of class type can be initialized with a parenthesized *expression-list*, where the *expression-list* is construed as an argument list for a constructor that is called to initialize the object. Alternatively, a single *assignment-expression* can be specified as an *initializer* using the = form of initialization. Either direct-initialization semantics or copy-initialization semantics apply; see 11.6. [Example:

```cpp
struct complex {
complex();
complex(double,double);
complex(double,double);
};

complex sqrt(complex,complex);

complex a(1); // initialize by a call of complex(double)
complex b = a; // initialize by a copy of a
complex c = complex(1,2); // construct complex(1,2) using complex(double,double),
// copy/move it into c
complex d = sqrt(b,c); // call sqrt(complex,complex) and copy/move the result into d
complex e; // initialize by a call of complex()
complex f = 3; // construct complex(3) using complex(double), copy/move it into f
complex g = { 1, 2 }; // initialize by a call of complex(double, double)
```
— end example ]
[Note: Overloading of the assignment operator (16.5.3) has no effect on initialization. — end note]

2 An object of class type can also be initialized by a *braced-init-list*. List-initialization semantics apply; see 11.6 and 11.6.4. [Example:

```cpp
complex v[6] = { 1, complex(1,2), complex(), 2 };
```
Here, *complex::complex(double)* is called for the initialization of v[0] and v[3], *complex::complex(double, double)* is called for the initialization of v[1], *complex::complex()* is called for the initialization of v[2], v[4] and v[5]. For another example,
```cpp
struct X {
int i;
float f;
complex c;
} x = { 99, 88.8, 77.7 };
```

Here, x.i is initialized with 99, x.f is initialized with 88.8, and complex::complex(double) is called for the initialization of x.c. — end example] [Note: Braces can be elided in the initializer-list for any aggregate, even if the aggregate has members of a class type with user-defined type conversions; see 11.6.1. — end note]

3 [Note: If T is a class type with no default constructor, any declaration of an object of type T (or array thereof) is ill-formed if no initializer is explicitly specified (see 15.6 and 11.6). — end note]

4 [Note: The order in which objects with static or thread storage duration are initialized is described in 6.6.3 and 9.7. — end note]

### 15.6.2 Initializing bases and members [class.base.init]

1 In the definition of a constructor for a class, initializers for direct and virtual base class subobjects and non-static data members can be specified by a ctor-initializer, which has the form

```
ctor-initializer:
    : mem-initializer-list
mem-initializer-list:
    mem-initializer ...opt
    mem-initializer-list , mem-initializer ...opt
mem-initializer:
    mem-initializer-id ( expression-listopt )
    mem-initializer-id braced-init-list
mem-initializer-id:
    class-or-decltype
    identifier
```

2 In a mem-initializer-id an initial unqualified identifier is looked up in the scope of the constructor's class and, if not found in that scope, it is looked up in the scope containing the constructor's definition. [Note: If the constructor's class contains a member with the same name as a direct or virtual base class of the class, a mem-initializer-id naming the member or base class and composed of a single identifier refers to the class member. A mem-initializer-id for the hidden base class may be specified using a qualified name. — end note] Unless the mem-initializer-id names the constructor's class, a non-static data member of the constructor's class, or a direct or virtual base of that class, the mem-initializer is ill-formed.

3 A mem-initializer-list can initialize a base class using any class-or-decltype that denotes that base class type. [Example:

```
struct A { int i; };
typedef A global_A;
struct B { };
struct C : public A, public B { C(); };
C::C(): global_A() { // mem-initializer for base A
```

4 A mem-initializer-id is ambiguous because it designates both a direct non-virtual base class and an inherited virtual base class; the mem-initializer is ill-formed. [Example:

```
struct A { A(); };
struct B: public virtual A { };
struct C: public A, public B { C(); };
C::C(): A() { // ill-formed: which A?
```

5 A ctor-initializer may initialize a variant member of the constructor's class. If a ctor-initializer specifies more than one mem-initializer for the same member or for the same base class, the ctor-initializer is ill-formed.

6 A mem-initializer-list can delegate to another constructor of the constructor's class using any class-or-decltype that denotes the constructor's class itself. If a mem-initializer-id designates the constructor's class, it shall be the only mem-initializer; the constructor is a delegating constructor, and the constructor selected by the mem-initializer is the target constructor. The target constructor is selected by overload resolution. Once the target constructor returns, the body of the delegating constructor is executed. If a constructor delegates to itself directly or indirectly, the program is ill-formed, no diagnostic required. [Example:

```
struct C {
  C(int) { }        // #1: non-delegating constructor
  C() : C(42) { }   // #2: delegates to #1
  C(char c) : C(42.0) { } // #3: ill-formed due to recursion with #1
  C(double d) : C('a') { } // #4: ill-formed due to recursion with #3
};
```
— end example]

7 The expression-list or braced-init-list in a mem-initializer is used to initialize the designated subobject (or, in the case of a delegating constructor, the complete class object) according to the initialization rules of 11.6 for direct-initialization. [Example:

```
struct B1 { B1(int); /* ... */ };
struct B2 { B2(int); /* ... */ };
struct D : B1, B2 {
  D(int);
  B1 b;
  const int c;
};
D::D(int a) : B2(a+1), B1(a+2), c(a+3), b(a+4) { /* ... */ }
D d(10);
```
— end example] [Note: The initialization performed by each mem-initializer constitutes a full-expression (4.6). Any expression in a mem-initializer is evaluated as part of the full-expression that performs the initialization. — end note] A mem-initializer where the mem-initializer-id denotes a virtual base class is ignored during execution of a constructor of any class that is not the most derived class.

8 A temporary expression bound to a reference member in a mem-initializer is ill-formed. [Example:

```
struct A {
  A() : v(42) { } // error
  const int& v;
};
```
— end example]

9 In a non-delegating constructor, if a given potentially constructed subobject is not designated by a mem-initializer-id (including the case where there is no mem-initializer-list because the constructor has no ctor-initializer), then

- (9.1) — if the entity is a non-static data member that has a default member initializer (12.2) and either
  - (9.1.1) — the constructor's class is a union (12.3), and no other variant member of that union is designated by a mem-initializer-id or
  - (9.1.2) — the constructor's class is not a union, and, if the entity is a member of an anonymous union, no other member of that union is designated by a mem-initializer-id,
- (9.2) — otherwise, if the entity is an anonymous union or a variant member (12.3.1), no initialization is performed;
