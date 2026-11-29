```
void f(int);
};
struct Derived : Base {
void f(double);
};
void g(Derived& d)
{
d.f(1); // call Derived::f(double);
}
```

When overloading across class scopes (§20.3.5) or namespace scopes (§14.4.5) is wanted, using-declarations or using-directives can be used (§14.2.2). Argument-dependent lookup (§14.2.4) can also lead to overloading across namespaces.

# 12.3.4 Resolution for Multiple Arguments

We can use the overload resolution rules to select the most appropriate function when the efficiency or precision of computations differs significantly among types. For example: int pow(int, int);

```
double pow(double , double);
complex pow(double , complex);
complex pow(complex, int);
complex pow(complex, complex);
```