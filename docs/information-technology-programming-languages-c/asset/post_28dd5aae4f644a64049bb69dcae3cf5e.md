
9 Otherwise, if the parameter type is not a class:

- (9.1) — if the initializer list has one element that is not itself an initializer list, the implicit conversion sequence is the one required to convert the element to the parameter type; [Example:

```cpp
void f(int);
f( {'a'} );        // OK: same conversion as char to int
f( {1.0} );        // error: narrowing
```

— end example]

- (9.2) — if the initializer list has no elements, the implicit conversion sequence is the identity conversion. [Example:

```cpp
void f(int);
f( {} );           // OK: identity conversion
```

— end example]

10 In all cases other than those enumerated above, no conversion is possible.

## 16.3.3.2 Ranking implicit conversion sequences [over.ics.rank]

1 This subclause defines a partial ordering of implicit conversion sequences based on the relationships better conversion sequence and better conversion. If an implicit conversion sequence S1 is defined by these rules to be a better conversion sequence than S2, then it is also the case that S2 is a worse conversion sequence than S1. If conversion sequence S1 is neither better than nor worse than conversion sequence S2, S1 and S2 are said to be indistinguishable conversion sequences.

2 When comparing the basic forms of implicit conversion sequences (as defined in 16.3.3.1)

- (2.1) — a standard conversion sequence (16.3.3.1.1) is a better conversion sequence than a user-defined conversion sequence or an ellipsis conversion sequence, and
- (2.2) — a user-defined conversion sequence (16.3.3.1.2) is a better conversion sequence than an ellipsis conversion sequence (16.3.3.1.3).

3 Two implicit conversion sequences of the same form are indistinguishable conversion sequences unless one of the following rules applies:

- (3.1) — List-initialization sequence L1 is a better conversion sequence than list-initialization sequence L2 if
  - (3.1.1) — L1 converts to std::initializer_list<X> for some X and L2 does not, or, if not that,
  - (3.1.2) — L1 converts to type “array of N1 T”, L2 converts to type “array of N2 T”, and N1 is smaller than N2, even if one of the other rules in this paragraph would otherwise apply. [Example:

```cpp
void f(int);
void f1(std::initializer_list<long>);      // #1
void f1();                                   // #2
void g1() { f1({42}); }                      // chooses #2

void f2(std::pair<const char*, const char*>); // #3
void f2(std::initializer_list<std::string>);  // #4
void g2() { f2({"foo","bar"}); }              // chooses #4
```

— end example]

- (3.2) — Standard conversion sequence S1 is a better conversion sequence than standard conversion sequence S2 if
  - (3.2.1) — S1 is a proper subsequence of S2 (comparing the conversion sequences in the canonical form defined by 16.3.3.1.1, excluding any Lvalue Transformation; the identity conversion sequence is considered to be a subsequence of any non-identity conversion sequence) or, if not that,
  - (3.2.2) — the rank of S1 is better than the rank of S2, or S1 and S2 have the same rank and are distinguishable by the rules in the paragraph below, or, if not that,
  - (3.2.3) — S1 and S2 are reference bindings (11.6.3) and neither refers to an implicit object parameter of a non-static member function declared without a ref-qualifier, and S1 binds an rvalue reference to an lvalue and S2 binds an lvalue reference [Example:

```cpp
int i;
int f1();
int& f2();
int g(const int&);
int g(const int&&);
int j = g(i);        // calls g(const int&)
int k = g(f1());     // calls g(const int&&)
int l = g(f2());     // calls g(const int&&)
struct A {
  A& operator<<(int);
  void p() &;
  void p() &&;
};
A& operator<<(A&&, char);
A() << 1;            // calls A::operator<<(int)
A() << 'c';          // calls operator<<(A&&, char)
A a;
a << 1;              // calls A::operator<<(int)
a << 'c';            // calls A::operator<<(int)
A().p();             // calls A::p&&
a.p();               // calls A::p&
```

— end example] or, if not that,
  - (3.2.4) — S1 and S2 are reference bindings (11.6.3) and S1 binds an lvalue reference to a function lvalue and S2 binds an rvalue reference to a function lvalue [Example:

```cpp
int f(void(&)());       // #1
int f(void(&&)());      // #2
void g();
int i1 = f(g);          // calls #1
```

— end example] or, if not that,
  - (3.2.5) — S1 and S2 differ only in their qualification conversion and yield similar types T1 and T2 (7.5), respectively, and the cv-qualification signature of type T1 is a proper subset of the cv-qualification signature of type T2 [Example:

```cpp
int f(const volatile int *);
int f(const int *);
int i;
int j = f(&i);          // calls f(const int*)
```

— end example] or, if not that,
  - (3.2.6) — S1 and S2 are reference bindings (11.6.3), and the types to which the references refer are the same type except for top-level cv-qualifiers, and the type to which the reference initialized by S2 refers is more cv-qualified than the type to which the reference initialized by S1 refers. [Example:

```cpp
int g(int);
int i;
int j = f(i); // calls f(int &)
int k = g(i); // ambiguous
struct X {
void f() const;
void f();
};
void g(const X& a, X b) {
a.f(); // calls X::f() const
b.f(); // calls X::f()
}
```

— end example]

