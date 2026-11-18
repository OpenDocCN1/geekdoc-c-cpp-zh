```
};
B::B(V v, A* a) {
    typedef(*this); // type_info for B
    typeid(v); // well-defined: *v has type V, a base of B
    typedef(*a); // yields type_info for B
    dynamic_cast<B*>(v); // well-defined: v of type V, V base of B
    dynamic_cast<B*>(a); // results in B*
    // undefined behavior,
    // a has type A*, A not a base of B
}
— end example —
```

# 12.8 Copying and moving class objects

1 A class object can be copied or moved in two ways: by initialization (12.1, 8.5), including for function argument passing (5.2.2) and for function value return (6.6.3); and by assignment (5.17). Conceptually, these two operations are implemented by a copy/move constructor (12.1) and copy/move assignment operator (13.5.3).

2 A non-template constructor for class X is a copy constructor if its first parameter is of type X&, const X&, volatile X& or const volatile X&, and either there are no other parameters or else all other parameters have default arguments (8.3.6). [Example: X::X(X(const X&) and X::X(X&, int=1) are copy constructors.

```
struct X {
    X(int);
    X(const X&, int = 1);
};
X a(1); // calls X(int);
X b(a, 0); // calls X(const X&, int);
X c = b; // calls X(const X&, int);
— end example —
```

3 A non-template constructor for class X is a move constructor if its first parameter is of type X&&, const X&&, volatile X&& or const volatile X&&, and either there are no other parameters or else all other parameters have default arguments (8.3.6). [Example: Y::Y(Y&&) is a move constructor.

```
struct Y {
    Y(const Y&);
    Y(Y&&);
};
extern Y f(int);
Y d(f(1)); // calls Y(Y&&)
Y e = d; // calls Y(const Y&)
— end example —
```

4 [Note: All forms of copy/move constructor may be declared for a class. [Example:

```
struct X {
    X(const X&);
    X(X&); // OK
    X(X&&);
    X(const X&&); // OK, but possibly not sensible
};
```

§ 12.8