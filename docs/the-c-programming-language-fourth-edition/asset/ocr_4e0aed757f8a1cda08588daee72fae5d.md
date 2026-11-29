```
virtual void g(double);
};
struct B1 : B0 { /* ... */ };
struct B2 : B1 { /* ... */ };
struct B3 : B2 { /* ... */ };
struct B4 : B3 { /* ... */ };
struct B5 : B4 { /* ... */ };
struct D : B5 {
void f(int) const;
// overrid ide f() in base class
void g(int);
// overrid ide g() in base class
virtual int h();
// overrid ide h() in base class
};
```

ptg10564057

This illustrates three errors that are far from obvious when they appear in a real class hierarchy where the classes B0... B5 have many members each and are scattered over many header files. Here:

+   * B0::f() is not virtual, so you can’t override it, only hide it (§20.3.5).