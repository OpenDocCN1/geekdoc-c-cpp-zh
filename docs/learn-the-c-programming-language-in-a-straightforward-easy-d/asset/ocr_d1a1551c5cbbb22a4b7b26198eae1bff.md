```
auto mydoublefn() // double
{
    return 3.14;
}
int main()
{
    auto x = myintfn(); // int
    auto d = mydoublefn(); // double
}
```

# 40.2.4 Generic Lambdas

We can use auto parameters in lambda functions now. The type of the parameter will be deduced from the value supplied to a lambda function. This is also called a generic lambda:

```
#include <iostream>
int main()
{
    auto mylambda = [](auto p) {std::cout << "Lambda parameter: " << p << '\n'; };
    mylambda(123);
    mylambda(3.14);
}
```

# 40.2.5 std::make_unique

C++14 introduces a std::make_unique function for creating unique pointers. It is declared