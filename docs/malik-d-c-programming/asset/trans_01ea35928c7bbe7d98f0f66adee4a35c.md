

int larger(int x, int y);
char larger(char first, char second);
double larger(double u, double v);
string larger(string first, string second);

例如，如果调用是 larger(5, 3)，则执行带有 int 参数的版本。如果调用是 larger('A', '9')，则执行带有 char 参数的版本，以此类推。

当对不同的数据集执行相同操作时，使用函数重载。当然，为了使函数重载正常工作，必须为每个函数提供单独的定义。

## 带默认参数的函数

> 注意 本节在第 10 章之前不需要。

本节讨论带默认参数的函数。回顾一下，当调用函数时，实际参数和形式参数的数量必须相同。C++ 对带默认参数的函数放宽了这一条件。你在函数名首次出现时（通常在原型中）指定默认参数的值。一般来说，带默认参数的函数适用以下规则：

- 如果未指定默认参数的值，则对该参数使用默认值。
- 所有默认参数都必须是函数的最右侧参数。
- 假设函数有多个默认参数。在函数调用中，如果未指定某个默认参数的值，则必须省略其右侧的所有参数。
- 默认值可以是常量、全局变量或函数调用。
- 调用者可以为任何默认参数指定非默认值。
- 不能将常量值作为默认值赋给引用参数。

考虑以下函数原型：

```
void funcExp(int t, char u, double v, char w = 'A', int x = 67,
             char y = 'G', double z = 78.34);
```

函数 funcExp 有七个参数。参数 w、x、y 和 z 是默认参数。如果在对函数 funcExp 的调用中未为 w、x、y 和 z 指定值，则使用它们的默认值。

假设你有以下语句：

```
int a, b;
char ch;
double d;
```

以下函数调用是合法的：

- 1. funcExp(a, b, d);
- 2. funcExp(a, 15, 34.6, 'B', 87, ch);
- 3. funcExp(b, a, 14.56, 'D');

在语句 1 中，使用 w、x、y 和 z 的默认值。在语句 2 中，w 的默认值被 'B' 替换，x 的默认值被 87 替换，y 的默认值被 ch 的值替换，z 的默认值被使用。在语句 3 中，w 的默认值被 'D' 替换，x、y 和 z 的默认值被使用。

以下函数调用是非法的：

- 1. funcExp(a, 15, 34.6, 46.7);
- 2. funcExp(b, 25, 48.76, 'D', 4567, 78.34);

在语句 1 中，因为省略了 w 的值，所以所有其他默认值也必须省略。在语句 2 中，因为省略了 y 的值，所以 z 的值也应该省略。

以下是带默认参数的非法函数原型：

- 1. void funcOne(int x, double z = 23.45, char ch, int u = 45);
- 2. int funcTwo(int length = 1, int width, int height = 1);
- 3. void funcThree(int x, int& y = 16, double z = 34);

在语句 1 中，因为第二个参数 z 是默认参数，所以 z 之后的所有其他参数也必须是默认参数。在语句 2 中，因为第一个参数是默认参数，所以所有参数都必须是默认参数。在语句 3 中，不能将常量值赋给 y，因为 y 是引用参数。

示例 6-19 进一步说明了带默认参数的函数。

## 示例 6-19

```cpp
#include <iostream>
#include <iomanip>
using namespace std;
int volume(int l = 1, int w = 1, int h = 1);
void funcOne(int& x, double y = 12.34, char z = 'B');

int main()
{
    int a = 23;
    double b = 48.78;
    char ch = 'M';

    cout << fixed << showpoint;
    cout << setprecision(2);

    cout << "Line 1: a = " << a << ", b = "
         << b << ", ch = " << ch << endl;    //Line 1
    cout << "Line 2: Volume = " << volume()   //Line 2
         << endl;
    cout << "Line 3: Volume = " << volume(5, 4) //Line 3
         << endl;
    cout << "Line 4: Volume = " << volume(34)   //Line 4
         << endl;
    cout << "Line 5: Volume = "                 //Line 5
         << volume(6, 4, 5) << endl;

    funcOne(a);                                 //Line 6
    funcOne(a, 42.68);                          //Line 7
    funcOne(a, 34.65, 'Q');                     //Line 8

    cout << "Line 9: a = " << a << ", b = "
         << b << ", ch = " << ch << endl;       //Line 9

    return 0;
}

int volume(int l, int w, int h)
{
    return l * w * h;                           //Line 10
}

void funcOne(int& x, double y, char z)
{
    x = 2 * x;
    cout << "Line 12: x = " << x << ", y = "    //Line 11
         << y << ", z = " << z << endl;         //Line 12
}
```

