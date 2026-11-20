

## 示例 3-3

假设您有以下变量声明：

```cpp
int a, b;
double z;
char ch, ch1, ch2;
```

以下语句展示了提取运算符 >> 的工作原理。

| 语句 | 输入 | 内存中存储的值 |
|---|---|---|
| 1 `cin >> z >> ch >> a;` | 36.78B34 | z = 36.78, ch = 'B', a = 34 |
| 2 `cin >> z >> ch >> a;` | 36.78 B34 | z = 36.78, ch = 'B', a = 34 |
| 3 `cin >> a >> b >> z;` | 11 34 | a = 11, b = 34, 计算机等待下一个数字 |
| 4 `cin >> a >> z;` | 78.49 | a = 78, z = 0.49 |
| 5 `cin >> ch >> a;` | 256 | ch = '2', a = 56 |
| 6 `cin >> a >> ch;` | 256 | a = 256, 计算机等待变量 ch 的输入值 |
| 7 `cin >> ch1 >> ch2;` | A B | ch1 = 'A', ch2 = 'B' |

在语句 1 中，因为提取运算符 >> 的第一个右侧操作数是 z，它是一个 double 变量，从输入流中提取 36.78，并将值 36.78 存储在 z 中。接下来，'B' 被提取并存储在 ch 中。最后，34 被提取并存储在 a 中。语句 2 的工作原理类似。

在语句 3 中，11 存储在 a 中，34 存储在 b 中，但输入流没有足够的输入数据来填充每个变量。在这种情况下，计算机等待（等待，等待 ...）下一个输入被输入。在输入下一个值之前，计算机不会继续执行。

在语句 4 中，提取运算符 >> 的第一个右侧操作数是 int 类型的变量，输入为 78.49。对于 int 变量，在输入数字的数字后，读取在第一个空白字符或非数字字符处停止。因此，运算符 >> 将 78 存储到 a 中。>> 的下一个右侧操作数是变量 z，它是 double 类型。因此，运算符 >> 将值 .49 作为 0.49 存储到 z 中。

在语句 5 中，提取运算符 >> 的第一个右侧操作数是 char 变量，因此从输入流中提取第一个非空白字符 '2'。字符 '2' 存储在变量 ch 中。提取运算符 >> 的下一个右侧操作数是 int 变量，因此下一个输入值 56 被提取并存储在 a 中。

在语句 6 中，提取运算符 >> 的第一个右侧操作数是 int 变量，因此第一个数据项 256 从输入流中提取并存储在 a 中。现在计算机等待变量 ch 的下一个数据项。

在语句 7 中，'A' 存储到 ch1 中。提取运算符 >> 然后跳过空格，'B' 存储在 ch2 中。

注意 回顾在程序执行期间，输入字母等字符数据时，不需要输入字符周围的单引号。

如果输入流中的数据项多于程序所需的数据项，会发生什么情况？程序终止后，输入流中剩余的任何值都会被丢弃。在输入要处理的数据时，数据值应与输入语句中变量的数据类型对应。回顾在为 double 变量输入数字时，输入数字不必带有小数部分。如果输入数字是整数且没有小数部分，它会被转换为十进制值。但是，计算机不容忍任何其他类型的不匹配。例如，将 char 值输入到 int 或 double 变量中会导致严重错误，称为输入失败。输入失败将在本章后面讨论。

提取运算符在扫描输入流中的下一个输入时，会跳过空白字符（如空格和换行符）。但是，也有必须存储和处理这些字符的情况。例如，如果您以逐行方式处理文本，必须知道输入流中换行符的位置。如果不识别换行符的位置，程序将不知道一行在哪里结束、另一行在哪里开始。接下来的几个节将教您如何使用 get、ignore、putback 和 peek 等输入函数将数据输入到程序中。这些函数与数据类型 istream 相关联，称为 istream 成员函数。I/O 函数（如 get）通常称为流成员函数或流函数。

在学习本章中使用的 get、ignore、putback、peek 等输入函数及其他 I/O 函数之前，您需要先了解什么是函数以及它的工作原理。您将在第 6 章中详细学习函数，并学习如何编写自己的函数。

## 在程序中使用预定义函数

