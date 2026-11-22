

## 程序 1

### （续）

### 程序输出，示例输入以粗体显示

```
Enter the employee's number: 489 [Enter]
Enter the employee's name: Jill Smith [Enter]
How many hours did the employee work? 40 [Enter]
What is the employee's hourly pay rate? 20 [Enter]
Here is the employee's payroll data:
Name: Jill Smith
Number: 489
Hours worked: 40
Hourly pay rate: 20
Gross pay: $800.00
```

> **注意：** 程序 1 在第 26 行对 cin 的 ignore 成员函数有以下调用：
> cin.ignore();
> 请回忆，ignore 函数会导致 cin 忽略输入缓冲区中的下一个字符。这对于 getline 函数在程序中正常工作是必要的。

> **注意：** 结构变量的内容不能通过将整个变量传递给 cout 来显示。例如，假设 employee 是一个 PayRoll 结构变量，以下语句将无法工作：
> cout << employee << endl; // 无法工作！
> 相反，必须将每个成员分别传递给 cout。

从程序 1 可以看出，原始数据类型的结构成员可以与 cin、cout、数学语句以及可用于普通变量的任何操作一起使用。唯一的区别是，结构变量名和点运算符必须位于成员名称之前。程序 2 显示了将结构变量的成员传递给 pow 函数。

## 程序 2

```cpp
// This program stores data about a circle in a structure.
#include <iostream>
#include <cmath> // For the pow function
#include <iomanip>
using namespace std;

// Constant for pi.
const double PI = 3.14159;

// Structure declaration
struct Circle
{
    double radius;    // A circle's radius
    double diameter;  // A circle's diameter
    double area;      // A circle's area
};

int main()
{
    Circle c;   // Define a structure variable

    // Get the circle's diameter.
    cout << "Enter the diameter of a circle: ";
    cin >> c.diameter;

    // Calculate the circle's radius.
    c.radius = c.diameter / 2;

    // Calculate the circle's area.
    c.area = PI * pow(c.radius, 2.0);

    // Display the circle data.
    cout << fixed << showpoint << setprecision(2);
    cout << "The radius and area of the circle are:\n";
    cout << "Radius: " << c.radius << endl;
    cout << "Area: " << c.area << endl;
    return 0;
}
```

> 程序输出，示例输入以粗体显示
> 输入圆的直径：10 [Enter]
> 圆的半径和面积如下：
> 半径：5
> 面积：78.54

## 比较结构变量

您不能直接对结构变量执行比较操作。例如，假设 circle1 和 circle2 是 Circle 结构变量。以下语句会导致错误。

```
if (circle1 == circle2) // 错误！
```

要比较两个结构，必须比较各个成员，如以下代码所示。

```
if (circle1.radius == circle2.radius &&
    circle1.diameter == circle2.diameter &&
    circle1.area == circle2.area)
```

## 初始化结构

**概念：** 定义结构变量时，可以为其成员指定初始值。

定义结构变量时可以对其进行初始化，方式类似于数组的初始化。假设程序中存在以下结构声明：

```
struct CityInfo
{
   string cityName;
   string state;
   long population;
   int distance;
};
```

然后可以使用初始化列表定义变量，如以下所示：

```
CityInfo location = { "Asheville", "NC", 50000, 28 };
```

该语句定义变量 location。初始化列表中的第一个值赋给第一个声明的成员，第二个值赋给第二个成员，以此类推。location 变量的初始化方式如下：

字符串 "Asheville" 赋给 location.cityName
字符串 "NC" 赋给 location.state
50000 赋给 location.population
28 赋给 location.distance

无需为结构变量的所有成员提供初始值。例如，以下语句仅初始化 location 的 cityName 成员：

```
CityInfo location = { "Tampa" };
```

state、population 和 distance 成员保持未初始化。以下语句仅初始化 cityName 和 state 成员，而 population 和 distance 保持未初始化：

