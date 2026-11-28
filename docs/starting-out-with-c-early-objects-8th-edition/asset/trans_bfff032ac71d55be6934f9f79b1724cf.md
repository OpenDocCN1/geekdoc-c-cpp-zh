

每个都是 `Payroll` 结构的一个实例，拥有自己分配的内存来保存其成员数据。请注意，虽然三个结构变量具有 *不同* 的名称，但每个都包含名称 *相同* 的成员。图 7-6 说明了这一点。

### 图 7-6

![](img/34e6087a6b084e502c9233c5b61bc3ee_480_0.png)

## 访问结构成员

![](img/34e6087a6b084e502c9233c5b61bc3ee_480_1.png)

结构的成员访问方式与类的公共成员相同，使用点运算符。但是，类的数据成员通常是私有的，必须通过函数来访问。因为结构的数据成员是公共的，所以它们被直接访问，并可以像普通变量一样使用。以下语句为我们创建的每个 `Payroll` 变量的 `empNumber` 成员赋值。

```cpp
deptHead.empNumber = 475;
foreman.empNumber = 897;
associate.empNumber = 729;
```

以下语句显示 `deptHead` 的所有成员的内容。

```cpp
cout << deptHead.empNumber << endl;
cout << deptHead.name << endl;
cout << deptHead.hours << endl;
cout << deptHead.payRate << endl;
cout << deptHead.grossPay << endl;
```

程序 7-13 是一个使用 `PayRoll` 结构的完整程序。请注意，单个结构成员在 `cin` 语句、`cout` 语句和数学运算中都像普通变量一样使用。

### 程序 7-13

```cpp
// This program demonstrates the use of a structure.
#include <iostream>
#include <iomanip>
#include <string>
using namespace std;

struct PayRoll
{
    int     empNumber; // Employee number
    string  name;      // Employee name
    double  hours,     // Hours worked
            payRate;   // Hourly pay rate
};

int main()
{
    PayRoll employee; // Employee is a PayRoll structure
    double grossPay;  // Gross amount the employee earned this week

    // Get the employee's data
    cout << "Enter the employee's number: ";
    cin >> employee.empNumber;

    cout << "Enter the employee's name: ";
    cin.ignore();     // Skip the '\n' character left in the input buffer
    getline(cin, employee.name);

    cout << "Hours worked this week: ";
    cin >> employee.hours;

    cout << "Employee's hourly pay rate: ";
    cin >> employee.payRate;

    // Calculate the employee's gross pay
    grossPay = employee.hours * employee.payRate;

    // Display the results
    cout << "\nHere is the employee's payroll data:\n";
    cout << "Name:         " << employee.name << endl;
    cout << "Employee number: " << employee.empNumber << endl;
    cout << "Hours worked:   " << employee.hours << endl;
    cout << "Hourly pay rate: " << employee.payRate << endl;
    cout << fixed << showpoint << setprecision(2);
    cout << "Gross pay:      $" << grossPay << endl;
    return 0;
}
```

## 程序输出（示例输入以粗体显示）

请输入员工编号：**2214**[回车]
请输入员工姓名：**杰克·史密斯**[回车]
本周工作时数：**40**[回车]
员工的时薪：**12.50**[回车]

以下是员工的工资单数据：
姓名：             杰克·史密斯
员工编号：         2214
工作时数：         40
时薪：             12.5
总工资：           $500.00

## 显示和比较结构变量

在程序 7-13 中，变量 employee 在第 17 行定义为 Payroll 结构的一个实例。然后可以通过变量名使用点运算符访问其五个数据成员。例如，在第 22 行，以下语句将值读入变量的 empNumber 成员。

```cpp
cin >> employee.empNumber;       // Correct
```

如果尝试通过结构类型的名称来访问此成员，则是错误的。

```cpp
cin >> Payroll.empNumber;       // Wrong!
```

同样，虽然可以比较两个单独结构成员的内容，但不能对整个结构执行比较操作。例如，如果 employee1 和 employee2 都是 Payroll 结构变量，则此比较会导致错误。