如在第 2 章中所述，函数（也称为子程序）是一组指令。当函数执行时，它会完成某项任务。如您在第 2 章中所见，函数 main 在运行程序时会自动执行。其他函数仅在被激活（即调用）时执行。C++ 自带大量已编写好的函数，称为预定义函数。在本节中，您将学习如何使用作为 C++ 系统一部分提供的一些预定义函数。本章后面，您将学习如何使用流函数执行特定的 I/O 操作。

回顾第 2 章，预定义函数被组织为一组库，称为头文件。特定的头文件可能包含多个函数。因此，要使用特定函数，您需要知道函数的名称以及一些其他内容，这些内容将在稍后说明。

一个非常有用的函数 pow（称为幂函数）可用于在程序中计算 x^y。即，pow(x, y) = x^y。例如，pow(2.0, 3.0) = 2.0^3.0 = 8.0，pow(4.0, 0.5) = 4.0^0.5 = √(4.0) = 2.0。在函数 pow 中使用的数字 x 和 y 称为函数 pow 的参数。例如，在 pow(2.0, 3.0) 中，参数为 2.0 和 3.0。

诸如 pow(2.0, 3.0) 这样的表达式称为函数调用，它会导致附加到预定义函数 pow 的代码执行，在此情况下计算 2.0^3.0。头文件 cmath 包含函数 pow 的规范。

要在程序中使用预定义函数，您需要知道包含函数规范的头文件的名称，并将该头文件包含到程序中。此外，您需要知道函数的名称、函数接受的参数数量以及每个参数的类型。您还必须了解函数将执行什么操作。例如，要使用函数 pow，必须包含头文件 cmath。函数 pow 有两个参数，它们是小数。该函数计算第一个参数的第二个参数次幂。（附录 F 描述了一些常用的头文件和预定义函数。）

以下示例中的程序说明了如何在程序中使用预定义函数。更具体地说，我们使用来自头文件 cmath 的一些数学函数，以及来自头文件 string 的字符串函数 length。请注意，函数 length 确定字符串的长度。

## 示例 3-4

```cpp
//How to use predefined functions.
//This program uses the math functions pow and sqrt to determine
//and output the volume of a sphere, the distance between two
//points, respectively, and the string function length to find
//the number of characters in a string.
//If the radius of the sphere is r, then the volume of the sphere
//is (4/3)*PI*r^3. If (x1,y1) is (x2,y2) are the coordinates of two
//points in the X-Y plane, then the distance between these points is
//sqrt((x2-x1)^2 + (y2-y1)^2).
#include <iostream>
#include <cmath>
#include <string>

using namespace std;
const double PI = 3.1416;
int main()
{
    double sphereRadius;
    double sphereVolume;
    double point1X, point1Y;
    double point2X, point2Y;
    double distance;
    string str;
    cout << "Line 7: Enter the radius of the sphere: "; //Line 7
    cin >> sphereRadius; //Line 8
    cout << endl; //Line 9
    sphereVolume = (4.0 / 3) * PI * pow(sphereRadius, 3); //Line 10
    cout << "Line 11: The volume of the sphere is: " << sphereVolume << endl << endl; //Line 11
    cout << "Line 12: Enter the coordinates of two " << "points in the X-Y plane: "; //Line 12
    cin >> point1X >> point1Y >> point2X >> point2Y; //Line 13
    cout << endl; //Line 14
    distance = sqrt(pow(point2X - point1X, 2) + pow(point2Y - point1Y, 2)); //Line 15
    cout << "Line 16: The distance between the points " << "(" << point1X << ", " << point1Y << ") and " << "(" << point2X << ", " << point2Y << ") is: " << distance << endl << endl; //Line 16
    str = "Programming with C++"; //Line 17
    cout << "Line 18: The number of characters, " << "including blanks, in \"" << str << "\" is: " << str.length() << endl; //Line 18
    return 0; //Line 19
}
```

示例运行：在此示例运行中，用户输入被遮阴。
第 7 行：输入球的半径：3
第 11 行：球的体积是：113.098
第 12 行：输入 X-Y 平面上两个点的坐标：4 7 9 -5
第 16 行：点 (4, 7) 和 (9, -5) 之间的距离是：13
第 18 行：包括空格在内的字符数，在 "Programming with C++" 中是：20

