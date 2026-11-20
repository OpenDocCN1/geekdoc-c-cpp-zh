+   • Error directive (#error): When this directive is detected in a programme during compilation, it aborts the process and generates an optional error that may be provided as a parameter.

# Syntax:

```
#error optional_error
```

optional_error is any error that the user specifies and that will be displayed if this directive is discovered in the application.

# WHAT IS ENABLE_IF?

Using boolean conditions to activate SFINAE is simple using std::enable_if. It is defined as follows:

```
template <bool Condi, typename res=void>
struct enable_if { };
template <typename res>
struct enable_if<true, res> {
    using type = res;
};
```

That is, enable_if<true, R>::type is an alias for R, but enable_if<false, T>::type is ill-formed since it lacks a type member type.

To limit templates, use std::enable if:

```
int neg(int i) { return -i; }
template <class D>
auto neg(D d) { return -d(); }
```