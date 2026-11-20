+   - syntax for explicit specialization:
+     `template <> declaration`

+   - _declaration_: declaration of templated entity (e.g., function, class, variable)

+   - example:

```
```cpp
// unspecialized template
template <class T, class U>
void func(T x, U y) { /* ... */ }

// explicit specialization of template
// (for when template parameters are bool, bool)
template <>
void func<bool, bool>(bool x, bool y) { /* ... */ }
```
```