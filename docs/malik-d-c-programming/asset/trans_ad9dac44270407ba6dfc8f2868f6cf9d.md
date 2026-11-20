

int main()
{
   int count;
   for (count = 1; count <= 5; count++)
      test();
   return 0;
}

void test()
{
   static int x = 0;
   int y = 10;
   x = x + 2;
   y = y + 1;
   cout << "Inside test x = " << x << " and y = "
        << y << endl;
}

## Sample Run:

```
Inside test x = 2 and y = 11
Inside test x = 4 and y = 11
Inside test x = 6 and y = 11
Inside test x = 8 and y = 11
Inside test x = 10 and y = 11
```

在函数 test 中，x 是一个初始化为 0 的静态变量，y 是一个初始化为 10 的自动变量。函数 main 调用函数 test 五次。每次调用函数 test 时都会为变量 y 分配内存，并在函数退出时释放内存。因此，每次调用函数 test 时，它都会打印相同的 y 值。但是，因为 x 是静态变量，只要程序在执行，x 的内存就保持分配状态。变量 x 在第一次调用函数时只初始化一次为 0。随后对函数 test 的调用使用程序上次离开（执行）函数 test 时 x 的值。

因为静态变量的内存在函数调用之间保持分配，静态变量允许你在一次函数调用到另一次函数调用之间使用变量的值。即使你可以使用全局变量来在一次函数调用到另一次函数调用中使用某些值，静态变量的局部作用域也会阻止其他函数操纵其值。

## 调试：使用驱动程序和桩

在本章和前面的章节中，你学习了如何编写函数将问题分解为子问题，求解每个子问题，然后组合函数形成完整的程序以求得问题的解。一个程序可能包含多个函数。在复杂的程序中，通常，当编写一个函数时，会单独对其进行测试和调试。你可以编写一个单独的程序来测试该函数。用于测试函数的程序称为 **驱动程序**。例如，示例 6-15 中的程序包含用于将英尺和英寸的长度转换为米和厘米以及反之亦然的函数。在编写完整程序之前，你可以编写单独的驱动程序来确保每个函数都能正常工作。

有时，一个函数计算的结果需要在另一个函数中使用。在这种情况下，依赖于另一个函数的函数无法单独测试。例如，考虑下面确定填满游泳池所需时间的程序。

```cpp
#include <iostream>
#include <iomanip>

using namespace std;

const double GALLONS_IN_A_CUBIC_FOOT = 7.48;

double poolCapacity(double len, double wid, double dep);
void poolFillTime(double len, double wid, double dep,
                  double fRate, int& fTime);
void print(int fTime);

int main()
{
    double length, width, depth;
    double fillRate;
    int fillTime;

    cout << fixed << showpoint << setprecision(2);

    cout << "Enter the length, width, and the depth of the "
         << "pool (in feet): ";
    cin >> length >> width >> depth;
    cout << endl;

    cout << "Enter the rate of the water (in gallons per minute): ";
    cin >> fillRate;
    cout << endl;

    poolFillTime(length, width, depth, fillRate, fillTime);
    print(fillTime);

    return 0;
}
```

```cpp
double poolCapacity(double len, double wid, double dep)
{
    double volume;
    double poolWaterCapacity;

    volume = len * wid * dep;
    poolWaterCapacity = volume * GALLONS_IN_A_CUBIC_FOOT;

    return poolWaterCapacity;
}
```

```cpp
void poolFillTime(double len, double wid, double dep,
                  double fRate, int& fTime)
{
    double poolWaterCapacity;

    poolWaterCapacity = poolCapacity(len, wid, dep);
    fTime = static_cast<int> (poolWaterCapacity / fRate + 0.5);
}
```

```cpp
void print(int fTime)
{
    cout << "The time to fill the pool is approximately: "
         << fTime / 60 << " hour(s) and " << fTime % 60
         << " minute(s)." << endl;
}
```

## 示例运行：在此示例运行中，用户输入被遮阴。
```
Enter the length, width, and the depth of the pool (in feet): 30 15 10
Enter the rate of the water, (in gallons per minute): 100
The time to fill the pool is approximately: 5 hour(s) and 37 minute(s).
```

