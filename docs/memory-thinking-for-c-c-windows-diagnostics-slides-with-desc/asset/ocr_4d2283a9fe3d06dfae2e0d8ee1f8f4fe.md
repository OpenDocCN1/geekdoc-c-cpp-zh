# Structure Methods (Inheritance)

```
struct Base
{
    int method (int i) { return i; }
};

struct Derived : Base
{
    int method (int i) { return ++i; }
} myDerived;

myDerived.method(0);
myDerived.Base::method(0);

Base *pMyBase = &myDerived;
pMyBase->method(0);
```

In the case of inheritance, like with fields, the derived structure methods hide methods with the same name in the base type unless explicit base type name qualification is used. However, when we have a pointer to a base type, then the base type method is called even if the actual object belongs to a derived type:

```
struct Base
{
    int method (int i) { return i; }
};

struct Derived : Base
{
    int method (int i) { return ++i; }
} myDerived;

myDerived.method(0);
myDerived.Base::method(0);
```