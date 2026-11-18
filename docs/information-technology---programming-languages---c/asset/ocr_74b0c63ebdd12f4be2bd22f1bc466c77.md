```
int i1 = f(g);				// calls f(T&)
```

— end example]

+   S1 and S2 are reference bindings (8.5.3), and the types to which the references refer are the same type except for top-level cv-qualifiers, and the type to which the reference initialized by S2 refers is more cv-qualified than the type to which the reference initialized by S1 refers. [Example:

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

+   User-defined conversion sequence U1 is a better conversion sequence than another user-defined conversion sequence U2 if they contain the same user-defined conversion function or constructor or aggregate initialization sequence and the second standard conversion sequence of U1 is better than the second standard conversion sequence of U2. [Example:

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

+   List-initialization sequence L1 is a better conversion sequence than list-initialization sequence L2 if L1 converts to std::initializer_list<X> for some X and L2 does not.

Standard conversion sequences are ordered by their ranks: an Exact Match is a better conversion than a Promotion, which is a better conversion than a Conversion. Two conversion sequences with the same rank are indistinguishable unless one of the following rules applies:

+   A conversion that does not convert a pointer, a pointer to member, or std::nullptr_t to bool is better than one that does.

+   If class B is derived directly or indirectly from class A, conversion of B* to A* is better than conversion of B* to void*, and conversion of A* to void* is better than conversion of B* to void*.

+   If class B is derived directly or indirectly from class A and class C is derived directly or indirectly from B,

§ 13.3.3.2