如你所见，该程序包含用于计算填满游泳池所需水量的函数 poolCapacity、用于计算填满游泳池所需时间的函数 poolFillTime 以及一些其他函数。现在，要计算填满游泳池所需的时间，你必须知道所需的水量以及水释放到池中的速率。因为函数 poolFillTime 需要函数 poolCapacity 的结果，所以函数 poolFillTime 无法单独测试。这是否意味着我们必须按特定顺序编写函数？不一定，尤其是当不同的人在程序的不同部分工作时。在这种情况下，我们使用函数桩。函数桩是未完全编码的函数。对于 void 函数，函数桩可能仅由函数头和一组空花括号 {} 组成，而对于值返回函数，它可能仅包含一个带有合理且易于使用的返回值的 return 语句。例如，函数 poolCapacity 的函数桩可以是：

```cpp
double poolCapacity(double len, double wid, double dep)
{
    return 1000.00;
}
```

这允许在编写程序时调用函数 poolCapacity。最终，函数 poolCapacity 的桩将被替换为根据参数值正确计算填满游泳池所需水量的函数。与此同时，函数桩允许继续调用函数 poolCapacity 的程序其他部分的工作。

因为桩看起来很像一个可行的函数，所以必须以能够提醒你将其替换为实际定义的方式对其进行适当文档化。如果你忘记将桩替换为实际定义，程序将生成错误的结果，有时这可能会令人尴尬。

在查看一些编程示例之前，关于函数的另一个概念值得一提：函数重载。

## 函数重载：简介

在 C++ 程序中，多个函数可以具有相同的名称。这称为函数重载，或重载函数名。在说明重载函数的规则之前，让我们定义以下内容：

如果两个函数都具有以下特征，则认为它们具有不同的形式参数列表：

- 不同数量的形式参数，或
- 相同数量的形式参数，且按列出顺序排列的形式参数的数据类型在至少一个位置上不同。

例如，考虑以下函数头：

```
void functionOne(int x)
void functionTwo(int x, double y)
void functionThree(double y, int x)
int functionFour(char ch, int x, double y)
int functionFive(char ch, int x, string name)
```

这些函数都具有不同的形式参数列表。

现在考虑以下函数头：

```
void functionSix(int x, double y, char ch)
void functionSeven(int one, double u, char firstCh)
```

函数 functionSix 和 functionSeven 都有三个形式参数，且对应参数的数据类型相同。因此，这些函数具有相同的形式参数列表。请注意，检查的是数据类型，而不是参数名或返回类型。

要重载函数名，函数的任何两个定义都必须具有不同的形式参数列表。

**函数重载：** 创建多个具有相同名称的函数。

函数的 **签名** 由函数名及其形式参数列表组成。如果两个函数具有不同的名称或不同的形式参数列表，则它们具有不同的签名。（请注意，函数的签名不包括函数的返回类型。）

如果函数名被重载，则该集合中的所有函数都具有相同的名称。因此，重载集中的所有函数都必须具有不同的形式参数列表。因此，以下函数头正确重载了函数 `functionXYZ`：

```
void functionXYZ()
void functionXYZ(int x, double y)
void functionXYZ(double one, int y)
void functionXYZ(int x, double y, char ch)
```

考虑以下用于重载函数 `functionABC` 的函数头：

```
void functionABC(int x, double y)
int functionABC(int x, double y)
```

这两个函数头都有相同的名称和相同的形式参数列表。因此，用于重载函数 `functionABC` 的这些函数头是不正确的。在这种情况下，编译器将生成语法错误。（请注意，这些函数头的返回类型不同。）

如果函数被重载，则在调用该函数时，函数的形式参数列表决定执行哪个函数。

![](img/aa84ba351d82a9d82a66bc1df372151c_464_0.png)

假设你需要编写一个函数来确定两个项目中的较大者。这两个项目可以是整数、浮点数、字符或字符串。你可以按以下方式编写几个函数：

```
int larger(int x, int y);
char largerChar(char first, char second);
double largerDouble(double u, double v);
string largerString(string first, string second);
```

函数 `largerInt` 确定两个整数中的较大者；函数 `largerChar` 确定两个字符中的较大者，依此类推。所有这些函数都执行类似的操作。与其给这些函数起不同的名称，不如为每个函数使用相同的名称——例如 `larger`——也就是说，你可以重载函数 `larger`。因此，你可以将之前的函数原型简单地写为：

