+   • dependent name is name that depends on template parameter

+   • example:

```
template <class T>
void func(const T& x) {
    int i = T::magicValue;
    // ...
}
```

+   • name T::magicValue is dependent