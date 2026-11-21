# # Structure Inheritance

![](bbox=[0.136, 0.21, 0.86, 0.5])

Structures can inherit fields from other structures. In case of the same field names, the derived structure hides the base structure fields, but they can be accessed by explicit base structure name qualification:

```
```cpp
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
```