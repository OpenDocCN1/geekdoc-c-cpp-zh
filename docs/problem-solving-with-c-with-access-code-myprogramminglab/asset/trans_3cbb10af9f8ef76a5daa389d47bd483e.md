

对 int 类型的常量进行转换并不会为你带来任何额外的能力。当你想要将 9 转换为 double 类型的值时，可以使用 9.0 而不是 `static_cast<double>(9)`。然而，如果除法仅涉及变量，那么类型转换可能是你唯一合理的选择。使用类型转换，我们可以重写之前的示例，使变量 `candy_per_person` 接收到正确的值 4.5，而不是 4.0；为此，我们需要做的唯一更改是将 `total_candy` 替换为 `static_cast<double>(total_candy)`，如下所示：

```
int total_candy, number_of_people;
double candy_per_person;
<The program somehow sets the value of total_candy to 9
and the value of number_of_people to 2.
It does not matter how the program does this.>
candy_per_person =
static_cast<double>(total_candy)/number_of_people;
```

注意代码中类型转换括号的位置。警告！你希望在除法之前进行类型转换，以便除法运算符作用于 double 类型的值。如果你等到除法完成后再进行转换，那么小数点后的数字已经丢失。如果你错误地将以下代码用作前面代码的最后一行，那么 `candy_per_person` 的值将是 4.0，而不是 4.5。

```
candy_per_person =
static_cast<double>(total_candy/number_of_people); // WRONG!
```

## 将 int 转换为 double 的函数

记法 `static_cast<double>` 可以作为预定义函数使用，它会将某种其他类型的值转换为 double 类型的值。例如，`static_cast<double>(2)` 返回 2.0。这称为类型转换。（类型转换可以用于 double 以外的类型，但在本书后面之前，我们将仅对 double 类型进行类型转换。）

## 语法

```
static_cast<double>(Expression_of_Type_int)
```

## 示例

```
int total_pot, number_of_winners;
double your_winnings;
...
your_winnings =
static_cast<double>(total_pot)/number_of_winners;
```

## 旧式类型转换

如前一节所讨论，使用 `static_cast<double>` 是执行类型转换的首选方式。然而，较旧版本的 C++ 使用了不同的类型转换记法。这种旧式记法只是将类型名称当作函数名来使用，因此 `double(9)` 返回 9.0。因此，如果 `candy_per_person` 是 `double` 类型的变量，且 `total_candy` 和 `number_of_people` 均为 `int` 类型的变量，那么以下两个赋值语句是等价的：

```
candy_per_person =
    static_cast<double>(total_candy)/number_of_people;
```

and

```
candy_per_person =
    double(total_candy)/number_of_people;
```

尽管 `static_cast<double>(total_candy)` 和 `double(total_candy)` 或多或少是等价的，但你应该使用 `static_cast<double>` 形式，因为 `double(total_candy)` 形式在较新版本的 C++ 中应被弃用。

## 陷阱：整数除法丢弃小数部分

在整数除法中，例如计算 11/2，很容易忘记 11/2 的结果是 5，而不是 5.5。结果是下一个更小的整数。例如，

```
double d;
d = 11/2;
```

在这里，除法使用整数除法进行；除法的结果是 5，然后将其转换为 `double`，再赋值给 `d`。不会生成小数部分。请注意，`d` 是 `double` 类型这一事实并不会改变除法结果。变量 `d` 接收的值是 5.0，而不是 5.5。

![](img/298fcbdcc3d8829b3c53e1cb0b8e9bd9_219_0.png)

## 自测练习

- 1. 确定以下每个算术表达式的值：

| sqrt(16.0) | sqrt(16) | pow(2.0, 3.0) |
| :--- | :--- | :--- |
| pow(2, 3) | pow(2, 3) | pow(1.1, 2) |
| abs(3) | abs(-3) | abs(0) |
| fabs(-3.0) | fabs(-3.5) | fabs(3.5) |
| ceil(5.1) | ceil(5.8) | floor(5.1) |
| floor(5.8) | pow(3.0, 2)/2.0 | pow(3.0, 2)/2 |
| 7/abs(-2) | (7 + sqrt(4.0))/3.0 | sqrt(pow(3, 2)) |

- 2. 将以下每个数学表达式转换为 C++ 算术表达式：

\(\sqrt{x + y}\)

\(x^{r+7}\)

\(\sqrt{area + fudge}\)

\(\frac{\sqrt{time + tide}}{nobody}\)

