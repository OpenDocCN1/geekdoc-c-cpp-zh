```
void f3()
{
int x = x;
// per verse: initialize x with its own (uninitialized) value
}
```

A good compiler warns if a variable is used before it has been initialized.

It is possible to use a single name to refer to two different objects in a block without using the :: operator. For example:

ptg10564057

```
int x = 11;
void f4()
// per verse: use of two different objects both called x in a single scope
{
int y = x;
// use global x: y = 11
int x = 22;
y = x;
// use local x: y = 22
}
```

Again, such subtleties are best avoided.