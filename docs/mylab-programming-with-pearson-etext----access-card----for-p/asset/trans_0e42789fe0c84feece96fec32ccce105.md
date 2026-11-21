

- 2. sqrt(x + y)
- pow(x, y + 7)
- sqrt(area + fudge)
- sqrt(time + tide)/nobody
- (-b + sqrt(b * b - 4 * a * c))/(2 * a)
- abs(x - y) or labs(x - y) or fabs(x - y)

- 3. //计算 3.14159 的平方根。
```cpp
#include <iostream>
#include <cmath> // provides sqrt and PI.
using namespace std;
int main()
{
    cout << "The square root of " << PI
         << sqrt(PI) << endl;
    return 0;
}
```

- 4. a. //确定编译器是否允许
       //在 #include 中的 # 之前有空格：
       #include <iostream>
       using namespace std;
       int main()
       {
         cout << "hello world" << endl;
         return 0;
       }
   b. //确定编译器是否允许
      在 #include 中的 # 和 include 之间有空格：
      #include <iostream>
      using namespace std;
      //其余程序可以与上面相同。

- 5. 哇

- 6. 函数声明是：
```cpp
int sum(int n1, int n2, int n3);
//Returns the sum of n1, n2, and n3.
```

函数定义是：
```cpp
int sum(int n1, int n2, int n3)
{
    return (n1 + n2 + n3);
}
```

- 7. 函数声明是：
```cpp
double ave(int n1, double n2);
//Returns the average of n1 and n2.
```

函数定义是：
```cpp
double ave(int n1, double n2)
{
    return ((n1 + n2) / 2.0);
}
```

- 8. 函数声明是：
```cpp
char positive_test(double number);
//Returns 'P' if number is positive.
//Returns 'N' if number is negative or zero.
```

函数定义是：
```cpp
char positive_test(double number)
{
    if (number > 0)
        return 'P';
    else
        return 'N';
}
```

- 9. 假设函数定义时带有参数，例如 param1 和 param2。
然后用相应的参数 arg1 和 arg2 调用该函数。
参数的值将“代入”相应的形参，arg1 代入 param1，arg2 代入 param2。然后在函数中使用形参。

- 10. 预定义（库）函数通常要求你 #include 一个头文件。对于程序员定义的函数，程序员将函数的代码放在包含程序主体的文件中，或者放在另一个文件中，以便编译并链接到主程序。

- 11.
```cpp
bool in_order(int n1, int n2, int n3)
{
    return ((n1 <= n2) && (n2 <= n3));
}
```

- 12.
```cpp
bool even(int n)
{
    return ((n % 2) == 0);
}
```

```cpp
bool is_digit(char ch)
{
    return ('0' <= ch && ch <= '9');
}
```

```cpp
bool is_root_of(int root_candidate, int number)
{
    return (number == root_candidate * root_candidate);
}
```

注释说明函数返回的值，并提供使用函数所需的任何其他信息。

过程抽象原则指出，函数应编写成可以作为黑盒使用的形式。这意味着使用函数的程序员不需要查看函数定义的函数体来了解函数的工作原理。函数声明及其附带的注释应该是程序员使用函数所需了解的全部内容。

当我们说使用函数的程序员应该能够将函数视为黑盒时，我们的意思是程序员不需要查看函数定义的函数体来了解函数的工作原理。函数声明及其附带的注释应该是程序员使用函数所需了解的全部内容。

为了增强对程序的信心，你应该在已知正确答案的输入值上对其进行测试。也许你可以通过其他方式计算答案，例如铅笔和纸或手持计算器。

是的，无论哪种情况，函数都会返回相同的值，因此这两个定义在黑盒意义上是等价的。

如果在函数定义中使用变量，应在函数定义的函数体中声明该变量。

一切都会没问题。程序将能够编译（假设其他一切都正确）。程序将能够运行（假设其他一切都正确）。程序运行时不会生成错误消息（假设其他一切都正确）。程序将给出正确的输出（假设其他一切都正确）。