- (3.3) — User-defined conversion sequence U1 is a better conversion sequence than another user-defined conversion sequence U2 if they contain the same user-defined conversion function or constructor or they initialize the same class in an aggregate initialization and in either case the second standard conversion sequence of U1 is better than the second standard conversion sequence of U2. [Example:

```cpp
struct A {
operator short();
};
int f(int);
int f(float);
int i = f(a); // calls f(int), because short -> int is
// better than short -> float.
```

— end example]

4 Standard conversion sequences are ordered by their ranks: an Exact Match is a better conversion than a Promotion, which is a better conversion than a Conversion. Two conversion sequences with the same rank are indistinguishable unless one of the following rules applies:

- (4.1) — A conversion that does not convert a pointer, a pointer to member, or std::nullptr_t to bool is better than one that does.
- (4.2) — A conversion that promotes an enumeration whose underlying type is fixed to its underlying type is better than one that promotes to the promoted underlying type, if the two are different.
- (4.3) — If class B is derived directly or indirectly from class A, conversion of B* to A* is better than conversion of B* to void*, and conversion of A* to void* is better than conversion of B* to void*.
- (4.4) — If class B is derived directly or indirectly from class A and class C is derived directly or indirectly from B,
  - (4.4.1) — conversion of C* to B* is better than conversion of C* to A*, [Example:

```cpp
struct A {};
struct B : public A {};
struct C : public B {};
C* pc;
int f(A*);
int f(B*);
int i = f(pc); // calls f(B*)
```

— end example]
  - (4.4.2) — binding of an expression of type C to a reference to type B is better than binding an expression of type C to a reference to type A,
  - (4.4.3) — conversion of A::* to B::* is better than conversion of A::* to C::*,
  - (4.4.4) — conversion of C to B is better than conversion of C to A,
  - (4.4.5) — conversion of B* to A* is better than conversion of C* to A*,
  - (4.4.6) — binding of an expression of type B to a reference to type A is better than binding an expression of type C to a reference to type A,
  - (4.4.7) — conversion of B::* to C::* is better than conversion of A::* to C::*, and
  - (4.4.8) — conversion of B to A is better than conversion of C to A.

[Note: Compared to conversion sequences will have different source types only in the context of comparing the second standard conversion sequence of an initialization by user-defined conversion (see 16.3.3); in all other contexts, the source types will be the same and the target types will be different. — end note]

## 16.4 Address of overloaded function [over.over]

1 A use of an overloaded function name without arguments is resolved in certain contexts to a function, a pointer to function or a pointer to member function for a specific function from the overload set. A function template name is considered to name a set of overloaded functions in such contexts. A function with type F is selected for the function type FT of the target type required in the context if F (after possibly applying function pointer conversion (7.13)) is identical to FT. [Note: That is, the class of which the function is a member is ignored when matching a pointer-to-member-function type. — end note] The target can be

- (1.1) — an object or reference being initialized (11.6, 11.6.3, 11.6.4),
- (1.2) — the left side of an assignment (8.18),
- (1.3) — a parameter of a function (8.2.2),
- (1.4) — a parameter of a user-defined operator (16.5),
- (1.5) — the return value of a function, operator function, or conversion (9.6.3),
- (1.6) — an explicit type conversion (8.2.3, 8.2.9, 8.4), or
- (1.7) — a non-type template-parameter (17.3.2).

The overloaded function name can be preceded by the & operator. An overloaded function name shall not be used without arguments in contexts other than those listed. [Note: Any redundant set of parentheses surrounding the overloaded function name is ignored (8.1). — end note]

2 If the name is a function template, template argument deduction is done (17.8.2.2), and if the argument deduction succeeds, the resulting template argument list is used to generate a single function template specialization, which is added to the set of overloaded functions considered. [Note: As described in 17.8.1, if deduction fails and the function template name is followed by an explicit template argument list, the template-id is then examined to see whether it identifies a single function template specialization. If it does, the template-id is considered to be an lvalue for that function template specialization. The target type is not used in that determination. — end note]

3 Non-member functions and static member functions match targets of function pointer type or reference to function type. Non-static member functions match targets of pointer to member function type. If a non-static member function is selected, the reference to the overloaded function name is required to have the form of a pointer to member as described in 8.3.1.

4 If more than one function is selected, any function template specializations in the set are eliminated if the set also contains a function that is not a function template specialization, and any given function template specialization F1 is eliminated if the set contains a second function template specialization whose function template is more specialized than the function template of F1 according to the partial ordering rules of 17.5.6.2. After such eliminations, if any, there shall remain exactly one selected function.
