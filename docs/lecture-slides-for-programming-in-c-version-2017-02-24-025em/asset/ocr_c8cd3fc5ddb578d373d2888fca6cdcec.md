# ADL Example

```
#include <iostream>
#include <string>

using namespace std::string_literals;

namespace N {
  struct C {};
  void f(int) {std::cout << "N::f\n";}
  void g(C x) {std::cout << "N::g\n";}
  void h(const std::string& x) {std::cout << "N::h\n";}
  namespace M {
    void f(int x) {std::cout << "N::M::f\n";}
    // hides N::f
    void g(int x) {std::cout << "N::M::g\n";}
    // hides N::g
    void h() {std::cout << "N::M::h\n";} // hides N::h
    void u() {
      N::C c;
      f(42); // calls N::M::f (ADL looks nowhere)
      g(c); // calls N::g via ADL (ADL looks in N)
      h("hi"s); // ERROR: lookup finds N::M::h
    // (ADL does not look in N)
    }
  }
}

int main() {N::M::u();}
```