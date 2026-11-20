```
#include <iostream>

namespace N {
    struct W {};
    void f(W x) {std::cout << "N::f\n";}
}

struct C {
    void f(N::W x) {std::cout << "C::f\n";}
    void g() {
        N::W x;
        f(x); // calls C::f (not N::f)
    }
};

int main() {
    C c;
    c.g();
}
```