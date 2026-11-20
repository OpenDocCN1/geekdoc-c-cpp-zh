```
auto mylambda = []() { std::cout << "Hello from a lambda"; };
mylambda();
}
```

Here, we assign the result of a lambda expression: []() { std::cout << "Hello from a Lambda"; } to a variable mylambda. Then we invoke this lambda by using the function call operator (). Since lambdas are unnamed functions, here we gave it the name of mylambda, to be able to invoke the code from the lambda expression itself.

# CHAPTER 38 C++ STANDARD LIBRARY AND FRIENDS

To be able to use the variables in the scope in which the lambda was defined, we need to capture them first. The capture section marked by [] can capture local variables by copy:

```
#include <iostream>

int main()
{
    int x = 123;
    auto mylambda = [x]() { std::cout << "The value of x is: " << x; };
    mylambda();
}
```

Here, we captured the local variable x by value and used it inside our lambda body. Another way to capture variables is by reference, where we use the [&name] notation. Example:

```
#include <iostream>

int main()
{
    int x = 123;
    auto mylambda = [&x]() { std::cout << "The value of x is: " << ++x; };
    mylambda();
}
```

To capture more than one variable, we use the comma operator in the capture list: [var1, var2]. For example, to capture two local variables by value, we use:

```
#include <iostream>

int main()
```