# # Downcasting

+   - downcasting: converting base-class pointer or reference to derived-class pointer or reference

+   - downcasting allows us to force base-class object to be treated as derived-class object

+   - downcasting is not always safe (since not every base-class object is necessarily also derived-class object)

+   - must only downcast when known that object actually has derived type (except in case of dynamic_cast)

+   - downcasting always requires explicit cast (e.g., static_cast, dynamic_cast for dynamically-checked cast in polymorphic case, or C-style cast)

+   - example:

```
```cpp
class Base { /* ... (nonpolymorphic) */ };
class Derived : public Base { /* ... */ };
void func() {
    Derived d;
    Base* bp = &d;
    Derived* dp = static_cast<Derived*>(bp);
}
```
```