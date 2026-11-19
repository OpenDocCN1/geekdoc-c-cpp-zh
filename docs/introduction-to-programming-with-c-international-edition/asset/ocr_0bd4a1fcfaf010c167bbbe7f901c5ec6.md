```
invoke max
38 cout << "The maximum between 3.0, 5.4, and 10.14 is "
39 << max(3.0, 5.4, 10.14) << endl;
40
41 return 0;
42 }
```

When calling `max(3, 4)` (line 31), the `max` function for finding the maximum of two integers is invoked. When calling `max(3.0, 5.4)` (line 35), the `max` function for finding the maximum of two doubles is invoked. When calling `max(3.0, 5.4, 10.14)` (line 39), the `max` function for finding the maximum of three double values is invoked. You can invoke the `max` function with an `int` value and a `double` value, such as `max(2, 2.5)`. If you can, which of the `max` functions is invoked? The answer to the first question is yes. The answer to the second is that the `max` function for finding the maximum of two `double` values is invoked. The argument value 2 is automatically converted into a `double` value and passed to this function. You may be wondering why the function `max(double, double)` is not invoked for the call `max(3, 4)`. Both `max(double, double)` and `max(int, int)` are possible matches for `max(3, 4)`. The C++ compiler finds the most specific function for a function invocation. Since the function `max(int, int)` is more specific than `max(double, double)`, `max(int, int)` is used to invoke `max(3, 4)`.

**Tip**
Overloading functions can make programs clearer and more readable. Functions that perform the same task with different types of parameters should be given the same name.

**Note**
Overloaded functions must have different parameter lists. You cannot overload functions based on different return types.

ambiguous invocation

Sometimes there are two or more possible matches for an invocation of a function, and the compiler cannot determine the most specific match. This is referred to as *ambiguous invocation*. Ambiguous invocation causes a compile error. Consider the following code:

```
#include <iostream>
using namespace std;

int maxNumber(int num1, double num2)
{
    if (num1 > num2)
        return num1;
    else
        return num2;
}

double maxNumber(double num1, int num2)
{
    if (num1 > num2)
        return num1;
    else
        return num2;
}

int main()
{
    cout << maxNumber(1, 2) << endl;
    return 0;
}
```