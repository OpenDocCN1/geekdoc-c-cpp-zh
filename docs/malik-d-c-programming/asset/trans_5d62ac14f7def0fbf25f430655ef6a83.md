

int secret(int a, int b)
{
    int d;
    d = a + b;
    b = a * d;
    return b;
}

void func(int x, int& y)
{
    int val1, val2;
    val1 = x + y;
    val2 = x * y;
    y = val1 + val2;
    cout << val1 << " " << val2 << " " << val2 << endl;
}

- 30. 考虑以下程序：(6, 7, 8)

```cpp
#include <iostream>
#include <cmath>
#include <iomanip>
using namespace std;
void traceMe(double x, double y);
int main()
{
    double one, two;
    cout << "Enter two numbers: ";
    cin >> one >> two;
    cout << endl;
    traceMe(one, two);
    traceMe(two, one);
    return 0;
}
```

```cpp
void traceMe(double x, double y)
{
    double z;
    if (x != 0)
        z = sqrt(y) / x;
    else
    {
        cout << "Enter a nonzero number: ";
        cin >> x;
        cout << endl;
        z = floor(pow(y, x));
    }
    cout << fixed << showpoint << setprecision(2);
    cout << x << ", " << y << ", " << z << endl;
}
```

- a. 如果输入是 3 625，输出是什么？
- b. 如果输入是 24 1024，输出是什么？
- c. 如果输入是 0 196，输出是什么？

- 31. 练习 30 中的函数 traceMe 输出 x、y 和 z 的值。修改此函数的定义，使其不再打印这些值，而是将这些值发送回调用环境，由调用环境打印这些值。(6, 7, 8)

- 32. 在练习 30 中，确定每个标识符的作用域。(9)

- 33. 以下代码片段的输出是什么？(9)

```cpp
int alpha = 5;
int beta = 10;

if (beta >= alpha)
{
    int alpha;
    int temp;

    alpha = 20;
    temp = beta - alpha;
    beta = beta * temp;
    cout << beta << " " << beta << endl;
}
cout << alpha << " " << beta << endl;
```

- 34. 考虑以下程序。其精确输出是什么？显示每行执行后变量的值，如示例 6-14 所示。(6, 7, 8)

```cpp
#include <iostream>
using namespace std;
void funOne(int& a);
int main()
{
    int num1, num2;

    num1 = 10;              //Line 1
    num2 = 20;              //Line 2
    cout << "Line 3: In main: num1 = " << num1
         << ", num2 = " << num2 << endl;   //Line 3
    funOne(num1);           //Line 4
    cout << "Line 5: In main after funOne: num1 = "
         << num1 << ", num2 = " << num2 << endl;   //Line 5
    return 0;               //Line 6
}

void funOne(int& a)
{
    int x = 12;
    int z;
    z = a + x;              //Line 7
    cout << "Line 8: In funOne: a = " << a
         << ", x = " << x
         << ", and z = " << z << endl;   //Line 8
    x = x + 5;              //Line 9
    cout << "Line 10: In funOne: a = " << a
         << ", x = " << x
         << ", and z = " << z << endl;   //Line 10
    a = a + 8;              //Line 11
    cout << "Line 12: In funOne: a = " << a
         << ", x = " << x
         << ", and z = " << z << endl;   //Line 12
}
```

- 35. 以下程序的输出是什么？(11)

```cpp
#include <iostream>
using namespace std;
void tryMe(int& v);
int main()
{
    int x = 8;
    for (int count = 1; count < 5; count++)
        tryMe(x);
    return 0;
}

void tryMe(int& v)
{
    static int num = 2;

    if (v % 2 == 0)
    {
        num++;
        v = v + 3;
    }
    else
    {
        num--;
        v = v + 5;
    }
    cout << v << " " << num << endl;
}
```

- 36. 什么是函数签名？(13)

- 37. 考虑以下函数原型：
`void funcDefaultParam(double x = 7.3, int y = 4, string z = "**");`
以下哪个函数调用是正确的？(14)

- a. funcDefaultParam();
- b. funcDefaultParam(2.8);
- c. funcDefaultParam(3.2, 0, "h");
- d. funcDefaultParam(9.2, "**");
- e. funcDefaultParam(7, 3);

- 38. 考虑以下函数定义：
`void defaultParam(int num1, int num2 = 7, double z = 2.5)`

```cpp
void defaultParam(int num1, int num2 = 7, double z = 2.5)
{
    int num3;
    num1 = num1 + static_cast<int>(z);
    z = num2 + num1 * z;
    num3 = num2 - num1;
    cout << "num3 = " << num3 << endl;
}
```

以下函数调用的输出是什么？(14)

