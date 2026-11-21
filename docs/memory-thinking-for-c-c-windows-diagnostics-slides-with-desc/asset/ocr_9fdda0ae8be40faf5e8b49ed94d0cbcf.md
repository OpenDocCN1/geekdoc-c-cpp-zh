# # Structure Inheritance

```
struct Base
{
    int field;
};
struct Derived : Base
{
    int field;
    int field2;
} myDerived;
myDerived.field;
myDerived.Base::field;
Base *pMyBase = &myDerived;
pMyBase->field;
```

![](bbox=[0.58, 0.23, 0.85, 0.48])

Structures can inherit fields from other structures. In case of the same field names, the derived structure hides the base structure fields, but they can be accessed by explicit base structure name qualification:

```
struct Base
{
    int field;
};
struct Derived : Base
{
    int field;
    int field2;
} myDerived;
myDerived.field;
myDerived.Base::field;
Base *pMyBase = &myDerived;
pMyBase->field;
```