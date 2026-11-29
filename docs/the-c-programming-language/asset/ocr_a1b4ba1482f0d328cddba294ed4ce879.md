```
```cpp
constexpr int max = 200;

void f(int)
{
    Buffer<int> bx;        // error: constant expression expected
    Buffer<int,max> bm;    // OK: constant expression
    // ...
}
```
```

Conversely, a value template parameter is a constant within the template so that an attempt to change the value of a parameter is an error. For example:

```
```cpp
template<typename T, int max>
class Buffer {
    T v[max];
public:
    Buffer(int i ) { max = i; }  // error: attempt to assign to template value argument
    // ...
};
```
```

A type template parameter can be used as a type later in a template parameter list. For example:

```
```cpp
template<typename T, T default_value>
class Vec {
    // ...
};

Vec<int,42> c1;
Vec<string,""> c2;
```
```

This becomes particularly useful when combined with a default template argument (§25.2.5); for example:

```
```cpp
template<typename T, T default_value = T{}>
class Vec {
    // ...
};

Vec<int,42> c1;
Vec<int> c11;                 // default_value is int(), that is, 0
Vec<string,"fortytwo"> c2;
Vec<string> c22;              // default_value is string(); that is, ""
```
```

# **25.2.3 Operations as Arguments**

Consider a slightly simplified version of the standard-library map (§31.4.3):

```
```cpp
template<typename Key, class V>
class map {
    // ...
};
```
```