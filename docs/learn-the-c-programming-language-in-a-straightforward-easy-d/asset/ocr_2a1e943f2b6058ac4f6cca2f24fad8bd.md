```
void myfunction(int& byreference)
{
    byreference++; // we can modify the value of the argument
    std::cout << "Argument passed by reference: " << byreference;
}

int main()
{
    int x = 123;
    myfunction(x);
}
```

Here we passed an argument of a reference type int&, so the function now works with the actual argument and can change its value. When passing by reference, we need to pass the variable itself; we can't pass in a literal representing a value. Passing by reference is best avoided.

# CHAPTER 19 FUNCTIONS

# 19.5.3 Passing by Const Reference

What is preferred is passing an argument by const reference, also referred to as a reference to const. It can be more efficient to pass an argument by reference, but to ensure it is not changed, we make it of const reference type. Example:

```
#include <iostream>
#include <string>

void myfunction(const std::string& byconstreference)
{
    std::cout << "Arguments passed by const reference: " <<
    byconstreference;
}

int main()
{
    std::string s = "Hello World!";
    myfunction(s);
}
```