# ## 11.2.4 Overloading new

By default, operator `new` creates its object on the free store. What if we wanted the object allocated elsewhere? Consider a simple class:

```
```cpp
class X {
 public:
  X(int);
  // ...
};
```
```