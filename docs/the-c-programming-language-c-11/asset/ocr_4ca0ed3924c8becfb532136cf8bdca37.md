Hiding names is unavoidable when writing large programs. However, a human reader can easily fail to notice that a name has been hidden (also known as _shadowed_). Because such errors are relatively rare, they can be very difficult to find. Consequently, name hiding should be minimized. Using names such as `i` and `x` for global variables or for local variables in a large function is asking for trouble.

A hidden global name can be referred to using the scope resolution operator, `::`. For example:

```
```cpp
int x;

void f2()
{
    int x = 1; // hide global x
    ::x = 2; // assign to global x
    x = 2; // assign to local x
    // ...
}
```
```

There is no way to use a hidden local name.

The scope of a name that is not a class member starts at its point of declaration, that is, after the complete declarator and before the initializer. This implies that a name can be used even to specify its own initial value. For example:

```
```cpp
int x = 97;

void f3()
{
    int x = x; // perverse: initialize x with its own (uninitialized) value
}
```
```

A good compiler warns if a variable is used before it has been initialized.

It is possible to use a single name to refer to two different objects in a block without using the `::` operator. For example:

```
```cpp
int x = 11;

void f4() // perverse: use of two different objects both called x in a single scope
{
    int y = x; // use global x: y = 11
    int x = 22;
    y = x; // use local x: y = 22
}
```
```

Again, such subtleties are best avoided.

The names of function arguments are considered declared in the outermost block of a function.

For example:

```
```cpp
void f5(int x)
{
    int x; // error
}
```
```