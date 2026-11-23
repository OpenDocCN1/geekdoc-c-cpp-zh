

## 显示 4.18 重载函数名（第 1 部分，共 2 部分）

```cpp
//Determines whether a round pizza or a rectangular pizza is the best buy.
#include <iostream>
double unitprice(int diameter, double price);
//Returns the price per square inch of a round pizza.
//The formal parameter named diameter is the diameter of the pizza
//in inches. The formal parameter named price is the price of the pizza.
double unitprice(int length, int width, double price);
//Returns the price per square inch of a rectangular pizza
//with dimensions length by width inches.
//The formal parameter price is the price of the pizza.
int main( )
{
    using namespace std;
    int diameter, length, width;
    double price_round, unit_price_round,
           price_rectangular, unit_price_rectangular;
    cout << "Welcome to the Pizza Consumers Union.\n";
    cout << "Enter the diameter in inches"
         << " of a round pizza: ";
    cin >> diameter;
    cout << "Enter the price of a round pizza: $";
    cin >> price_round;
    cout << "Enter length and width in inches\n"
         << " of a rectangular pizza: ";
    cin >> length >> width;
    cout << "Enter the price of a rectangular pizza: $";
    cin >> price_rectangular;
    unit_price_rectangular =
           unitprice(length, width, price_rectangular);
    unit_price_round = unitprice(diameter, price_round);
    cout.setf(ios::fixed);
    cout.setf(ios::showpoint);
    cout.precision(2);
    cout << endl
         << "Round pizza: Diameter = "
         << diameter << " inches\n"
```

## 显示 4.18 重载函数名（第 2 部分，共 2 部分）

```cpp
48     << "Rectangular pizza: Width = "
49     << width << " inches\n"
50     << "Price = $" << price_rectangular
51     << " Per square inch = $" << unit_price_rectangular
52     << endl;
53
54     if (unit_price_round < unit_price_rectangular)
55         cout << "The round one is the better buy.\n";
56     else
57         cout << "The rectangular one is the better buy.\n";
58
59     cout << "Buon Appetito!\n";
60     return 0;
61 }
62
63 double unitprice(int diameter, double price)
64 {
65     const double PI = 3.14159;
66
67     double radius, area;
68
69     radius = diameter/static_cast<double>(2);
70     area = PI * radius * radius;
71     return (price/area);
72 }
73
74 double unitprice(int length, int width, double price)
75 {
76     double area = length * width;
77     return (price/area);
```

## 示例对话

欢迎来到披萨消费者联盟。
请输入圆形披萨的直径（英寸）：10
请输入圆形披萨的价格：$8.50
请输入矩形披萨的长和宽（英寸）：6 4
请输入矩形披萨的价格：$7.55
圆形披萨：直径 = 10 英寸
价格 = $8.50 每平方英寸 = $0.11
矩形披萨：长 = 6 英寸
矩形披萨：宽 = 4 英寸
价格 = $7.55 每平方英寸 = $0.31
圆形披萨更划算。
祝用餐愉快！

## 自动类型转换

假设你的程序中出现了以下函数定义，并且你没有重载函数名 mpg（因此这是名为 mpg 的函数的唯一定义）。

```cpp
double mpg(double miles, double gallons)
//Returns miles per gallon.
{
    return (miles/gallons);
}
```

如果你用 int 类型的参数调用函数 mpg，那么 C++ 会自动将任何 int 类型的参数转换为 double 类型的值。因此，以下代码将在屏幕上输出 22.5 英里/加仑：

```cpp
cout << mpg(45, 2) << " miles per gallon";
```

C++ 将 45 转换为 45.0，将 2 转换为 2.0，然后执行除法 45.0/2.0 以获得返回值，结果为 22.5。

## 重载与类型转换的交互

如果一个函数需要 double 类型的参数，而你给它一个 int 类型的参数，C++ 会自动将 int 参数转换为 double 类型的值。这非常有用且自然，以至于我们几乎不会去想它。然而，重载可能会干扰这种自动类型转换。

现在，假设你（不明智地）重载了函数名 mpg，因此你的程序还包含了以下 mpg 的定义（以及前面的那个）：