\(\frac{-b + \sqrt{b^2 - 4ac}}{2a}\)

\(|x - y|\)

- 3. 编写一个完整的 C++ 程序来计算并输出 PI 的平方根。PI 约为 3.14159。`const double PI` 在 `cmath` 中预定义。鼓励你使用这个预定义常量。

- 4. 编写并编译短程序以测试以下问题：

  - a. 确定你的编译器是否允许 `#include <iostream>` 出现在行中的任何位置，或者 `#` 是否需要与左边缘齐平。

  - b. 确定你的编译器是否允许 `#` 和 `include` 之间有空格。

## 4.3 程序员定义的函数

> 量身定制的西装总是比现成的更合身。
> 我的叔叔，裁缝

在上一节中，我们告诉你如何使用预定义函数。在本节中，我们告诉你如何定义自己的函数。

## 函数定义

你可以在程序主体所在的同一文件中定义自己的函数，也可以在单独的文件中定义，以便多个不同的程序可以使用这些函数。无论哪种情况，定义都是相同的，但目前，我们将假设函数定义将与程序主体在同一文件中。

显示 4.3 包含一个完整程序中的示例函数定义，演示了对函数的调用。该函数名为 `total_cost`。该函数接受两个参数——单个商品的价格和购买的商品数量。该函数返回按指定价格购买那么多商品的总成本（包括销售税）。该函数的调用方式与调用预定义函数的方式相同。程序员必须编写的函数描述要复杂一些。

函数描述分为两部分，称为函数声明和函数定义。函数声明（也称为函数原型）描述了如何调用函数。C++ 要求要么提供完整的函数定义

## 显示 4.3 函数定义

```
#include <iostream>
using namespace std;

double total_cost(int number_par, double price_par);
//Computes the total cost, including 5% sales tax,
//on number_par items at a cost of price_par each.

int main( )
{
    double price, bill;
    int number;

    cout << "Enter the number of items purchased: ";
    cin >> number;
    cout << "Enter the price per item $";
    cin >> price;

    bill = total_cost(number, price);

    cout.setf(ios::fixed);
    cout.setf(ios::showpoint);
    cout.precision(2);
    cout << number << " items at "
         << "$" << price << " each.\n"
         << "Final bill, including tax, is $"
         << bill
         << endl;

    return 0;
}

double total_cost(int number_par, double price_par)
{
    const double TAX_RATE = 0.05; //5% sales tax
    double subtotal;

    subtotal = price_par * number_par;
    return (subtotal + subtotal * TAX_RATE);
}
```

## 示例对话

Enter the number of items purchased: 2
Enter the price per item: $10.10
2 items at $10.10 each.
Final bill, including tax, is $21.21

或者函数声明出现在代码中函数被调用之前。
函数 `total_cost` 的函数声明在显示 4.3 顶部以彩色显示，并在此复现：

```
double total_cost(int number_par, double price_par);
```

函数声明告诉你编写函数调用所需了解的一切。它告诉你函数的名称，在此例中为 `total_cost`。它告诉你函数需要多少个参数以及参数应该是什么类型；在此例中，函数 `total_cost` 接受两个参数，第一个参数的类型是 `int`，第二个参数的类型是 `double`。标识符 `number_par` 和 `price_par` 称为形式参数。形式参数被用作一种空白或占位符，来代表参数。当你编写函数声明时，你不知道参数会是什么，因此你使用形式参数来代替参数。形式参数的名称可以是任何有效的标识符，但暂时我们将以 `_par` 结尾命名形式参数，以便更容易将它们与程序中的其他项目区分开来。请注意，函数声明以分号结尾。

函数声明中的第一个词指定了函数返回的值的类型。因此，对于函数 `total_cost`，返回值的类型是 `double`。

如你所见，显示 4.3 中的函数调用满足其函数声明给出的所有要求。让我们来看看。函数调用位于以下行中：

```
bill = total_cost(number, price);
```

函数调用是等号右侧的表达式。函数名是 `total_cost`，并且有两个参数：第一个参数的类型是 `int`，第二个参数的类型是 `double`，并且由于变量 `bill` 的类型是 `double`，看起来该函数返回 `double` 类型的值（确实如此）。所有这些细节都由函数声明决定。

编译器不在乎函数声明是否带有注释，但你应该始终包含一个注释，解释函数返回什么值。

## 函数声明

函数声明告诉你编写函数调用所需了解的一切。函数声明必须出现在代码中对尚未出现定义的函数的调用之前。函数声明通常放在程序主体之前。

