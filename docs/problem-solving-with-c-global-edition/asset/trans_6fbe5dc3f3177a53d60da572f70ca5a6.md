

- 2. sqrt(x + y)
- pow(x, y + 7)
- sqrt(area + Fudge)
- sqrt(time + tide)/nobody
- (-b + sqrt(b * b - 4 * a * c))/(2 * a)
- abs(x - y) or labs(x - y) or fabs(x - y)

- 3. //Computes the square root of 3.14159.
  #include <iostream>
  #include <cmath>//provides sqrt and PI.
  using namespace std;
  int main()
  {
    cout << "The square root of " << PI
         << sqrt(PI) << endl;
    return 0;
  }

- 4. a. //To determine whether the compiler will tolerate
     //spaces before the # in the #include:
     #include <iostream>
     using namespace std;
     int main( )
     {
       cout << "hello world" << endl;
       return 0;
     }
  b. //To determine if the compiler will allow spaces
     //between the # and include in the #include:
     # include<iostream>
     using namespace std;
     //The rest of the program can be identical to the above.

- 5. 哇

- 6. 函数声明是：
  int sum(int n1, int n2, int n3);
  //Returns the sum of n1, n2, and n3.
  函数定义是：
  int sum(int n1, int n2, int n3)
  {
    return (n1 + n2 + n3);
  }

- 7. 函数声明是：
```
double ave(int n1, double n2);
//Returns the average of n1 and n2.
```
函数定义是：
```
double ave(int n1, double n2)
{
    return ((n1 + n2)/2.0);
}
```

- 8. 函数声明是：
```
char positive_test(double number);
//Returns 'P' if number is positive.
//Returns 'N' if number is negative or zero.
```
函数定义是：
```
char positive_test(double number)
{
    if (number > 0)
        return 'P';
    else
        return 'N';
}
```

- 9. 假设函数带有参数定义，例如param1和param2。然后使用相应的参数arg1和arg2调用该函数。参数的值将“代入”相应的形式参数，arg1代入param1，arg2代入param2。然后在函数中使用形式参数。

- 10. 预定义（库）函数通常要求你#include一个头文件。对于程序员定义的函数，程序员将函数的代码放在包含程序主体的文件中，或放在另一个文件中以供编译并链接到主程序。

- 11. 
```
bool in_order(int n1, int n2, int n3)
{
    return ((n1 <= n2) && (n2 <= n3));
}
```

- 12. 
```
bool even(int n)
{
    return ((n % 2) == 0);
}
```

- 13. 
```
bool is_digit(char ch)
{
    return ('0' <= ch) && (ch <= '9');
}
```

- 14. 
```
bool is_root_of(int root_candidate, int number)
{
    return (number == root_candidate * root_candidate);
}
```

- 15. 注释说明函数返回什么值，并提供使用该函数所需的任何其他信息。

- 16. 过程抽象原则指出，应编写函数使其可以像黑盒一样使用。这意味着使用函数的程序员不需要查看函数定义的函数体来了解函数的工作原理。函数声明及其伴随注释应该是程序员使用该函数所需了解的全部内容。

- 17. 当我们说使用函数的程序员应该能够将函数视为黑盒时，我们的意思是程序员不需要查看函数定义的函数体来了解函数的工作原理。函数声明及其伴随注释应该是程序员使用该函数所需了解的全部内容。

- 18. 为了增强对程序的信心，你应该在已知正确答案的输入值上测试它。也许你可以用其他方式计算答案，例如铅笔和纸或手持计算器。

- 19. 是的，无论哪种情况函数都会返回相同的值，因此这两个定义在黑盒意义上是等价的。

- 20. 如果在函数定义中使用变量，应在函数定义的函数体中声明该变量。

- 21. 一切都会很好。程序将编译通过（假设其他一切都正确）。程序将运行（假设其他一切都正确）。程序运行时不会生成错误消息（假设其他一切都正确）。程序将给出正确的输出（假设其他一切都正确）。

- 22. 函数将工作正常。这就是全部答案，但这里有一些补充信息：形式参数`inches`是按值传递参数，如文中所述，因此它是一个局部变量。因此，实参的值不会被更改。

- 23. 函数声明是：
```
double read_filter();
//Reads a number from the keyboard. Returns the number
//read provided it is >= 0; otherwise returns zero.
```
函数定义是：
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

- 24. 函数调用只有一个参数，因此将使用只有一个形式参数的函数定义。

- 25. 函数调用有两个double类型的参数，因此将使用与有两个double类型参数的函数声明对应的函数（即第一个函数声明）。

- 26. 第二个参数是int类型，第一个参数在需要时会由C++自动转换为double类型，因此将使用与第一个参数为double类型、第二个参数为int类型的函数声明对应的函数（即第二个函数声明）。

- 27. 第二个参数是double类型，第一个参数在需要时会由C++自动转换为double类型，因此将使用与两个double类型参数的函数声明对应的函数（即第一个函数声明）。

- 28. 这无法实现（至少没有任何优雅的方法）。表示正方形披萨和圆形披萨的自然方式是相同的。每个都自然地表示为一个数字，对于圆形披萨是直径，对于正方形披萨是边长。在任一情况下，函数unitprice都需要有一个double类型的形式参数用于价格，以及一个int类型的形式参数用于大小（半径或边长）。因此，两个函数声明将具有相同数量和类型的形式参数。（具体来说，它们都将有一个double类型的形式参数和一个int类型的形式参数。）因此，编译器将无法决定使用哪个定义。你仍然可以通过定义两个函数来挫败这个邪恶披萨店的策略，但它们需要有不同的名称。

- 29. 单价的定义不执行任何输入或输出，因此不使用库iostream。在main函数中，我们需要using指令，因为cin和cout定义在iostream中，这些定义将cin和cout放在std命名空间中。

## 实践程序

实践程序通常可以通过一个直接应用本章所介绍编程原则的短程序来解决。

- 1. 一升是0.264179加仑。编写一个程序，读取用户汽车消耗的汽油升数和汽车行驶的英里数，然后输出汽车每加仑行驶的英里数。你的程序应允许用户随时重复此计算。定义一个函数来计算每加仑行驶的英里数。你的程序应使用全局定义的常量作为每加仑的升数。

- 2. 修改实践程序1中的程序，使其允许用户比较柴油发动机和汽油发动机，并获取由每种发动机驱动的汽车的输入数据。它还应说明哪种发动机更经济，假设两辆汽车的所有其他因素都相同。

- 3. 股票价格有时以美元的八分之一为单位报价；例如，297/8或891/2。编写一个程序，计算用户持有的某只股票的价值。程序要求输入拥有的股票股数、价格的整数美元部分和分数部分。分数部分应作为两个int值输入，一个为分子，一个为分母。然后程序输出用户持仓的价值。你的程序应允许用户随时重复此计算，并将包含一个函数定义，该函数有三个int参数，分别为价格的整数美元部分和构成分数部分的两个整数。该函数以double类型的单个数字返回一股股票的价格。

- 4. 编写一个程序来衡量过去一年的通货膨胀率。程序要求输入某项商品（如热狗或1克拉钻石）一年前和今天的价格。它将价格差除以一年前的价格来估算通货膨胀率。你的程序应允许用户随时重复此计算。定义一个函数来计算通货膨胀率。通货膨胀率应为double类型的值，以百分比形式给出比率，例如5.3表示5.3%。

