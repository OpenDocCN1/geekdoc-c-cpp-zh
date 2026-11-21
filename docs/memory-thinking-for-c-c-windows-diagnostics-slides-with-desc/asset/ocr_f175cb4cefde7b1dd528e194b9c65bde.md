# # Inheritance Access Level

```
```cpp
struct Base
{
    int field;
};
struct Derived : private Base
{
    int field;
    int field2;
}myDerived;
myDerived.field;
myDerived.Base::field;
Base *pMyBase = &myDerived;
pMyBase->field;
```
```

It is possible to inherit privately. In such a case, the base structure fields are inaccessible from the outside, even with the explicit qualification.

The code example:

```
```cpp
struct Base
{
    int field;
};
struct Derived : private Base
{
    int field;
    int field2;
}myDerived;
myDerived.field;
myDerived.Base::field;
Base *pMyBase = &myDerived;
pMyBase->field;
```
```