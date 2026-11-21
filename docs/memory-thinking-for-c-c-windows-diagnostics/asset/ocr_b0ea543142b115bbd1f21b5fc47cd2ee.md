![](bbox=[0.135, 0.155, 0.865, 0.505])

It is possible to return lambdas and thus mimic the so-called currying feature of functional programming.

The code example and the corresponding assembly language:

```
auto getFunc(int par)
{
    return [par](int x) { return x - par; };
}

void foo()
{
    getFunc(200)(16);
}
```