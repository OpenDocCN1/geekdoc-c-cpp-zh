# Throwing Polymorphically

```
#include <iostream>

class Base {
public:
    virtual void raise() { throw *this; }
};

class Derived : public Base {
public:
    virtual void raise() { throw *this; }
};

void func(Base& x) {
    x.raise();
}

int main() {
    Derived d;
    try { func(d); }
    catch (Derived& e) {
        std::cout << "Derived\n";
    }
    catch (...) {
        std::cout << "not Derived\n";
    }
}
```