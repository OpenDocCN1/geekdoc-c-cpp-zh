# 20.5.2.1 Multiple Inheritance and Access Control

If the name of a base class can be reached through multiple paths in a multiple-inheritance lattice (§21.3), it is accessible if it is accessible through any path. For example:

```
struct B {
    int m;
    static int sm;
    ...
};
```

```
class D1 : public virtual B { /* ... */ };
class D2 : public virtual B { /* ... */ };
class D12 : public D1, private D2 { /* ... */ };
```

```
D12* pd = new D12;
B* pb = pd;        // OK: accessible through D1
int i1 = pd->m;    // OK: accessible through D1
```

If a single entity is reachable through several paths, we can still refer to it without ambiguity. For example:

```
class X1 : public B { /* ... */ };
class X2 : public B { /* ... */ };
class XX : public X1, public X2 { /* ... */ };
```

```
XX* pxx = new XX;
int i1 = pxx->sm;  // error, ambiguous: XX::X1::B::sm or XX::X2::B::sm?
int i2 = pxx->sm;  // OK: there is only one B::sm in an XX (sm is a static member)
```

# 20.5.3 using-Declarations and Access Control

A using-declaration (§14.2.2, §20.3.5) cannot be used to gain access to additional information. It is simply a mechanism for making accessible information more convenient to use. On the other hand, once access is available, it can be granted to other users. For example:

```
class B {
private:
    int a;
protected:
    int b;
public:
    int c;
};
```

```
class D : public B {
public:
    using B::a;    // error: B::a is private
    using B::b;    // make B::b publicly available through D
};
```