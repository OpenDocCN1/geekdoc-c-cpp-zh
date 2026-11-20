+   slicing: copying or moving object of derived class to object of base class (e.g., during construction or assignment), losing part of information in so doing

+   example:

```
class Base {
    // ...
    int x_;
};

class Derived : public Base {
    // ...
    int y_;
};

int main() {
    Derived d1, d2;
    Base b = d1;
    // slicing occurs
    Base& r = d1;
    r = d2;
    // more treacherous case of slicing
    // slicing occurs
    // d1 now contains mixture of d1 and d2
    // (i.e., base part of d2 and derived part of d1)
}
```