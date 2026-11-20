```
1 #include <iostream>
2 
3 namespace N {
4     class C { /* ... */ };
5     void f(C x) {std::cout << "N::f\n";}
6     void g(int x) {std::cout << "N::g\n";}
7     void h(C x) {std::cout << "N::h\n";}
8 }
9 
10 struct D {
11     struct E {};
12     static void p(E e) {std::cout << "D::p\n";};
13 };
14 
15 void h(N::C x) {std::cout << "::h\n";}
16 
17 int main() {
18     N::C x;
19     f(x); // OK: calls N::f via ADL
20     N::f(x); // OK: calls N::f
21     g(42); // ERROR: g not found
22     N::g(42); // OK: calls N::g
23     h(x); // ERROR: ambiguous function call due to ADL
24     ::h(x); // OK: calls ::h
25     N::h(x); // OK: calls N::h
26     D::E e;
27     p(e); // ERROR: ADL only considers namespaces
28     D::p(e); // OK: calls D::p
29 }
```