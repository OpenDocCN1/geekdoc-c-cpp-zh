
Standard conversion sequence S1 is a better conversion sequence than standard conversion sequence S2 if

- S1 is a proper subsequence of S2 (comparing the conversion sequences in the canonical form defined by 13.3.3.1.1, excluding any Lvalue Transformation; the identity conversion sequence is considered to be a subsequence of any non-identity conversion sequence) or, if not that,
- the rank of S1 is better than the rank of S2, or S1 and S2 have the same rank and are distinguishable by the rules in the paragraph below, or, if not that,
- S1 and S2 differ only in their qualification conversion and yield similar types T1 and T2 (4.4), respectively, and the cv-qualification signature of type T1 is a proper subset of the cv-qualification signature of type T2. [Example:

```
int f(const int *);
int f(int *);
int i;
int j = f(&i); // calls f(int*)
```

— end example] or, if not that,
- S1 and S2 are reference bindings (8.5.3) and neither refers to an implicit object parameter of a non-static member function declared without a ref-qualifier, and S1 binds an rvalue reference to an rvalue and S2 binds an lvalue reference. [Example:

```
int i;
int f1();
int&& f2();
int g(const int&);
int g(const int&&);
int j = g(i); // calls g(const int&)
int k = g(f1()); // calls g(const int&&)
int l = g(f2()); // calls g(const int&&)

struct A {
A& operator<<(int);
void p() &;
void p() &&;
};

A& operator<<(A&&, char);
A() << 1; // calls A::operator<<(int)
A() << 'c'; // calls operator<<(A&&, char)
A a;
a << 1; // calls A::operator<<(int)
a << 'c'; // calls A::operator<<(int)
A().p(); // calls A::p()&
a.p(); // calls A::p()&
```

— end example] or, if not that,
- S1 and S2 are reference bindings (8.5.3) and S1 binds an lvalue reference to a function lvalue and S2 binds an rvalue reference to a function lvalue. [Example:

```
template<class T> int f(T&);
template<class T> int f(T&&);
void g();

int i1 = f(g);				// calls f(T&)
```

— end example]
- S1 and S2 are reference bindings (8.5.3), and the types to which the references refer are the same type except for top-level cv-qualifiers, and the type to which the reference initialized by S2 refers is more cv-qualified than the type to which the reference initialized by S1 refers. [Example:

```
int f(const int &);
int f(int &);
int g(const int &);
int g(int);

int i;
int j = f(i);		// calls f(int &)
int k = g(i);		// ambiguous

struct X {
    void f() const;
    void f();
};

void g(const X& a, X b) {
    a.f();		// calls X::f() const
    b.f();		// calls X::f()
}
```

— end example]
- User-defined conversion sequence U1 is a better conversion sequence than another user-defined conversion sequence U2 if they contain the same user-defined conversion function or constructor or aggregate initialization sequence and the second standard conversion sequence of U1 is better than the second standard conversion sequence of U2. [Example:

```
struct A {
    operator short();
} a;
int f(int);
int f(float);
int i = f(a);		// calls f(int), because short -> int is
				// better than short -> float.
```

— end example]
- List-initialization sequence L1 is a better conversion sequence than list-initialization sequence L2 if L1 converts to std::initializer_list<X> for some X and L2 does not.

Standard conversion sequences are ordered by their ranks: an Exact Match is a better conversion than a Promotion, which is a better conversion than a Conversion. Two conversion sequences with the same rank are indistinguishable unless one of the following rules applies:

- A conversion that does not convert a pointer, a pointer to member, or std::nullptr_t to bool is better than one that does.
- If class B is derived directly or indirectly from class A, conversion of B* to A* is better than conversion of B* to void*, and conversion of A* to void* is better than conversion of B* to void*.
- If class B is derived directly or indirectly from class A and class C is derived directly or indirectly from B,