```cpp
if (employee1 == employee2)       // Error!
```

另一方面，以下比较完全合法。

```cpp
if (employee1.hours == employee2.hours) // Legal
```

## 初始化结构

定义结构变量时有两种初始化方式：使用初始化列表或使用构造函数。

初始化结构变量成员的最简单方法是使用初始化列表。初始化列表是用于初始化一组内存位置的值列表。列表中的项由逗号分隔，并用大括号括起来。例如，假设已声明以下 Date 结构：

```cpp
struct Date
{ int day,
    month,
    year;
};
```

现在可以通过在变量名后跟赋值运算符和初始化列表来定义和初始化 Date 变量，如下所示：

```cpp
Date birthday = {23, 8, 1983};
```

该语句将 birthday 定义为 Date 结构的变量。花括号内的值按顺序分配给其成员。因此，birthday 的数据成员已按图 7-7 所示初始化。

### 图 7-7

![](img/34e6087a6b084e502c9233c5b61bc3ee_483_0.png)

也可以仅初始化结构变量的部分成员。例如，如果知道要存储的生日是 8 月 23 日，但不知道年份，则变量可以这样定义和初始化：

```cpp
Date birthday = {23, 8};
```

这里仅初始化了 day 和 month 成员。year 成员未初始化。但是，如果让结构成员未初始化，则必须让其后的所有成员也都未初始化。C++ 在使用初始化列表时不提供跳过成员的方法。以下语句尝试跳过 month 成员的初始化。这是不合法的。

```cpp
Date birthday = {23, , 1983}; // Illegal!
```

需要注意的是，不能在结构声明中初始化结构成员，因为结构声明只是创建一个新数据类型。此类型的变量尚不存在。例如，以下声明是不合法的：

```cpp
// Illegal structure declaration
struct Date
{ int day = 23,
    month = 8,
    year = 1983;
};
```

因为结构声明只声明了结构“长什么样”，成员变量直到通过定义该结构类型的变量来实例化结构时才在内存中创建。在此之前，没有地方存储初始值。

虽然初始化列表易于使用，但它有两个缺点：

- 它不允许你让某些成员未初始化，同时仍然初始化其后的其他成员。
- 如果结构包含任何对象（例如字符串），它在许多编译器上都无法工作。

在这种情况下，可以像初始化类成员变量一样初始化结构成员变量——即使用构造函数。与类构造函数一样，结构的构造函数必须是一个与结构同名且无返回类型的公共成员函数。但是，由于所有结构成员默认都是公共的，因此无需使用关键字 public。以下是名为 Employee 的结构的声明。它包含一个 2 参数构造函数，以便在未向构造函数传递任何参数的情况下创建 Employee 变量时提供默认值。

```cpp
struct Employee
{
    string name;       // Employee name
    int vacationDays,  // Vacation days allowed per year
        daysUsed;      // Vacation days used so far

    Employee(string n = "", int d = 0)  // Constructor
    {  name = n;
       vacationDays = 10;
       daysUsed = d;
    }
};
```

## 嵌套结构

正如一个类的对象可以嵌套在另一个类中一样，一个结构的实例也可以嵌套在另一个结构中。例如，考虑以下声明：

```cpp
struct Costs
{
    double wholesale;
    double retail;
};

struct Item
{
    string partNum;
    string description;
    Costs pricing;
};
```

Costs 结构有两个 double 成员，wholesale 和 retail。Item 结构有三个成员。前两个 partNum 和 description 是 string 对象。第三个 pricing 是一个嵌套的 Costs 结构。如果将 widget 定义为 Item 结构，则图 7-8 说明了其成员。

### 图 7-8

![](img/34e6087a6b084e502c9233c5b61bc3ee_484_0.png)

访问方式如下：

```cpp
widget.partNum = "123A";
widget.description = "iron widget";
widget.pricing.wholesale = 100.0;
widget.pricing.retail = 150.0;
```