- a. defaultParam(7);
- b. defaultParam(8, 2);
- c. defaultParam(0, 1, 7.5);
- d. defaultParam(1, 2, 3.0);

## 编程练习

- 1. a. 编写一个程序，使用示例 6-6（回文）中给出的函数 isPalindrome。在以下字符串上测试你的程序："madam", "abba", "22", "67876", "444244", 和 "trymeumyrt"。

- b. 修改示例 6-6 中的函数 isPalindrome，以便在判断字符串是否为回文时忽略大小写，即大写和小写字母被视为相同。

- 2. 编写一个带返回值的函数 isVowel，如果给定字符是元音，则返回 true，否则返回 false。

- 3. 编写一个程序，提示用户输入一系列字符，并输出元音字母的数量。（使用编程练习 2 中编写的函数 isVowel。）

- 4. 编写一个程序，定义名为 PI 的常量 `const double PI = 3.14159;`，用于存储 \(\pi\) 的值。程序应使用 PI 和表 6-1 中列出的函数来完成以下任务：

- a. 输出 \(\sqrt{\pi}\) 的值。

- b. 提示用户输入 double 变量 r 的值，用于存储球体的半径。程序随后输出以下内容：

- i. \(4\pi r^2\) 的值，即球体的表面积。

- ii. \((4/3)\pi r^3\) 的值，即球体的体积。

- 5. 以下程序旨在计算矩形面积、圆面积或圆柱体积。但是，(a) 语句顺序不正确；(b) 函数调用不正确；(c) while 循环中的逻辑表达式不正确；(d) 函数定义不正确。重写程序使其能正确运行。你的程序必须正确缩进。（注意，该程序是菜单驱动的，并允许用户随意运行。）

```cpp
#include <iostream>
#include <iomanip>

using namespace std;

const double PI = 3.14159;

double rectangle(double l, double w);
double circle(double r);
double cylinder(double bR, double h);

int main()
{
    double radius;
    double height;
    double length;
    double width;
    int choice;

    cout << fixed << showpoint << setprecision(2) << endl;
    cout << "This program can calculate the area of a rectangle, "
         << "the area of a circle, or volume of a cylinder." << endl;
    cout << "To run the program enter: " << endl;
    cout << "1: To find the area of rectangle." << endl;
    cout << "2: To find the area of a circle." << endl;
    cout << "3: To find the volume of a cylinder." << endl;
    cout << "-1: To terminate the program." << endl;
    cin >> choice;
    cout << endl;

    while (choice != -1)
    {
        switch (choice)
        {
        case 1:
            cout << "Enter the length and the width "
                 << "of the rectangle: ";
            cin >> length >> width;
            cout << endl;

            cout << "Area = " << rectangle(length, width)
                 << endl;
            break;

        case 2:
            cout << "Enter the radius of the circle: ";
            cin >> radius;
            cout << endl;

            cout << "Area = " << circle(radius)
                 << endl;
            break;

        case 3:
            cout << "Enter the radius of the base and the "
                 << "height of the cylinder: ";
            cin >> radius >> height;
            cout << endl;

            cout << "Volume = " << cylinder(radius, height)
                 << endl;
            break;

        default:
            cout << "Invalid choice!" << endl;
        }

        cout << "To run the program enter: " << endl;
        cout << "1: To find the area of rectangle." << endl;
        cout << "2: To find the area of a circle." << endl;
        cout << "3: To find the volume of a cylinder." << endl;
        cout << "-1: To terminate the program." << endl;
        cin >> choice;
        cout << endl;
    }

    return 0;
}

double rectangle(double l, double w)
{
    return l * w;
}

double circle(double r)
{
    return PI * r * r;
}

double cylinder(double bR, double h)
{
    return PI * bR * bR * h;
}
```

- 6. 编写一个函数 reverseDigit，它接受一个整数作为参数，并返回其数字反转后的数。例如，reverseDigit(12345) 的值为 54321；reverseDigit(5600) 的值为 65；reverseDigit(-532) 的值为 -235。

- 7. 修改掷骰子程序（示例 6-4），使其允许用户输入希望掷出的数字之和。还允许用户调用 rollDice 函数任意多次。

- 8. 以下公式给出了笛卡尔平面中两点 (x1, y1) 和 (x2, y2) 之间的距离：

\(\sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2}\)

给定圆心和圆上的一点，你可以使用此公式来求圆的半径。编写一个程序，提示用户输入圆心和圆上的一点。程序随后应输出圆的半径、直径、周长和面积。你的程序必须至少包含以下函数：

- a. distance：该函数以表示平面中两点的四个数作为参数，并返回它们之间的距离。

- b. radius：该函数以表示圆心和圆上一点的四个数作为参数，调用函数 distance 来求圆的半径，并返回圆的半径。