§ 13.3.3.2

  - conversion of C* to B* is better than conversion of C* to A*, [Example:

```
struct A {
struct B : public A {};
struct C : public B {};
C *pc;
int f(A *);
int f(B *);
int i = f(pc); // calls f(B*)
```
— end example]
  - binding of an expression of type C to a reference of type B& is better than binding an expression of type C to a reference of type A&,
  - conversion of A::* to B::* is better than conversion of A::* to C::*,
  - conversion of C to B is better than conversion of C to A,
  - conversion of B* to A* is better than conversion of C* to A*,
  - binding of an expression of type B to a reference of type A& is better than binding an expression of type C to a reference of type A&,
  - conversion of B::* to C::* is better than conversion of A::* to C::*, and
  - conversion of B to A is better than conversion of C to A.

[ Note: Compared to conversion sequences will have different source types only in the context of comparing the second standard conversion sequence of an initialization by user-defined conversion (see 13.3.3); in all other contexts, the source types will be the same and the target types will be different. — end note ]

## 13.4 Address of overloaded function [over.over]

1 A use of an overloaded function name without arguments is resolved to a function, a pointer to function or a pointer to member function for a specific function from the overload set. A function template name is considered to name a set of overloaded functions in such contexts. The function selected is the one whose type is identical to the function type of the target type required in the context. [ Note: That is, the class of which the function is a member is ignored when matching a pointer-to-member-function type. — end note ] The target can be

- an object or reference being initialized (8.5, 8.5.3),
- the left side of an assignment (5.17),
- a parameter of a function (5.22),
- a parameter of a user-defined operator (13.5),
- the return value of a function, operator function, or conversion (6.6.3),
- an explicit type conversion (5.2.3, 5.2.9, 5.4), or
- a non-type template-parameter (14.3.2).

The overloaded function name can be preceded by the & operator. An overloaded function name shall not be used without arguments in contexts other than those listed. [ Note: Any redundant set of parentheses surrounding the overloaded function name is ignored (5.1). — end note ]

2 If the name is a function template, template argument deduction is done (14.8.2.2), and if the argument deduction succeeds, the resulting template argument list is used to generate a single function template specialization, which is added to the set of overloaded functions considered. [Note: As described in 14.8.1, if deduction fails and the function template name is followed by an explicit template argument list, the template-id is then examined to see whether it identifies a single function template specialization. If it does, the template-id is considered to be an lvalue for that function template specialization. The target type is not used in that determination. — end note]

3 Non-member functions and static member functions match targets of type “pointer-to-function” or “reference-to-function.” Nonstatic member functions match targets of type “pointer-to-member-function.” If a non-static member function is selected, the reference to the overloaded function name is required to have the form of a pointer to member as described in 5.3.1.

4 If more than one function is selected, any function template specializations in the set are eliminated if the set also contains a non-template function, and any given function template specialization F1 is eliminated if the set contains a second function template specialization whose function template is more specialized than the function template of F1 according to the partial ordering rules of 14.5.6.2. After such eliminations, if any, there shall remain exactly one selected function.

5 [Example:

```
int f(double);
int f(int);
int (*pfd)(double) = &f; // selects f(double)
int (*pfi)(int) = &f; // selects f(int)
int (*pfe)(...) = &f; // error: type mismatch
int (&rfi)(int) = f; // selects f(int)
int (&rfd)(double) = f; // selects f(double)
void g() {
int (*f)(int*) = f; // cast expression as selector
}
```

The initialization of pfe is ill-formed because no f() with type int (...) has been declared, and not because of any ambiguity. For another example,

```
struct X {
int f();
static int f(long);
};
int (X::*p1)(int) = &X::f; // OK
int (*p2)(int) = &X::f; // error: mismatch
int (*p3)(long) = &X::f; // OK
int (X::*p4)(long) = &X::f; // error: mismatch
int (X::*p5)(int) = &X::f; // error: wrong syntax for
// pointer to member
int (*p6)(long) = &X::f; // OK
```

— end example]

6 [Note: If f() and g() are both overloaded functions, the cross product of possibilities must be considered to resolve f(&g), or the equivalent expression f(g). — end note]

7 [Note: There are no standard conversions (Clause 4) of one pointer-to-function type into another. In particular, even if B is a public base of D, we have

§ 13.4
