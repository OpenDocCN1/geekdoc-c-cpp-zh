![](bbox=[0.13, 0.15, 0.86, 0.5])

To allow passing lambdas to capture context, we can use `std::function`.

The code example and the corresponding assembly language:

```
int apply4(int arg, std::function<int(int)> f)
{
    return f(arg);
}

void foo()
{
    int b{0};
    apply4(100, [=](int x) -> int { return -x; });
}
```