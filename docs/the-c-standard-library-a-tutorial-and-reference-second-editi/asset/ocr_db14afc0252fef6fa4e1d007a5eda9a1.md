Due to mutable, operator () is defined as a nonconstant member function, which means that write access to id is possible. So, with mutable, a lambda becomes stateful even if the state is passed by value. Without mutable, which is the usual case, operator () becomes a constant member function so that you only have read access to objects that were passed by value. See Section 10.3.2, page 501, for another example of using mutable with lambdas, which also discusses possible problems.

# **Type of Lambdas**

The type of a lambda is an anonymous function object (or functor) that is unique for each lambda expression. Thus, to declare objects of that type, you need templates or auto. If you need the type, you can use decltype() (see Section 3.1.11, page 32), which is, for example, required to pass a lambda as hash function or ordering or sorting criterion to associative or unordered containers. See Section 6.9, page 232, and Section 7.9.7, page 379, for details.

Alternatively, you can use the std::function<> class template, provided by the C++ standard library, to specify a general type for functional programming (see Section 5.4.4, page 133). That class template provides the only way to specify the return type of a function returning a lambda:

```
```cpp
// lang/lambda1.cpp

#include<functional>
#include<iostream>

std::function<int(int,int)> returnLambda ()
{
    return [](int x, int y) {
        return x*y;
    };
}

int main()
{
    auto lf = returnLambda();
    std::cout << lf(6,7) << std::endl;
}
```
```

The output of the program is (of course):

42