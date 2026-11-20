```
namespace MyNameSpace2
{
    namespace MyNameSpace3
    {
        // some code
    }
}
}
```

The C++17 standard allows us to nest namespaces using the namespace resolution operator. The above example can now be rewritten as:

```
namespace MyNameSpace1::MyNameSpace2::MyNameSpace3
{
    // some code
}
```

# ## 40.3.2 Contexpr Lambdas

Lambdas can now be a constant expression, meaning they can be evaluated during compile-time:

```
int main()
{
    constexpr auto mylambda = [](int x, int y) { return x + y; };
    static_assert(mylambda(10, 20) == 30, "The lambda condition is not true.");
}
```

An equivalent example where we put the constexpr specifier in the lambda itself, would be:

```
int main()
{
    auto mylambda = [](int x, int y) constexpr { return x + y; };
    static_assert(mylambda(10, 20) == 30, "The lambda condition is not true.");
}
```