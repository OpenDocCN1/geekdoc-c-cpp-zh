
应该如下所示：

![](img/c9f24889fd2f47832bbfd58a740f2229_624_0.png)

如果您难以弄明白这一点，解决方案可以在学生光盘中的 Program 6-32B.cpp 文件中找到。

现在让我们使用一个函数来做一些有趣的事情。我们将修改在第 2 章“Tying It All Together”中创建的 Smiley Face，使其成为在黑暗中发光的诡异南瓜灯，并让用户选择点亮它的颜色。

程序 6-33

```cpp
// This program displays a Jack-o'-lantern glowing in the dark,
// It lets the user select what color it should be.
#include <iostream>
#include <cstdlib>
using namespace std; // Needed to display colors
#include "splashkit.h"

// Function prototypes
void displaypumpkin();
int getchoice();

int main()
{
    const int quit = 6;
    int choice;
    // Set the handle to standard output device (the console)
    HANDLE screen = GetStdHandle(STD_OUTPUT_HANDLE);

    do
    {
        system("cls"); // Set to white on black
        displaypumpkin(); // For monochrome display
        choice = getchoice();

        if (choice == quit)
        {
            SetConsoleTextAttribute(screen, choice + 9);
            system("cls");
        }
    } while (choice != quit);
    return 0;
}
//********************************************************************

// displayMenu
// This function displays the menu of color choices.
//
void displayMenu()
{
    system("cls"); // clear the screen
    cout << "This program will draw a Jack-O-Lantern should it be?";
    cout << "1 for Green 2 for Blue 3 for Red\n"
         << "4 for Purple 5 for Yellow 6 to quit: ";
    ...
}

int getChoice()
{
    // This function inputs, validates, and returns
    // the user's menu choice.
    int choice;
    cin >> choice;
    while (choice < 1 || choice > 6)
    {
        cout << "The only valid choices are 1-6. Please re-enter. ";
        cin >> choice;
    }
    return choice;
}

void makeBlackAndWhite(picture)
{
    // This function draws a Jack-O-Lantern.
    // is whatever color the user selected.
    for (int y = 0; y < height; y++)
    {
        for (int x = 0; x < width; x++)
        {
            Pixel pixel = getPixel(picture, x, y);
            int r = getRed(pixel);
            int g = getGreen(pixel);
            int b = getBlue(pixel);
            setColor(pixel, makeColor(r, g, b));
        }
    }
    repaint(picture);
}
```

## 复习问题与练习

### 填空题与简答题

- 1. ______ 是函数定义中显示函数名、返回类型和参数列表的部分。

- 2. 如果函数不返回值，则单词 ________ 将作为其返回类型出现。

- 3. 如果函数 showValue 的头部如下：void showValue(int quantity)，则您将使用语句 ________ 来用参数 5 调用它。

- 4. 函数的 ________ 或其 ________ 必须位于对函数的所有调用之前。

- 5. 发送到函数中的值称为 ________。

- 6. 保存函数参数副本的特殊变量称为 ________。

- 7. 当仅将参数的副本传递给函数时，这被称为按 ________ 传递。

- 8. ________ 消除了在函数的所有调用之前放置函数定义的需要。

- 9. ________ 变量在函数内部定义，在函数外部不可访问。

- 10. ________ 变量在所有函数之外定义，并在其作用域内可被任何函数访问。

- 11. ________ 变量提供了一种在程序中所有函数之间共享大量数据的简便方法。

- 12. 除非您显式初始化数值型全局变量，否则它们会自动初始化为 ________。

- 13. 如果函数中有一个与全局变量同名的局部变量，则函数只能看到函数自己的变量。

- 14. ______ 局部变量在函数调用之间保留其值。

- 15. ______ 语句会导致函数立即结束。

- 16. 如果在函数调用中未提供参数，则 ______ 参数会自动传递给形参。

- 17. 当函数使用带有和不带默认参数的参数混合时，带有默认参数的参数必须定义在 ______。

- 18. 默认参数的值必须是一个 ______。

- 19. 当 ______ 用作参数时，变量允许函数访问参数的原始实参。

- 20. 引用变量的定义方式与普通变量相同，只是在名称前有一个 ______。

- 21. 引用变量允许按 ______ 传递参数。

- 22. ______ 函数会导致程序立即终止。

- 23. 两个或多个函数可以具有相同的名称，只要它们的 ______ 不同。

- 24. 将应用程序的代码分解为多个小函数有什么优势？

- 25. 实参和形参变量有什么区别？

- 26. 当函数接受多个参数时，传递参数的顺序重要吗？

- 27. 重载函数是什么意思？

- 28. 如果您正在编写一个接受参数的函数，并希望确保函数不能更改参数的值，您应该怎么做？

- 29. 举一个应该按引用传递参数的例子。

- 30. 如何从函数返回一个值？

- 31. 函数可以有一个与全局变量同名的局部变量吗？

- 32. 应该何时使用静态局部变量？

## 算法工作台

- 33. 以下语句调用一个名为 half 的函数，该函数返回传递给它的参数的一半值。假设 result 和 number 已定义为 double 变量。编写 half 函数。

- 34. 一个程序包含以下函数。
```
def main():
    ...
    result = num * num
```
编写一条语句，将值 4 传递给此函数，并将其返回值赋给变量 result。

- 35. 编写一个名为 timesTen 的函数，它接受一个整数参数。调用函数时，应显示其参数乘以 10 的乘积。

- 36. 一个程序包含以下函数。
```
void display(int arg1, double arg2, char arg3)
{
    cout << "Here are the values: " << arg1 << " " << arg2 << " " << arg3 << endl;
}
```
编写一条语句来调用该函数，并将以下变量传递给它：
int age;
double income;
char initial;

- 37. 编写一个名为 getNumber 的函数，它使用引用参数来接受一个整数参数。该函数应提示用户输入 1 到 100 范围内的数字。输入应经过验证并存储在参数变量中。

- 38. 编写一个名为 biggest 的函数，它接收三个整数参数并返回三个值中最大的一个。

## 查找错误

- 39. 以下每个函数都有错误。尽可能找出多个错误。

```
A) void total(int val1, val2, val3)
{
    return val1 + val2 + val3;
}
```

```
B) double average(int val1, int val2,
int value3)
{
    double average;
    average = value1 + value2 + value3 / 3;
}
```

```
B) void area(int length = 30, int width)
{
    return length * width;
}
```

```
C) void getValues(int values)
{
    cout << "Enter a value: ";
    cin >> values;
}
```

```
D) void getValues(int values)
{
    cout << "Enter a value: ";
    cin >> values;
}
```

```
E) // Overloaded functions
int getInteger()
{
    int integer;
    cout << "Enter an integer: ";
    cin >> integer;
    return integer;
}
double getInteger()
{
    double floatingValue;
    cout << "Enter a floating-point number: ";
    cin >> floatingValue;
    return floatingValue;
}
```

## 软技能

程序员需要培养将大问题分解为一组可管理的组件或模块的能力，每个组件都可以专注于处理一个特定任务。如果这些任务很大，它们可以进一步分解为一组子任务。然后，每个组件可以单独编程和测试。将程序分解为多个模块的一个优势是，多个程序员可以同时参与程序的开发。但是，一般来说，如果模块 A 调用模块 B，那么模块 B 应该执行一些帮助模块 A 完成其功能的子任务。
