```
ptg10564057
};
void use(Derived d)
{
d.f(1); // call Derived::f(double)
Base& br = d
br.f(1); // call Base::f(int)
}
```

This can surprise people, and sometimes we want overloading to ensure that the best matching member function is used. As for namespaces, using-declarations can be used to add a function to a scope. For example:

```
struct D2 : Base {
using Base::f;
// bring all fs from Base into D2
void f(double);
};
```

```
void use2(D2 d)
{
d.f(1); // call D2::f(int), that is, Base::f(int)
}
```