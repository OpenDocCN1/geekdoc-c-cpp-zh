

## 程序 8-7（续）

```
#include <iomanip>
#include <string>
using namespace std;

int main()
{
   const int NUM_MONTHS = 12;
   int choice;
   string name[NUM_MONTHS] =
   { "January", "February", "March", "April",
     "May", "June", "July", "August",
     "September", "October", "November", "December" };

   int days[NUM_MONTHS] = {31, 28, 31, 30,
                           31, 30, 31, 31,
                           30, 31, 30, 31};

   cout << "This program will tell you how many days are "
        << "in any month.\n\n";

   // Display the months.
   for (int month = 1; month <= NUM_MONTHS; month++)
      cout << setw(2) << month << " " << name[month-1] << endl;

   cout << "\nEnter the number of the month you want: ";
   cin >> choice;

   // Use the choice the user entered to get the name of
   // the month and its number of days from the arrays.
   cout << "The month of " << name[choice-1] << " has "
        << days[choice-1] << " days.\n";

   return 0;
}
```

## 带有示例输入的程序输出（示例输入以粗体显示）

本程序将告诉你任何一个月有多少天。

- 1. 一月
- 2. 二月
- 3. 三月
- 4. 四月
- 5. 五月
- 6. 六月
- 7. 七月
- 8. 八月
- 9. 九月
- 10. 十月
- 11. 十一月
- 12. 十二月

输入你想要的月份编号：4[Enter]
四月有 30 天。

## 从数组元素 1 开始

一些教师更喜欢不使用数组元素 0，而是在对现实中逻辑上从 1 开始的事物进行建模时，从元素 1 开始存储实际数据。一年中的月份就是一个很好的例子。在这种情况下，你会将 name 和 days 数组各声明为 13 个元素，并像这样初始化它们：

```
string name[NUM_MONTHS+1] = {
    "", "January", "February", "March", "April",
    "May", "June", "July", "August",
    "September", "October", "November", "December"
};

int days[NUM_MONTHS+1] = {0, 31, 28, 31, 30,
    31, 30, 31, 31,
    30, 31, 30, 31};
```

请注意，数组元素 0 未被使用。它只是存储一个虚拟值。这样可以将第一个月（一月）的名称存储在 name[1] 中，将第二个月（二月）的名称存储在 name[2] 中，以此类推。同样，一月的天数存储在 days[1] 中，二月的天数存储在 days[2] 中，以此类推。

下面是如果按照我们在这里的方式定义和初始化数组，程序 8-6 中第 22 到 26 行的循环会是什么样子。它显示的是数组元素 1 到 12 的内容，而不是以前的元素 0 到 11。

```
for (int month = 1; month <= NUM_MONTHS; month++)
{
    cout << setw(9) << left << name[month] << " has ";
    cout << days[month] << " days.\n";
}
```

如果实际数据从元素 1 开始存储，那么也无需将数组下标偏移 1 来定位特定数据。下面是程序 8-7 中第 26 和 27 行、用于列出每个月份编号及其名称的循环的样子：

```
for (int month = 1; month <= NUM_MONTHS; month++)
    cout << setw(2) << month << " " << name[month] << endl;
```

而程序 8-7 中第 34 和 35 行、用于显示用户所选月份天数的代码会是这样：

```
cout << "The month of " << name[choice] << " has "
    << days[choice] << " days.\n";
```

将数据值从元素 1 开始存储的程序 8-5、8-6 和 8-7 的版本，可以分别在图书配套网站的第 8 章文件夹中找到，文件名为 pr8-05B.cpp、pr8-06B.cpp 和 pr8-07B.cpp。

## 部分数组初始化

在初始化数组时，C++ 不要求为每个元素提供值。可以只初始化数组的一部分，如下所示：

```
int numbers[7] = {1, 2, 4, 8};
```

这个定义只初始化了七元素数组的前四个元素，如图 8-10 所示。

## 图 8-10

![](img/9245f44394d422ccff065269d9e9978e_545_0.png)

请注意，在图 8-10 中，未初始化的元素都已被设置为零。当数值数组被部分初始化时，就会出现这种情况。当字符串对象数组被部分初始化时，未初始化的元素都将包含空字符串，即长度为 0 的字符串。即使部分初始化的数组是在局部作用域中定义的，情况也是如此。但是，如果局部数组完全未初始化，其元素将包含“垃圾值”，就像其他局部变量一样。程序 8-8 显示了 numbers 数组在部分初始化后的内容。

