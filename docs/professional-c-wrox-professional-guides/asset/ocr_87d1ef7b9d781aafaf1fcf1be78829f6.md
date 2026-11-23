This was invalid because of the double angle brackets >> without a space in between. The lexical analyzer would interpret it as the >> operator. Instead, you had to make sure to include a space between the two brackets as follows:

```
vector::basic_string<wchar_t > > vec;
```

C++11 solves this problem, and the first version without the space is perfectly valid now.

# Initializer Lists

C++11 adds the concept of initializer lists, defined in the `<initializer_list>` header file, which make it easy to write a function that can accept a variable number of arguments. The difference with variable-length argument lists described later in this chapter is that all the elements in an initializer list should have the same predefined type. Initializer lists are very easy to use as can be seen from the following example.

![](bbox=[0.05, 0.37, 0.1, 0.44])

```
#include <initializer_list>
using namespace std;
int makeSum(initializer_list<int> lst)
{
    int total = 0;
    for (auto iter = lst.begin(); iter != lst.end(); ++iter)
        total += *iter;
    return total;
}
```

Code snippet from InitializerLists/InitializerLists.cpp

The function `makeSum()` accepts an initializer list of integers as argument. The body of the function uses an iterator to loop over all the elements in the given list and to accumulate the total sum.

This function can be used as follows.

```
int a = makeSum({1,2,3});
int b = makeSum({10,20,30,40,50,60});
```

Initializer lists are type-safe and define which type is allowed to be in the list. For the above `makeSum()` function, calling it with a double value is invalid:

```
int c = makeSum({1,2,3,0});
```

The last element is a double, which will result in a compiler error.

# Explicit Conversion Operators

Chapter 7 discusses the implicit conversion that can happen with single argument constructors and how to prevent the compiler from using those implicit conversions with the `explicit` keyword. The C++ compiler will also perform implicit conversion with custom written conversion operators.