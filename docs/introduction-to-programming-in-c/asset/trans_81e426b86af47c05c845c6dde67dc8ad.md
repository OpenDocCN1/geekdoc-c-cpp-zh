

```cpp
cin >> a >> b;
if (!cin.eof())
    if (cin.good())
        cout << "Your input values are " << a << " and "
             << b << endl;
    else
        cout << "One or more invalid input values." << endl;
cout << "Program terminating." << endl;
return 0;
}
```

下面的程序运行中输入了两个有效的输入值。

```
Enter two numeric values, following each by <Enter> 123
345
Your input values are 123 and 345
Program terminating.
```

下面的程序执行包含一个无效的输入值，如所示。这个错误值无法由所示的程序过程具体识别。

```
Enter two numeric values, following each by <Enter> 12e
One or more invalid input values.
Program terminating.
```

请注意，此程序也可以使用复合 if 语句而不是嵌套 if 语句来表达，如下所示

```
#include <iostream>
using namespace std;
void main () {
    double a, b;
    cout << "Enter two numeric values, following each by <Enter> ";
    cin >> a >> b;
    if (!cin.eof() && cin.good())
        cout << "Your input values are " << a << " and " << b << endl;
    else
        cout << "One or more invalid or unexpected input values."
             << endl;
    cout << "Program terminating." << endl;
    return 0;
}
```

此程序实际上不需要复合条件子句的改进，该子句用于测试 cin.eof() 和 cin.good() 各自报告的状态。对于此程序，只需测试 cin 对象即可完成充分的测试，如下所示。

```
#include <iostream>
using namespace std;
int main () {
    double a, b;
    cout << "Enter two numeric values, following each by <Enter> ";
    cin >> a >> b;
    if (cin)
    cout << "Your input values are " << a << " and "
    << b << endl;
    else
    cout << "One or more invalid or unexpected input values."
    << endl;
    cout << "Program terminating." << endl;
    return 0;
}
```

## 4.7 从错误输入数据值中恢复

如果程序继续运行绝对需要两个输入数据值，程序员应调用 cin.clear() 来清除程序的输入区域（也称为缓冲区），以及输入标志，包括 eof 标志和 good 标志。然后，程序应向用户提供提示，询问用户是否希望继续。可以要求用户输入 1 表示是，或任何其他数值表示否。我们将稍微增强此程序，以允许第二轮用户输入和测试。然而，这不是最通用的解决方案，最通用的解决方案将涉及 for 或 while 语句来处理和测试输入。

```
#include <iostream>
using namespace std;
int main () {
double a, b;
cout << "Enter two numeric values, following each by <Enter> ";
cin >> a >> b;
if (!cin.eof() && b && cin.good())
cout << "Your input values are " << a << " and "
<< b << endl;
else
{cout << "One or more invalid input values." << endl;
cout << "Please re-enter your input data values." << endl;
cin.clear();
cin >> a >> b;
if (!cin.eof() && b && cin.good())
cout << "Your input values are " << a << " and "
<< b << endl;
if (!cin.eof() && !cin.good())
{cout << "One or more invalid input values." << endl; }
cout << "Program terminating." << endl;
return 0;
}
```

此程序说明了一种非常重要的做法，即我们绝不应该强迫用户提供适当的输入值。如果用户希望在第二次或后续输入时终止程序，应允许其这样做。

## 4.8 使用 while 处理多次用户输入数据

此时，我们通过将迭代和 while 语句纳入输入整数值的管理，进一步深入使用 C++ 主要输入。在以下程序中，while 标题的条件子句包含一次 cin >> 语法，后跟逗号（,）运算符以及一个测试用户输入数据有效性的复合条件子句。该程序通过在条件子句中使用单个 cin>> 语句，一次接受用户输入的一系列整数。这种结构表明，条件子句可以包含除条件子句以外的子句，只要圆括号范围内的最后一个子句是条件子句即可。

```
#include <iostream>
using namespace std;
int main () {
 int ino, ct = 0, sum = 0;
 cout << "Enter a list of integers, hitting <Enter> after each." << endl;
 cout << "Enter control-z at the end of the list." << endl;
 while (cin >> ino, !cin.eof() && cin.good())
 {
 sum += ino;
 ++ct;
 cout << "Running sum = " << sum << " running count = "
 << ct << " running average = " << (double) sum/ct
 << endl; }
 if (!cin.eof())
 cout << "Invalid input" << endl;
 cout << "Program terminating" << endl;
 return 0;
}
```

下面的程序运行时执行显示显示了用户输入整数值 1、2、3 和 4 的结果。

```
Enter a list of integers, hitting <Enter> after each.
Enter control-z at the end of the list.
1
Running sum = 1 running count = 1 running average = 1
2
Running sum = 3 running count = 2 running average = 1.5
3
Running sum = 6 running count = 3 running average = 2
4
Running sum = 10 running count = 4 running average = 2.5
^z
Program terminating
```

在每次通过 while 语句标题接受用户输入后，程序完成对条件子句的测试。如果测试结果为 true，程序继续执行 while 语句的作用域，在其中增加运行总和并递增计数，然后按转换指示显示运行总和、运行计数和浮点平均值。如果测试结果为 false，程序继续执行 while 语句作用域终止后的 if 语句。该语句测试退出 while 是否是由于输入了用户的系统 EOF 值（Control-Z 或 Control-D，取决于用户平台是基于 Windows 还是基于 UNIX）。如果用户没有在 cin >> 中输入 EOF，该语句默认假设 while 是因为用户输入了无效（即非整数）数据而终止，并生成消息 Invalid input。

注意：此程序只需要三个变量：一个用于处理当前输入变量（ino），一个用于处理总和（sum），一个用于处理输入值的计数（ct）。许多初次编程的人倾向于为每个输入值编程一个变量。如果输入值都是相同类型，如本程序中（全是整数），并且将在程序运行过程中连续处理且彼此之间没有重叠，则它们都可以通过同一个变量传递，即 ino。另一方面，在变量将在程序运行过程中逐渐产生值的情况下，例如总和或计数，这些值分别单独维护在各个变量中，如上述程序所示。

上述程序可以重写，以便在用户输入所有数据并在用户输入 Control-Z 终止程序运行后，生成一组答案。要实现此更改，需要完成几件事。其中一些更改很明显，但其他更改可能出乎意料。

第一个更改很明显，即将 cout 语句从 while 循环的作用域移动到程序末尾。接下来，程序必须确定导致其到达程序末尾的情况。要么用户输入了 Control-Z 以正常终止，要么用户输入了无效数据。

第一种情况是正常终止，程序可以继续显示用户输入的最终总和、计数和平均值。如果用户在程序打开键盘以供输入后立即输入 Control-Z 而没有输入任何有效数据，则此情况有一个小复杂之处。在这种情况下，计数将为零，我们无法计算平均值，因为这涉及除以零。在这种情况下，程序需要显示一条警告消息，指出尝试了除以零操作。

第二种情况是因为用户输入了无效数据。无效数据可能由一串非数字字符组成，也可能只是数字字符串中包含的一个无效字符。在这种情况下，下面的程序只是显示一条消息来通知用户无效数据，然后终止。这对用户不够体贴，因为它不允许用户看到他到目前为止输入的有效数据的结果。程序可以重写以向用户显示这些结果。我们将把这一额外要求留给学生作为练习。

