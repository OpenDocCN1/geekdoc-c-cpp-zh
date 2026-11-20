```
```cpp
#include <iostream>

template <class Derived>
class Base {
public:
    void interface() {
        std::cout << "Base::interface called\n";
        static_cast<Derived*>(this)->implementation();
    }
    // ...
};

class Derived : public Base<Derived> {
public:
    void implementation() {
        std::cout << "Derived::implementation called\n";
    }
    // ...
};

int main() {
    Derived d;
    d.interface();
    // calls Base::interface which, in turn, calls
    // Derived::implementation
    // no virtual function call, however
}
```
```