

## 4.35 以下 switch 语句有什么问题？

```c
switch ( grade ) {
    case 'A' :
        printf( "Excellent!\n" );
    case 'B' :
        printf( "Good!\n" );
    case 'C' :
        printf( "Average!\n" );
    case 'D' :
        printf( "Poor!\n" );
    case 'F' :
        printf( "Failure!\n" );
    default :
        printf( "Invalid grade\n" );
} /* end switch */
```

## 4.36 以下程序段将显示什么？

```c
int x = 1, y = 10;
switch ( x ) {
    case 1:
        printf( "x is 1\n" );
    case 2:
        printf( "x is 2\n" );
    default:
        printf( "x is not 1 or 2\n" );
} /* end switch */
```

## 4.37 通过编写 switch 语句完成以下程序骨架，如果用户输入了 1，则显示 "case 1"；如果用户输入了 2，则显示 "case 2"；如果用户输入了 3，则显示 "case 3"。如果输入的数字不是 1、2 或 3，程序应显示一条错误消息。

```c
#include <stdio.h>

int main( void )
{
    int number;

    printf( "Enter one of the numbers 1, 2, or 3: " );
    scanf( "%d", &number );

    /* Write the switch statement here. */

    return 0;
}
```

## 4.38 重写以下程序。使用 switch 语句代替 if/else if 语句。

```cpp
#include <iostream>
using namespace std;

int main()
{
    int selection;

    cout << "1. Area of a circle\n";
    cout << "2. Area of a rectangle\n";
    cout << "3. Area of a trapezoid\n";
    cout << "4. Area of a triangle\n";
    cout << "5. Quit\n\n";
    cin >> selection;

    if (selection == 1)
        cout << "Enter the circle radius squared:";
    else if (selection == 2)
        cout << "Enter length times width:";
    else if (selection == 3)
        cout << "Enter height times sum of parallel sides times";
    else if (selection == 4)
        cout << "Enter base times height";
    else if (selection == 5)
        cout << "Program will end now. goodbye!\n";
    else
        cout << "Not good with numbers, eh?\n";

    return 0;
}
```

## 4.13 枚举数据类型

CONCEPT: 在 C++ 中，枚举数据类型是一种合法值为一组命名常量整数的数据类型。

到目前为止，我们已使用过内置于 C++ 语言中的数据类型，如 int 和 double，以及由 C++ 类提供的对象类型，如 string。不过，C++ 也允许程序员创建自己的数据类型。枚举数据类型是一种用户定义的数据类型，包含一组命名的整数常量。以下是枚举类型声明的示例。

这创建了一个名为 Roster 的数据类型。之所以称其为枚举类型，是因为该数据类型变量可取的合法值集合在声明中被枚举（或列出）。Roster 数据类型的变量只能取大括号内列表中的值。

重要的是要意识到，示例中的 enum 语句并不实际创建任何变量——它只是定义数据类型。它说明，当我们稍后创建此数据类型的变量时，它们将是这个样子——值受限于枚举集合中符号名称关联的整数的整数。以下语句展示了如何定义 Roster 数据类型的变量。

```cpp
Roster student;
```

此语句的形式与其他变量定义相同：先是数据类型名，然后是变量名。请注意，数据类型名是 Roster，而不是 Roster Roster。

因为 student 是 Roster 数据类型的变量，我们可以将 Tom、Sharon、Bill、Teresa 或 John 中的任何值存储在其中。赋值操作如下所示：

```cpp
student = Sharon;
```

然后可以这样测试变量的值：

```cpp
if (student == Sharon)
```

请注意，在上述两个示例中，Sharon 周围没有引号。它是一个命名常量，而不是字符串字面量。

在第 3 章中，你了解到命名常量是通过其符号名称访问的常量值。那么 Sharon 的值是多少呢？符号 Tom 存储为整数 0。Sharon 存储为整数 1。Bill 存储为整数 2，以此类推。

尽管枚举数据类型中的值实际上存储为整数，但你并不总是可以用整数值替代符号名称。例如，假设 student 是 Roster 数据类型的变量，以下赋值语句是非法的。

```cpp
student = 2; // Error!
```