## 示例运行：

Line 1: a = 23, b = 48.78, ch = M
Line 2: Volume = 1
Line 3: Volume = 20
Line 4: Volume = 340
Line 5: Volume = 120
Line 12: x = 46, y = 12.34, z = B
Line 11: x = 92, y = 42.68, z = B
Line 12: x = 184, y = 34.65, z = Q
Line 9: a = 184, b = 48.78, ch = M

在本书的程序中，如所推荐的那样，函数 main 的定义放在任何用户定义函数的定义之前。因此，你必须仅在函数原型中（而非在函数定义中）为参数指定默认值，因为这必须在函数名首次出现时进行。

## 编程示例：对数字进行分类

在本示例中，我们使用函数重写从给定整数列表中确定奇数和偶数个数的程序。该程序最初在第 5 章中编写。

主要算法保持不变：

- 1. 将变量 zeros、odds 和 evens 初始化为 0。
- 2. 读取一个数字。
- 3. 如果数字是偶数，则递增偶数计数；如果数字也是零，则递增零计数；否则，递增奇数计数。
- 4. 对列表中的每个数字重复步骤 2 和 3。

程序的主要部分包括：初始化变量、读取并分类数字，然后输出结果。为了简化函数 main 并进一步说明参数传递，该程序包括：

- 一个名为 initialize 的函数，用于初始化变量，例如 zeros、odds 和 evens。
- 一个名为 getNumber 的函数，用于获取数字。
- 一个名为 classifyNumber 的函数，用于确定数字是奇数还是偶数（以及是否也是零）。该函数还会递增相应的计数。
- 一个名为 printResults 的函数，用于打印结果。

现在让我们逐一描述这些函数。

### initialize

函数 initialize 将变量初始化为其初始值。我们需要初始化的变量是 zeros、odds 和 evens。与之前一样，它们的初始值均为零。显然，此函数有三个参数。因为初始化这些变量的形式参数的值必须在函数外部传递，所以这些形式参数必须是引用参数。本质上，此函数是：

```
void initialize(int& zeroCount, int& oddCount, int& evenCount)
{
    zeroCount = 0;
    oddCount = 0;
    evenCount = 0;
}
```

### getNumber

函数 getNumber 读取一个数字，然后将此数字传递给函数 main。因为只需传递一个数字，所以此函数只有一个参数。此（void）函数的形式参数必须是引用参数，因为读取的数字在函数外部传递。本质上，此函数是：

```
void getNumber(int& num)
{
    cin >> num;
}
```

你也可以将函数 getNumber 编写为值返回函数。参见本编程示例末尾的注释。

### classifyNumber

函数 classifyNumber 确定数字是奇数还是偶数，如果数字是偶数，还会检查数字是否为零。它还会更新一些变量（zeros、odds 和 evens）的值。此函数需要知道要分析的数字；因此，必须将数字作为参数传递。因为此函数还会递增相应的计数，所以保存计数的变量（即在 main 中声明的 zeros、odds 和 evens）必须作为参数传递给此函数。因此，此函数有四个参数。

因为数字只会被分析而不会被修改，所以只需传递其值。因此，对应于此变量的形式参数是值参数。分析数字后，此函数会递增一些变量（zeros、odds 和 evens）的值。因此，对应于这些变量的形式参数必须是引用参数。分析数字并递增相应计数的算法与之前相同。此函数的定义是：

```
void classifyNumber(int num, int& zeroCount, int& oddCount,
                    int& evenCount)
{
    switch (num % 2)
    {
    case 0:
        evenCount++;
        if (num == 0)
            zeroCount++;
        break;
    case 1:
        oddCount++;
    } //end switch
} //end classifyNumber
```

### printResults

函数 printResults 打印最终结果。要打印结果（即 zeros、odds 和 evens 的数量），此函数必须能够访问在函数 main 中声明的变量 zeros、odds 和 evens 的值。因此，此函数有三个参数。因为此函数不会更改