```
CityInfo location = { "Atlanta", "GA" };
```

如果某个结构成员未初始化，则其后的所有成员也必须保持未初始化。C++ 不提供在结构中跳过成员的方式。例如，以下尝试跳过 population 成员初始化的语句不合法：

```
CityInfo location = { "Knoxville", "TN", , 90 }; // 非法！
```

程序 3 演示了部分初始化结构变量的用法。

## 程序 3

```cpp
// This program demonstrates partially initialized
// structure variables.
#include <iostream>
#include <string>
#include <iomanip>
using namespace std;

struct EmployeePay
{
    string name;         // Employee name
    int empNum;          // Employee number
    double payRate;      // Hourly pay rate
    double hours;        // Hours worked
    double grossPay;     // Gross pay
};

int main()
{
    EmployeePay employee1 = {"Betty Ross", 141, 18.75};
    EmployeePay employee2 = {"Jill Sandburg", 142, 17.50};

    cout << fixed << showpoint << setprecision(2);

    // Calculate pay for employee1
    cout << "Name: " << employee1.name << endl;
    cout << "Employee Number: " << employee1.empNum << endl;
    cout << "Enter the hours worked by this employee: ";
    cin >> employee1.hours;
    employee1.grossPay = employee1.hours * employee1.payRate;
    cout << "Gross Pay: " << employee1.grossPay << endl << endl;

    // Calculate pay for employee2
    cout << "Name: " << employee2.name << endl;
    cout << "Employee Number: " << employee2.empNum << endl;
    cout << "Enter the hours worked by this employee: ";
    cin >> employee2.hours;
    employee2.grossPay = employee2.hours * employee2.payRate;
    cout << "Gross Pay: " << employee2.grossPay << endl;

    return 0;
}
```

### 程序输出，示例输入以粗体显示

```
Name: Betty Ross
Employee Number: 141
Enter the hours worked by this employee: 40 [Enter]
Gross Pay: 750.00

Name: Jill Sandburg
Employee Number: 142
Enter the hours worked by this employee: 20 [Enter]
Gross Pay: 350.00
```

需要注意的是，不能在结构声明中初始化结构成员。例如，以下声明不合法：

```cpp
// 非法的结构声明
struct CityInfo
{
string cityName = "Asheville"; // 错误！
string state = "NC"; // 错误！
long population = 50000; // 错误！
int distance = 28; // 错误！
};
```

请记住，结构声明并不会实际创建成员变量。它只声明结构“长什么样”。成员变量在定义结构变量时才在内存中创建。因为结构声明本身不创建任何变量，所以那里没有可以初始化的内容。

## 检查点

- 1. 编写一个结构声明，用于保存关于储蓄账户的以下数据：
  - 账户号码（string 对象）
  - 账户余额（double）
  - 利率（double）
  - 平均月余额（double）

- 2. 编写一个定义语句，定义问题 1 中声明的结构类型的变量。使用以下数据初始化成员：
  - 账户号码：ACZ42137-B12-7
  - 账户余额：$4512.59
  - 利率：4%
  - 平均月余额：$4217.07

- 3. 以下程序骨架完成后，将提示用户输入关于他或她最喜欢的电影的以下数据：
  - 电影名称
  - 电影导演姓名
  - 电影制片人姓名
  - 电影发行年份
  通过声明保存这些数据的结构、定义结构变量以及编写必要的单独语句来完成程序。

```cpp
#include <iostream>
using namespace std;
// Write the structure declaration here to hold the movie data.
int main()
{
   // Define the structure variable here.
   cout << "Enter the following data about your\n";
   cout << "favorite movie.\n";
   cout << "Name: ";
   // Write a statement here that lets the user enter the
   // name of a favorite movie. Store the name in the
   // structure variable.
   cout << "Director: ";
   // Write a statement here that lets the user enter the
   // name of the movie's director. Store the name in the
   // structure variable.
}
```