```cpp
int mpg(int goals, int misses)
//Returns the Measure of Perfect Goals
//which is computed as (goals - misses).
{
    return (goals - misses);
}
```

在包含这两个 mpg 函数名定义的程序中，以下代码将（不幸的是）输出 43 英里/加仑（因为 43 等于 45 - 2）：

```cpp
cout << mpg(45, 2) << " miles per gallon";
```

当 C++ 看到函数调用 mpg(45, 2)（它有两个 int 类型的参数）时，C++ 首先查找具有两个 int 类型形式参数的 mpg 函数定义。如果找到这样的函数定义，C++ 将使用该函数定义。除非这是找到匹配函数定义的唯一方法，否则 C++ 不会将 int 参数转换为 double 类型的值。

mpg 示例说明了关于重载的另一点。你不应该为两个不相关的函数使用相同的函数名。这种对函数名的粗心使用必然最终会产生混淆。

## 自测练习

24. 假设你有两个函数定义，其函数声明如下：

```cpp
double score(double time, double distance);
int score(double points);
```

在以下函数调用中，将使用哪个函数定义，为什么会使用该定义？（x 是 double 类型。）

```cpp
final_score = score(x);
```

25. 假设你有两个函数定义，其函数声明如下：

```cpp
double the_answer(double data1, double data2);
double the_answer(double time, int count);
```

在以下函数调用中，将使用哪个函数定义，为什么会使用该定义？（x 和 y 是 double 类型。）

```cpp
x = the_answer(y, 6.0);
```

26. 假设你有两个函数定义，其函数声明如自测练习 25 所示。在以下函数调用中，将使用哪个函数定义，为什么会使用该定义？

```cpp
x = the_answer(5, 6);
```

27. 假设你有两个函数定义，其函数声明如自测练习 25 所示。在以下函数调用中，将使用哪个函数定义，为什么会使用该定义？

```cpp
x = the_answer(5, 6.0);
```

28. 这个问题与编程示例“修订版披萨购买程序”有关。假设那个总是试图愚弄顾客的邪恶披萨店引入了正方形披萨。你能否重载函数 unitprice，使其既能计算正方形披萨的每平方英寸价格，也能计算圆形披萨的每平方英寸价格？为什么或为什么不能？

29. 查看显示 4.18 中的程序。main 函数包含 using 指令：

```cpp
using namespace std;
```

为什么方法 unitprice 不包含这个 using 指令？

## 章节摘要

- 设计程序算法的一个良好攻坚计划是将要完成的任务分解为几个子任务，然后将每个子任务分解为更小的子任务，依此类推，直到子任务足够简单，可以轻松实现为 C++ 代码。这种方法称为自顶向下设计。

- 返回值的函数就像一个小程序。传递给函数的参数充当这个“小程序”的输入，返回的值就像这个“小程序”的输出。

- 当程序的一个子任务接受一些值作为输入并产生一个单一值作为其唯一结果时，该子任务可以实现为一个函数。

- 函数应定义为可以作为黑盒使用。使用函数的程序员不需要知道函数编码的任何细节。程序员只需要知道函数声明和描述返回值的伴随注释。这条规则有时称为 **过程抽象原则**。

- 在函数定义中声明的变量据说是 **局部于函数** 的。

- 全局命名常量使用 `const` 修饰符声明。全局命名常量的声明通常放在程序开头，位于 `#include` 指令之后、函数声明之前。

- 按值传递的形式参数（本章讨论的唯一一种形式参数）是局部于函数的变量。偶尔，将形式参数用作局部变量是有用的。

- 当你有两个或多个相同函数名的函数定义时，这称为 **重载** 函数名。当你重载函数名时，函数定义必须具有不同数量的形式参数或某些不同类型的形式参数。

## 自测练习答案

| 1. 4.0 | 4.0 | 8.0 |
| --- | --- | --- |
| 8.0 | 8.0 | 1.21 |
| 3 | 3 | 0 |
| 3.0 | 3.5 | 3.5 |
| 6.0 | 6.0 | 5.0 |
| 5.0 | 4.5 | 4.5 |
| 3 | 3.0 | 3.0 |