函数将工作正常：这就是全部答案，但这里有一些补充信息。形参 inches 是按值传递参数，如文中所述，因此它是局部变量。因此，实参的值不会被更改。

- 23. 函数声明是：
```cpp
double read_filter();
//Reads a number from the keyboard. Returns the number
//read provided it is >= 0; otherwise returns zero.
```

函数定义是：
```cpp
//uses iostream
double read_filter()
{
    using namespace std;
    double value_read;
    cout << "Enter a number:\n";
    cin >> value_read;
    if (value_read >= 0)
        return value_read;
    else
        return 0.0;
}
```

- 24. 函数调用只有一个实参，因此将使用只有一个形参的函数定义。

- 25. 函数调用有两个 double 类型的实参，因此将使用与有两个 double 类型实参的函数声明对应的函数（即第一个函数声明）。

- 26. 第二个实参是 int 类型，第一个实参在需要时会由 C++ 自动转换为 double 类型，因此将使用与第一个实参为 double 类型、第二个实参为 int 类型的函数声明对应的函数（即第二个函数声明）。

- 27. 第二个实参是 double 类型，第一个实参在需要时会由 C++ 自动转换为 double 类型，因此将使用与两个 double 类型实参的函数声明对应的函数（即第一个函数声明）。

- 28. 这无法实现（至少不能以任何优雅的方式实现）。表示正方形披萨和圆形披萨的自然方式是相同的。每个都自然地表示为一个数字，对于圆形披萨是直径，对于正方形披萨是边长。在任何一种情况下，函数 unitprice 都需要有一个 double 类型的形参用于价格，以及一个 int 类型的形参用于大小（半径或边长）。因此，两个函数声明将具有相同数量和类型的形参。（具体来说，它们都将有一个 `double` 类型的形参和一个 `int` 类型的形参。）因此，编译器将无法决定使用哪个定义。你仍然可以通过定义两个函数来挫败这个邪恶披萨店的策略，但它们需要有不同的名称。

- 29. `unitprice` 的定义不执行任何输入或输出，因此不使用库 `iostream`。在 main 中，我们需要 `using` 指令，因为 `cin` 和 `cout` 在 `iostream` 中定义，而这些定义将 `cin` 和 `cout` 放在 `std` 命名空间中。

## 实践程序

实践程序通常可以通过一个直接应用本章所介绍编程原理的简短程序来解决。

- 1. 一升等于 0.264179 加仑。编写一个程序，读取用户汽车消耗的汽油升数和汽车行驶的英里数，然后输出汽车的每加仑英里数。你的程序应允许用户重复此计算任意次。定义一个函数来计算每加仑英里数。你的程序应使用每加仑升数的全局定义常量。

- 2. 修改你的实践程序 1，使其能够读取两辆汽车的输入数据并输出每辆汽车的每加仑英里数。你的程序还将宣布哪辆汽车的燃油效率最高（每加仑英里数最高）。

- 3. 股票价格有时以美元的八分之一为单位报价；例如，297/8 或 891/2。编写一个程序，计算用户持有的某只股票的价值。程序会询问持有的股票股数、价格的整数美元部分和分数部分。分数部分应作为两个 `int` 值输入，一个用于分子，一个用于分母。然后程序输出用户持仓的价值。你的程序应允许用户重复此计算任意次，并将包含一个函数定义，该函数有三个 `int` 参数，分别为价格的整数美元部分和构成分数部分的两个整数。该函数以 `double` 类型的单个数字返回一股股票的价格。

- 4. 编写一个程序来衡量过去一年的通货膨胀率。程序会询问一件商品（例如热狗或 1 克拉钻石）一年前和今天的价格。它将通货膨胀率估计为价格差除以一年前的价格。你的程序应允许用户重复此计算任意次。定义一个函数来计算通货膨胀率。通货膨胀率应为 `double` 类型的值，以百分比形式给出比率，例如 5.3 表示 5.3 百分比。

