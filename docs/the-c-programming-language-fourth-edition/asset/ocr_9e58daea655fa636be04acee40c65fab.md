```
template<typename T, int max>
class Buffer {
T v[max];
public:
Buffer(int i) { max = i; }
// error : attempt to assign to template value argument
// ...
};
```

A type template parameter can be used as a type later in a template parameter list. For example: template<typename T, T default_value>

```
class Vec {
// ...
};
Vec<int,42> c1;
Vec<string,""> c2;
```

This becomes particularly useful when combined with a default template argument (§25.2.5); for example:

```
template<typename T, T default_value = T{}>
```

ptg10564057

```
class Vec {
// ...
```