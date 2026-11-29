```
void f()
{
    g(2); // call B::g(char)
    h(2); // call X::h(int)
}
// ...
};
```

As ever, local names hide other names, so h(2) binds to X::h(int) and B::h(char) is never considered.

Similarly, the call g(2) is bound to B::g(char) without any concern for functions declared outside X.

That is, the global g() is never considered.

For base classes that depend on a template parameter, we hav e to be a bit more careful and ptg10564057

explicit about what we want. Consider:

```
void g(int);
struct B {
void g(char);
void h(char);
};
template<typename T>
```