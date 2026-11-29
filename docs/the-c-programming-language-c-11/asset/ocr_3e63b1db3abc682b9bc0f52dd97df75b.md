```
template<typename TT, typename A>
unique_ptr<TT> make_unique(int i, A&& a) // simple variant of make_shared (§34.3.2)
{
    return unique_ptr<TT>(new TT(forward<A>(a)));
}
```

We will make_unique<T>(arg) to construct a T from an arg without making any spurious copies. To do that, it is essential that the lvalue/rvalue distinction is maintained. Consider:

auto p1 = make_unique<X<string>>(7, "Here");

"Here" is an rvalue, so forward<string&&>() is called; passing along an rvalue, so Xref(int,string&&)
is called to move from the string holding "Here".

The more interesting (subtle) case is:

```
auto p2 = make_unique<X<string>>(9, x);
```

Here, x is an lvalue, so forward(string&&) is called, passing along an lvalue: forward()'s T is deduced to
string& so that the return value becomes string& &&, which means string& (§7.7.3). Thus,
Xref(int,string&) is called for the lvalue x, so that x is copied.

Unfortunately, make_unique() is not part of the standard library, but it is widely supported never-
theless. Defining a make_unique that can take arbitrary arguments is relatively easy using a vari-
adic template for forwarding (§28.6.3).

# 23.5.3 Function Template Overloading

We can declare several function templates with the same name and even declare a combination of
function templates and ordinary functions with the same name. When an overloaded function is
called, overload resolution is necessary to find the right function or function template to invoke.
For example:

```
template<typename T>
    T sqr(T);
template<typename T>
    complex<T> sqr(complex<T>);
double sqr(double);
```

```
void f(complex<double> z)
{
    sqr(2); // sqr<int>(int)
    sqr(2.0); // sqr(double)
    sqr(z); // sqr<double>(complex<double>)
}
```

In the same way that a function template is a generalization of the notion of a function, the rules for
resolution in the presence of function templates are generalizations of the function overload reso-
lution rules. Basically, for each template we find the specialization that is best for the set of function
arguments. Then, we apply the usual function overload resolution rules to these specializations and
all ordinary functions (§iso.14.8.3):