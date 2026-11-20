# Parameter Passing

+   - function parameter can be passed by value or by reference
+   - pass by value: function given copy of object from caller
+   - pass by reference: function given reference to object from caller
+   - to pass parameter by reference, use reference type for parameter
+   - example:

```
void increment(int& x)
// x is passed by reference
{
    ++x;
}
```

```
double square(double x)
// x is passed by value
{
    return x * x;
}
```