## 程序 8-8

```
// This program has a partially initialized array.
#include <iostream>
using namespace std;

int main ()
{
   const int SIZE = 7;
   int numbers[SIZE] = {1, 2, 4, 8}; // Initialize the first 4 elements

   cout << "Here are the contents of the array:\n";
   for (int index = 0; index < SIZE; index++)
      cout << numbers[index] << " ";
   cout << endl;
   return 0;
}
```

## 程序输出

以下是数组的内容：
1 2 4 8 0 0 0

虽然数组初始化列表可以包含少于数组元素个数的值，但不允许包含比数组所能容纳的*多*的值。下面的语句是非法的，因为 numbers 数组只能容纳 7 个值，而初始化列表包含 8 个值。

```
int numbers[7] = {1, 2, 4, 8, 3, 5, 7, 9}; // NOT legal!
```

另外，如果你让某个元素未初始化，那么必须也让其后的所有元素都未初始化。C++ 不提供在初始化列表中跳过元素的方法。下面是另一个非法的示例。

```
int numbers[7] = {1, , 4, , 3, 5, 7}; // NOT legal!
```

## 隐式数组大小调整

你可以通过提供一个为每个元素都包含值的初始化列表，在不指定大小的情况下定义数组。C++ 会计算初始化列表中的项目数量，并为数组分配相应数量的元素。例如，下面的定义创建了一个包含五个元素的数组：

```
double ratings[] = {1.0, 1.5, 2.0, 2.5, 3.0};
```

> 注意：如果你省略了大小说明符，*必须*指定初始化列表。否则，C++ 不知道该将数组设为多大。

## 8.5 处理数组内容

概念：单个数组元素的处理方式与其他类型的变量相同。

处理数组元素与处理其他变量没有区别。例如，下面的语句将 hours[3] 乘以变量 rate：

```
pay = hours[3] * rate;
```

下面是对数组元素进行前递增和后递增操作的示例：

```
int score[5] = {7, 8, 9, 10, 11};
++score[2]; // Pre-increment operation on the value in score[2]
score[4]++; // Post-increment operation on the value in score[4]
```

> 注意：使用递增和递减运算符时，要小心不要混淆下标与数组元素。下面的示例说明了两者的区别。

```
amount[count]--; // This decrements the value stored in amount[count]
amount[count--]; // This decrements the variable count, but does nothing to the value stored in amount[count]
```

程序 8-9 演示了在简单数学语句中使用数组元素。一个循环遍历数组的每个元素，使用这些元素来计算五名员工的总工资。

## 程序 8-9

```
// This program uses an array to store the hours worked by
// a set of employees who all make the same hourly wage.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   const int NUM_WORKERS = 5; // Set the number of employees
   int hours[NUM_WORKERS]; // Array to hold each employee's hours
   double payRate; // Hourly pay rate for all employees

   // Input hours worked by each employee
   cout << "Enter the hours worked by \n";
   for (int worker = 0; worker < NUM_WORKERS; worker++)
   {
      cout << "Employee #" << (worker+1) << ": ";
      cin >> hours[worker];
   }

   // Input the hourly pay rate for all employees
   cout << "\nEnter the hourly pay rate for all the employees: ";
   cin >> payRate;

   // Display each employee's gross pay
   cout << "\nHere is the gross pay for each employee:\n";
   cout << fixed << showpoint << setprecision(2);
   for (int worker = 0; worker < NUM_WORKERS; worker++)
   {
      double grossPay = hours[worker] * payRate;
      cout << "Employee #" << (worker + 1);
      cout << ": $ " << setw(7) << grossPay << endl;
   }
   return 0;
}
```

## 带有示例输入的程序输出（示例输入以粗体显示）

输入工作的工时
员工 #1: **5[Enter]**
员工 #2: **10[Enter]**
员工 #3: **15[Enter]**
员工 #4: **20[Enter]**
员工 #5: **40[Enter]**

输入所有员工的时薪： **12.75[Enter]**

以下是每位员工的总工资：
员工 #1: $ 63.75
员工 #2: $ 127.50
员工 #3: $ 191.25
员工 #4: $ 255.00
员工 #5: $ 510.00

数组元素可以以与普通变量完全相同的方式使用。你已经了解如何读取一个值并将其存储在数组元素中，如何向数组元素赋值，以及如何显示元素的值。

