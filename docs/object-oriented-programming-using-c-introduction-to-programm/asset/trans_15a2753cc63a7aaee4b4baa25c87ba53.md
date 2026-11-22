

变量。例如，假设你声明了一个名为 someMoney 的 double 和一个名为 cash 的引用。当你编写以下语句时，someMoney 和 cash 引用同一个变量：

```
double someMoney;
double &cash = someMoney;
```

这些语句之后，对 cash 的任何更改都会修改 someMoney，对 someMoney 的任何更改都会改变 cash。如果你给 cash 或 someMoney 赋值，两者都保持相同的值。

你也可以通过在 & 和引用之间插入空格来声明引用变量：double& doughy。如果你把 dough 视为“double 类型引用”或“double 类型地址”，这种格式就很合理。

引用变量与指针不同。引用变量引用与变量相同的内存地址，而指针保存变量的内存地址。引用变量与指针之间有两个主要区别：

- 指针更灵活。
- 引用变量更易于使用。

指针更灵活，因为它们可以存储任何正确类型变量的地址。你通过在数据类型后、指针名称前放置星号来声明指向变量的指针。你通过在要将其地址存储在指针中的变量名称前插入 & 来给指针赋值。如果你声明一个名为 ptr 的整型指针，然后声明三个名为 x、y 和 z 的整数，你可以将这三个整数中任何一个的地址赋给 ptr。例如，图 6-25 中的每条语句都是合法语句。

你不能总是用引用变量替代指针。指针更灵活。指针更易于使用。在第 5 章中，你学到可以对指针进行算术运算，使用指针引用变量，并更改内存地址。

```
int* ptr;
int x = 4, y = 12, z = 35;
ptr = &x;
cout << *ptr << endl; // output is 4
ptr = &y;
cout << *ptr << endl; // output is 12
ptr = &z;
cout << *ptr << endl; // output is 35
```

图 6-25 使用指针保存不同的值

图 6-25 显示，当你想要使用指针中存储的值（例如，显示它）时，必须使用星号来解引用指针，或者使用它所指向的值，而不是它持有的地址。

## 将变量地址传递给引用变量

引用变量比指针更易于使用，因为你不需要任何额外的标点符号来处理它们的值。你通过在变量名称前放置 & 来声明引用变量。你通过使用另一个变量的名称来给引用变量赋值。然后通过使用变量的名称来访问引用中的值。例如，图 6-26 显示显示引用变量值的语句。

```
int x = 4, y = 12, z = 35;
int &ref = x;
cout << ref << endl; // output is 4
ref = y;
cout << ref << endl; // output is 12
ref = z;
cout << ref << endl; // output is 35
```

图 6-26 使用引用

当你想要将变量的地址传递给函数时，使用引用变量可能比使用指针更容易，这样可以让函数更改变量的内存位置，并节省创建副本的开销。要处理引用变量中存储的值，你不需要星号表示法。

> TIP 你必须在声明引用变量时为其赋值。以下是非法的：
> int &badReference; // 没有赋值 - 非法

图 6-27 显示了一个调用 getResults() 函数的程序，该函数的作用与图 6-24 中的函数相同。在这个程序中，getResults() 函数已被重写，以接受两个引用作为被除数和模数，取代原始版本中的两个指针。请注意此版本与图 6-24 中版本之间的以下差异：

- 在函数原型中，& 用于替代星号。
- 在函数调用中，变量名称不带地址运算符使用。
- 在 getResults() 函数头中，& 用于替代星号。
- 在 getResults() 函数内的赋值语句中，持有结果的变量不需要任何标点符号。

```
#include<iostream>
using namespace std;
int main()
{
    int a = 19, b = 7, dividend, modulus;
    void getResults(int, int, int&, int&);
    getResults(a, b, dividend, modulus);
    cout << "Dividend is " << dividend << " and modulus is " <<
        modulus << endl;
    return 0;
}
void getResults(int num1, int num2, int oneAddress,
    int anotherAddress)
{
    oneAddress = num1 / num2;
    anotherAddress = num1 % num2;
}
```

图 6-27 在函数中使用引用变量

当你将变量的地址传递给函数时，无论是使用指针还是引用，函数对变量所做的任何更改也会更改调用函数中的实际变量，从而消除了返回值的需要。此外，函数不再需要创建变量的副本。然而，传递地址是一把双刃剑。接收地址的函数可能会更改变量——但有时你可能不希望变量被更改。要传递地址（从而消除变量副本）并仍然保护变量不被更改，你可以将引用作为常量传递。

> **提示** 虽然你可以将引用作为常量传递给函数（确保值在函数内不会被更改），但程序员并不经常费心使用这个额外的修饰符。在 C++ 语言中（它早于 C#），const 修饰符被使用得更频繁。C# 程序员倾向于依赖编译器的智能。不允许函数更改不应更改的参数，有助于最小权限原则。这一编程原则指出，你应该只给予进程完成其工作所需的权限。你应该采用你的主管或讲师偏好的风格。

图 6-28 显示了一个完整的程序，该程序声明并调用了一个使用常量引用的函数。该函数名为 computeDiscountedPrice()，对超过 $100 的价格计算 20% 的折扣，对 $100 或以下的价格计算 10% 的折扣。当 main() 部分向函数传递两个参数时，两者都是地址，但 price 变量作为常量传递；它不会被函数更改。传递 price 的地址消除了创建变量副本的必要性，但函数中的 price 是不可更改的，从而消除了可能的错误。priceAfterDiscount 的地址不是作为常量传递的；其内容应该并且将由 computeDiscountedPrice() 函数更改。图 6-29 显示了程序的典型执行情况。

```
#include<iostream>
using namespace std;
int main()
{
    double price, priceAfterDiscount;
    void computeDiscountedPrice(const double&, double&);
    cout << "Enter the price of the item ";
    cin >> price;
    computeDiscountedPrice(price, priceAfterDiscount);
    cout << "The original price is $ " << price << endl;
    cout << "Your final price after discount is $ " <<
    priceAfterDiscount << endl;
    return 0;
}
void computeDiscountedPrice(const double& itemPrice,
double result)
{
    const double CUT_OFF = 100.00;
    const double HIGH_DISCOUNT = 0.80;
    const double LOW_DISCOUNT = 0.90;
    if(itemPrice > CUT_OFF)
        result = itemPrice * HIGH_DISCOUNT;
    else
        result = itemPrice * LOW_DISCOUNT;
}
```

图 6-28 将常量引用用作函数参数

![](img/931ae0131a3043a96531f0f62c6ccd8c_280_0.png)

图 6-29 图 6-28 中程序的典型执行情况

> **提示** 单次将单个变量的引用传递所节省的时间和内存微乎其微。但是，如果在传递许多包含多个字段的大对象时应用相同的技术，时间和内存节省是显著的。

在图 6-28 的程序中，如果你从 computeDiscountedPrice() 的声明和头部都删除了 const 修饰符，你将不会注意到任何差异，在

