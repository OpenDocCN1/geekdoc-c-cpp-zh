```
friend void fr(B*,D1*,D2*>);
void mem(B*,D1*);
};
```

```
void fr(B* pb, D1* p1, D2* p2) {
pb->i = 1;        // ill-formed
p1->i = 2;        // ill-formed
p2->i = 3;        // OK (access through a D2)
p2->B::i = 4;     // OK (access through a D2, even though
                  // naming class is B)
int B::* pmi_B = &B::i;   // ill-formed
int B::* pmi_B2 = &D2::i; // OK (type of &D2::i is int B::*)
B::j = 5;         // OK (because refers to static member)
D2::j = 6;        // OK (because refers to static member)
}
```

```
void D2::mem(B* pb, D1* p1) {
pb->i = 1;        // ill-formed
p1->i = 2;        // ill-formed
i = 3;            // OK (access through this)
B::i = 4;         // OK (access through this, qualification ignored)
int B::* pmi_B = &B::i;   // ill-formed
int B::* pmi_B2 = &D2::i; // OK
j = 5;            // OK (because j refers to static member)
B::j = 6;         // OK (because B::j refers to static member)
}
```

```
void g(B* pb, D1* p1, D2* p2) {
pb->i = 1;        // ill-formed
p1->i = 2;        // ill-formed
p2->i = 3;        // ill-formed
}
```

— end example]

# 11.5 Access to virtual functions

1 The access rules (Clause 11) for a virtual function are determined by its declaration and are not affected by the rules for a function that later overrides it. [Example:

```
class B {
public:
virtual int f();
};
```

```
class D : public B {
private:
int f();
};
```

```
void f() {
D d;
B* pb = &d;
D* pd = &d;
pb->f();        // OK: B::f() is public,
```