不过，你可以使用整数变量而不是符号名称来测试枚举变量。例如，以下两个 if 语句是等价的。

```cpp
if (student == Bill)
```

你还可以使用关系运算符比较两个枚举变量。例如，以下 if 语句判断 student1 中存储的值是否小于 student2 中存储的值：

```cpp
if (student1 < student2)
```

如果 student1 等于 Bill 且 student2 等于 John，则该语句为真。但是，如果 student 等于 Bill 且 student2 等于 Sharon，则该语句为假。

默认情况下，枚举列表中的符号被赋予整数值 0、1、2，以此类推。如果这不合适，你可以指定要赋予的值，如以下示例所示。

```cpp
enum Department { factory = 1, sales = 2, warehouse = 4, ... };
```

请记住，如果为枚举符号赋值，则它们必须是整数。以下值赋值会产生错误。

```cpp
enum Department { factory = 1.1, sales = 2.7, warehouse = 4.4 };
```

错误！

虽然没有要求赋予的整数值必须按升序排列，但通常认为这样做是个好主意。

如果你省略了一个或多个符号的值赋值，它将被赋予默认值，如下所示：

```cpp
enum Colors { red, orange, yellow = 9, green, blue };
```

red 将被赋予值 0，orange 将是 1，yellow 将是 9，green 将是 10，blue 将是 11。

枚举数据类型的目的之一是，符号名称有助于使程序自文档化。但是，由于这些名称不是字符串，它们仅用于程序内部。使用我们示例中的 Roster 数据类型，以下两条语句将输出 2，而不是名称 Sharon。

```cpp
Roster student1 = Sharon;
cout << student1;
```

因为枚举数据类型的符号名称与整数值相关联，所以它们可以用在 switch 语句中，如程序 4-28 所示。该程序还演示了可以在不实际创建该类型任何变量的情况下使用枚举数据类型。

## 程序 4-28

```cpp
// This program demonstrates an enumerated data type.
// Include iostream and string
#include <iostream>
#include <string>
using namespace std;

// Declare the enumerated type
enum MonthType { Jan = 1, Sharon, Bill, Teresa, John };
int main()
{
    int who;

    cout << "This program will give you a student's birthday.\n";
    cout << "Enter the number of the student you want to know:\n";
    cout << "1 = Sharon\n";
    cout << "2 = Bill\n";
    cout << "3 = Teresa\n";
    cout << "4 = John\n";
    cout << "5 = Who\n";
    cin >> who;

    switch (who)
    {
    case Sharon: cout << "Sharon's birthday is January 31.\n";
        break;
    case Bill: cout << "Bill's birthday is April 22.\n";
        break;
    case Teresa: cout << "Teresa's birthday is December 19.\n";
        break;
    case John: cout << "John's birthday is February 3.\n";
        break;
    case Who: cout << "Who's birthday is June 17.\n";
        break;
    default: cout << "Invalid selection\n";
    }

    return 0;
}
```

程序输出（示例输入以粗体显示）
本程序将告诉你一名学生的生日。
你想知道谁的生日？
1 = Sharon
2 = Bill
3 = Teresa
4 = John
5 = Who
2 [Enter]
Sharon 的生日是 4 月 22 日。

## 4.39 找出以下声明中的所有问题。

```cpp
marmot = ("day", "night", "noon", "dawn")
```

## 4.40 按照说明完成以下程序段。

```cpp
enum Point { red, blue, white, yellow, green, orange, purple };

// Write code that will print out
// "My favorite color is red" if the user enters
// red
// If the color is red, blue, white, or yellow, will print
// "That's a primary color."
// "That's not a primary color." The if test should use
// logical operators.
// expression.
```

## 4.14 测试文件打开错误

CONCEPT: 打开文件时，可以测试文件流对象以确定是否发生错误。

在...章中，你了解了文件操作，并了解到文件流成员函数 open 用于打开文件。有时 open 成员函数将不起作用。例如，如果文件 info.dat 不存在，以下代码将失败：

```cpp
infile.open("info.dat");
```

你可以通过使用 ! 运算符测试文件流对象的值来确定文件是否打开失败。以下程序段尝试打开文件 customers.txt。如果无法打开文件，将显示一条错误消息。

