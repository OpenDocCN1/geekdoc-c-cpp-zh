```
```cpp
template<typename TT, typename A>
unique_ptr<TT> make_unique(int i, A&& a) // simple variant of make_shared (§34.3.2)
{
    return unique_ptr<TT>(new TT(i,forward<A>(a)));
}
```
```

We want **make_unique**<> to construct a T from an arg without making any spurious copies. To do that, it is essential that the lvalue/rvalue distinction is maintained. Consider:

```
```cpp
auto p1 = make_unique<Xref<string>>(7,"Here");
```
```

"Here" is an rvalue, so forward(string&&) is called, passing along an rvalue, so that Xref(int,string&&) is called to move from the string holding "Here".

The more interesting (subtle) case is:

```
```cpp
auto p2 = make_unique<Xref<string>>(9,x);
```
```

Here, **x** is an lvalue, so forward(string&) is called, passing along an lvalue: forward()'s T is deduced to string& so that the return value becomes string&&, which means string& (§7.7.3). Thus, Xref(int,string&) is called for the lvalue **x**, so that **x** is copied.

Unfortunately, make_unique() is not part of the standard library, but it is widely supported nevertheless. Defining a make_unique() that can take arbitrary arguments is relatively easy using a variadic template for forwarding (§28.6.3).

# 23.5.3 Function Template Overloading

We can declare several function templates with the same name and even declare a combination of function templates and ordinary functions with the same name. When an overloaded function is called, overload resolution is necessary to find the right function or function template to invoke. For example:

```
```cpp
template<typename T>
T sqrt(T);
template<typename T>
complex<T> sqrt(complex<T>);
double sqrt(double);

void f(complex<double> z)
{
    sqrt(2);    // sort-of int(int)
    sqrt(2.0);  // sort-of(double)
    sqrt(z);    // sqrt<double>(complex<double>)
}
```
```

In the same way that a function template is a generalization of the notion of a function, the rules for resolution in the presence of function templates are generalizations of the function overload resolution rules. Basically, for each template we find the specialization that is best for the set of function arguments. Then, we apply the usual function overload resolution rules to these specializations and all ordinary functions (§10.14.8.3):