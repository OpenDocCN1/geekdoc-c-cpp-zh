```
```
void print_module(const vector<int>& v, ostream& os, int m)
// output v[i] to os if v[i]%m==0
{
    class Module_print {
        ostream& os; // members to hold the capture list
        int m;
    public:
        Module_print (ostream& s, int mm) :os(s), m(mm) {} // capture
        void operator()(int x) const
            { if (x%m==0) os << x << "\n"; }
    };
    for_each(begin(v),end(v),Module_print(os,m));
}
```
```

Compared to that, the version using the lambda is a clear winner. If we really want a name, we can just name the lambda:

```
```
void print_module(const vector<int>& v, ostream& os, int m)
// output v[i] to os if v[i]%m==0
{
    auto Module_print = [os,m] (int x) { if (x%m==0) os << x << "\n";};
    for_each(begin(v),end(v),Module_print);
}
```
```

Naming the lambda is often a good idea. Doing so forces us to consider the design of the operation a bit more carefully. It also simplifies code layout and allows for recursion (§11.4.5). Writing a *for-loop* is an alternative to using a lambda with a *for_each()*. Consider:

```
```
void print_module(const vector<int>& v, ostream& os, int m)
// output v[i] to os if v[i]%m==0
{
    for (auto x : v)
        if (x%m==0) os << x << "\n";
}
```
```

Many would find this version much clearer than any of the lambda versions. However, *for_each* is a rather special algorithm, and *vector<int>* is a very specific container. Consider generalizing *print_module()* to handle arbitrary containers:

```
```
template<class C>
void print_module(const C& v, ostream& os, int m)
// output v[i] to os if v[i]%m==0
{
    for (auto x : v)
        if (x%m==0) os << x << "\n";
}
```
```

This version works nicely for a *map*. The C++ range-for-statement specifically caters to the special case of traversing a sequence from its beginning to its end. The STL containers make such