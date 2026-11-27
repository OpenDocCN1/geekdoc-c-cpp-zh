```
void p() &&;
void p() &&;
});
&& operator<<(&&k, char);
A() << 1;        // calls A::operator<<(int)
A() << 'c';      // calls operator<<(&&k, char)
A a;
a << 1;          // calls A::operator<<(int)
a << 'c';        // calls A::operator<<(int)
A().p();         // calls A::p()&&
a.p();           // calls A::p()&
```

+   (3.2.4) — end example ] or, if not that,
+   — S1 and S2 are reference bindings (8.6.3) and S1 binds an lvalue reference to a function lvalue and S2 binds an rvalue reference to a function lvalue [ Example:
+   int f(void(&)());      // #1
+   int f(void(&&)());     // #2
+   void g();
+   int i1 = f(g);         // calls #1
+   — end example ] or, if not that,

+   (3.2.5) — S1 and S2 differ only in their qualification conversion and yield similar types T1 and T2 (4.5), respectively, and the cv-qualification signature of type T1 is a proper subset of the cv-qualification signature of type T2 [ Example:
+   int f(const volatile int *);
+   int f(const int *);
+   int i;
+   int j = f(&i);         // calls f(const int*)
+   — end example ] or, if not that,

+   (3.2.6) — S1 and S2 are reference bindings (8.6.3), and the types to which the references refer are the same type except for top-level cv-qualifiers, and the type to which the reference initialized by S2 refers is more cv-qualified than the type to which the reference initialized by S1 refers. [ Example:
+   int f(const int &);
+   int f(int &);
+   int g(const int &);
+   int g(int &);
+   
+   int i;
+   int j = f(i);          // calls f(int &)
+   int k = g(i);          // ambiguous
+   
+   struct X {
+     void f() const;
+     void f();
+   };
+   void g(const X& a, X b) {
+     a.f();               // calls X::f() const
+     b.f();               // calls X::f()
+   }
+   — end example ]

+   (3.3) — User-defined conversion sequence U1 is a better conversion sequence than another user-defined conversion