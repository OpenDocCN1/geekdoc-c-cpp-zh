

```cpp
int main()
{
   // personName is a Name structure variable
   Name personName;

   // Get the first name.
   cout << "Enter your first name: ";
   cin >> personName.first;

   // Get the middle name.
   cout << "Enter your middle name: ";
   cin >> personName.middle;

   // Get the last name.
   cout << "Enter your last name: ";
   cin >> personName.last;

   // Assemble the full name.
   strcpy(personName.full, personName.first);
   strcat(personName.full, " ");
   strcat(personName.full, personName.middle);
   strcat(personName.full, " ");
   strcat(personName.full, personName.last);

   // Display the full name.
   cout << "\\nYour full name is " << personName.full << endl;
   return 0;
}
```

> 程序输出，示例输入以粗体显示
> 请输入你的名：Josephine [Enter]
> 请输入你的中间名：Yvonne [Enter]
> 请输入你的姓：Smith [Enter]
> 你的全名是 Josephine Yvonne Smith

## 11.4 初始化结构体

概念：定义结构体变量时，可以用初始值对其成员进行初始化。

结构体变量在定义时可以进行初始化，方式与数组的初始化类似。假设程序中存在以下结构体声明：

```cpp
struct CityInfo
{
    char cityName[30];
    char state[3];
    long population;
    int distance;
};
```

然后可以使用初始化列表定义变量，如下所示：

```cpp
CityInfo location = {"Asheville", "NC", 50000, 28};
```

该语句定义变量 location。初始化列表中的第一个值赋给第一个声明的成员，第二个值赋给第二个成员，以此类推。第二个变量的初始化方式如下：

- 字符串 "Asheville" 赋给 location.cityName
- 字符串 "NC" 赋给 location.state
- 50000 赋给 location.population
- 28 赋给 location.distance

无需为结构体变量的所有成员提供初始值。例如，以下语句仅初始化 location 的 cityName 成员：

```cpp
CityInfo location = {"Tampa"};
```

state、population 和 distance 成员保持未初始化状态。以下语句仅初始化 cityName 和 state 成员，而 population 和 distance 保持未初始化：

```cpp
CityInfo location = {"Atlanta", "GA"};
```

如果某个结构体成员未初始化，则其后的所有成员也必须保持未初始化状态。C++ 不提供跳过结构体中成员的方式。例如，以下试图跳过 population 成员初始化的语句是不合法的：

```cpp
CityInfo location = {"Knoxville", "TN", , 90}; // Illegal!
```

程序 11-4 演示了部分初始化结构体变量的用法。

```cpp
Program 11-4
1 // This program demonstrates partially initialized
2 // structure variables.
3 #include <iostream>
4 #include <iomanip>
5 using namespace std;
6
7 const int LENGTH = 25; // Array size
```

```cpp
struct EmployeePay
{
   char name[LENGTH]; // Employee name
   int empNum; // Employee number
   double payRate; // Hourly pay rate
   double hours; // Hours worked
   double grossPay; // Gross pay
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

程序输出，示例输入以粗体显示
姓名：Betty Ross
员工编号：141
请输入该员工的工作小时数：40 [Enter]
总薪资：750.00

姓名：Jill Sandburg
员工编号：142
请输入该员工的工作小时数：20 [Enter]
总薪资：350.00

需要注意的是，不能在结构体声明中初始化结构体成员。例如，以下声明是不合法的：

```cpp
// Illegal structure declaration
struct CityInfo
{
    char cityName[30] = "Asheville"; // Error!
    char state[3] = "NC"; // Error!
    long population = 50000; // Error!
    int distance = 28; // Error!
};
```

请记住，结构体声明并不会实际创建成员变量。它只声明结构体“长什么样”。成员变量是在定义结构体变量时在内存中创建的。由于结构体声明本身不创建任何变量，因此无法在那里进行初始化。

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_627_0.png)

## 检查点

- 11.1 编写一个结构体声明，用于保存储蓄账户的以下数据：
  - 账户号码（15 元素字符串）
  - 账户余额（double）
  - 利率（double）
  - 平均月余额（double）

- 11.2 编写一个定义语句，为问题 11.1 中声明的结构体定义一个变量。用以下数据初始化成员：
  - 账户号码：ACZ42137-B12-7
  - 账户余额：$4512.59
  - 利率：4%
  - 平均月余额：$4217.07

- 11.3 以下程序骨架完成后，将提示用户输入关于他或她最喜欢电影的以下数据：
  - 电影名称
  - 电影导演姓名
  - 电影制片人姓名
  - 电影发行年份
  通过声明保存这些数据的结构体、定义结构体变量并编写必要的单独语句来完成程序。

```cpp
#include <iostream>
using namespace std;

// Write structure declaration here to hold the movie data.

int main()
{
    // define the structure variable here.

    cout << "Enter the following data about your\n";
    cout << "favorite movie.\n";
    cout << "name: ";
    // Write a statement here that lets the user enter the
    // name of a favorite movie. Store the name in the
    // structure variable.
    cout << "director: ";
    // Write a statement here that lets the user enter the
    // name of the movie's director. Store the name in the
    // structure variable.
    cout << "producer: ";
    // Write a statement here that lets the user enter the
    // name of the movie's producer. Store the name in the
    // structure variable.
    cout << "Year of release: ";
    // Write a statement here that lets the user enter the
    // year the movie was released. Store the year in the
    // structure variable.
    cout << "Here is data on your favorite movie:\n";
    // Write statements here that display the data.
    // Just entered into the structure variable.

    return 0;
}
```

## 11.5 结构体数组

概念：结构体数组可以简化某些编程任务。

在第 7 章中，你了解到数据可以存储在两个或多个数组中，并通过数组下标在数组之间建立关系。由于结构体可以容纳多种不同数据类型的多个数据项，因此可以使用一个结构体数组来代替多个普通变量数组。

结构体数组的定义方式与其他数组相同。假设程序中存在以下结构体声明：

```cpp
struct BookInfo
{
   char title[50];
   char author[30];
   char publisher[25];
   double price;
};
```

以下语句定义了一个名为 bookList、包含 20 个元素的数组。每个元素都是一个 BookInfo 结构体。

```cpp
BookInfo bookList[20];
```

数组的每个元素可以通过下标访问。例如，bookList[0] 是数组中的第一个结构体，bookList[1] 是第二个，以此类推。要访问任何元素的成员，只需在...后面放置点运算符和成员名

