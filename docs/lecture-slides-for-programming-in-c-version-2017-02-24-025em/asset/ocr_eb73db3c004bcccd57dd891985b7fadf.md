+   - when derived type known at compile time, may want behavior similar to virtual functions but without run-time cost (by performing binding at compile time instead of run time)

+   - can be achieved with technique known as curiously-recurring template pattern (CRTP)

+   - class Derived derives from class template instantiation using Derived itself as template argument

+   - example:

```
```cpp
template <class Derived>
class Base {
    // ...
};

class Derived : public Base<Derived> {
    // ...
};
```
```