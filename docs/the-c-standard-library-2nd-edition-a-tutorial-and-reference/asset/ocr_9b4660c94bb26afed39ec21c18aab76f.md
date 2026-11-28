```
// fo/bind1.cpp

#include <functional>
#include <iostream>

int main()
{
    auto plus10 = std::bind(std::plus<int>(),
                            std::placeholders::_1,
                            10);

    std::cout << "+10:   " << plus10(7) << std::endl;

    auto plus10times2 = std::bind(std::multiplies<int>(),
                                  std::bind(std::plus<int>()),
                                  std::placeholders::_1,
                                  10);

    std::cout << "+10 *2: " << plus10times2(7) << std::endl;

    auto pow3 = std::bind(std::multiplies<int>(),
                          std::bind(std::multiplies<int>()),
                          std::placeholders::_1,
                          std::placeholders::_1,
                          std::placeholders::_1);

    std::cout << "x*x*x: " << pow3(7) << std::endl;

    auto inversDivide = std::bind(std::divides<double>(),
                                  std::placeholders::_2,
                                  std::placeholders::_1);

    std::cout << "indiv: " << inversDivide(49,7) << std::endl;
}
```

Here, four different binders that represent function objects are defined. For example, plus10, defined as:

```
std::bind(std::plus<int>(),
          std::placeholders::_1,
          10)
```

represents a function object, which internally calls plus< (i.e., operator +), with a placeholder _1 as first parameter/operand and 10 as second parameter/operand. The placeholder _1 represents the first argument passed to the expression as a whole. Thus, for any argument passed to this expression, this function object yields the value of that argument +10.

To avoid the tedious repetition of the namespace placeholders, you can use a corresponding using directive. Thus, with two using directives, you condense the whole statement: