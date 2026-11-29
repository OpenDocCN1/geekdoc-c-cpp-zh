“very minor” still means a lot of code. Consequently, there is a way of
selecting between two versions that simply and obviously guarantees
that a user sees exactly one particular version. This is called an inline
namespace:

```
```cpp
namespace Popular {
inline namespace V3_2 { // V3_2 provides the default meaning of
Popular double f(double);
int f(int);
template<class T>
class C { /* ... */ };
}
```
```

# Section 14.4.6

# Versioning

413

```
```cpp
namespace V3_0 {
// ...
}
```
```

```
```cpp
namespace V2_4_2 {
double f(double);
template<class T>
class C { /* ... */ };
}
```
```