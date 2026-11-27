

下标。例如，以下表达式引用 bookList[5] 的 title 成员：

```
bookList[5].title
```

以下循环遍历数组，显示每个元素中存储的数据：

```
for ( int index = 0; index < 20; index++)
{
    cout << bookList[index].title << endl;
    cout << bookList[index].author << endl;
    cout << bookList[index].publisher << endl;
    cout << bookList[index].price << endl << endl;
}
```

因为成员 title、author 和 publisher 也是数组，因此也可以访问它们的各个元素。以下语句显示 bookList[10] 的 title 成员的第一个元素（即字符）：

```
cout << bookList[10].title[0];
```

并且以下语句将字符 't' 存储在 bookList[2] 的 publisher 成员的第四个元素中：

```
bookList[2].publisher[3] = 't';
```

程序 11-5 计算并显示三名员工的工资单数据。它使用一个结构体数组。

## 程序 11-5

```
// This program uses an array of structures.
#include <iostream>
#include <iomanip>
using namespace std;

struct PayInfo
{
    int hours;     // Hours worked
    double payRate; // Hourly pay rate
};

int main()
{
    const int NUM_WORKERS = 3;   // Number of workers
    PayInfo workers[NUM_WORKERS]; // Array of structures
    int index;     // Loop counter

// Get employee pay data.
cout << "Enter the hours worked by " << NUM_WORKERS
<< " employees and their hourly rates.\n";
for (index = 0; index < NUM_WORKERS; index++)
{
    // Get the hours worked by an employee.
    cout << "Hours worked by employee #" << (index + 1);
    cout << " ";
    cin >> workers[index].hours;

    // Get the employee's hourly pay rate.
    cout << "Hourly pay rate for employee #";
    cout << (index + 1) << ": ";
    cin >> workers[index].payRate;
}

// Display each employee's gross pay.
cout << "Here is the gross pay for each employee:\n";
cout << fixed << showpoint << setprecision(2);
for (index = 0; index < NUM_WORKERS; index++)
{
    double gross;
    gross = workers[index].hours * workers[index].payRate;
    cout << "Employee #" << (index + 1);
    cout << ": $" << gross << endl;
}
return 0;
}
```

## 程序输出（示例输入以粗体显示）

输入 3 名员工的工作时数和时薪。
员工 #1 的工作时数：10 [Enter]
员工 #1 的时薪：9.75 [Enter]

员工 #2 的工作时数：20 [Enter]
员工 #2 的时薪：10.00 [Enter]

员工 #3 的工作时数：40 [Enter]
员工 #3 的时薪：20.00 [Enter]

以下是每位员工的总工资：
员工 #1：$97.50
员工 #2：$200.00
员工 #3：$800.00

## 初始化结构体数组

要初始化结构体数组，只需为一个或多个元素提供初始化列表。例如，程序 11-5 中的数组可以按如下方式初始化：

```
PayInfo workers[NUM_WORKERS] = {
    {10, 9.75 },
    {15, 8.62 },
    {20, 10.50},
    {40, 18.75},
    {40, 15.65}
};
```

与所有一维数组一样，只要不跳过元素，就可以初始化结构体数组中的全部或部分元素。

## 软件工程聚焦：嵌套结构

**概念：** 结构体变量可以是另一个结构体变量的成员。

有时将结构体嵌套在其他结构体内部很有帮助。例如，考虑以下结构体声明：

```
struct Costs
{
    double wholesale;
    double retail;
};

struct Item
{
    char partNum[10];
    char description[25];
    Costs pricing;
};
```

Costs 结构体有两个成员：wholesale 和 retail，都是 double 类型。请注意，Item 结构体的第三个成员 pricing 是一个 Costs 结构体。假设变量 widget 定义如下：

```
Item widget;
```

以下语句展示了访问位于 widget 内部的 pricing 变量成员的示例：

```
widget.pricing.wholesale = 100.0;
widget.pricing.retail = 150.0;
```

程序 11-6 对嵌套结构进行了更详细的说明。

## 程序 11-6

```
// This program uses nested structures.
#include <iostream>
using namespace std;

// Constants for char array sizes
const int ADDR_LENGTH = 50; // Address length
const int CITY_LENGTH = 20; // City length
const int STATE_LENGTH = 15; // State length
const int ZIP_LENGTH = 11; // ZIP code length
const int NAME_LENGTH = 30; // Name length

// The Date structure holds data about a date.
struct Date
{
int month;
int day;
int year;
};

// The Place structure holds a physical address.
struct Place
{
char address[ADDR_LENGTH];
char city[CITY_LENGTH];
char state[STATE_LENGTH];
char zip[ZIP_LENGTH];
};

// The EmployeeInfo structure holds an employee's data.
struct EmployeeInfo
{
char name[NAME_LENGTH];
int employeeNumber;
Date birthDate; // Nested structure
Place residence; // Nested structure
};

int main()
{
// Define a structure variable to hold info about the manager.
EmployeeInfo manager;

// Get the manager's name and employee number
cout << "Enter the manager's name: ";
cin.getline(manager.name, NAME_LENGTH);
cout << "Enter the manager's employee number: ";
cin >> manager.employeeNumber;
```

## 程序 11-6（续）

```
// Get the manager's birth date
cout << "Now enter the manager's date of birth.\n";
cout << "Month (up to 2 digits): ";
cin >> manager.birthDate.month;
cout << "Day (up to 2 digits): ";
cin >> manager.birthDate.day;
cout << "Year (2 digits): ";
cin >> manager.birthDate.year;
cin.ignore(); // Skip the remaining newline character
// Get the manager's residence information
cout << "Enter the manager's street address: ";
cin.getline(manager.residence.address, ADDR_LENGTH);
cout << "City: ";
cin.getline(manager.residence.city, CITY_LENGTH);
cout << "State: ";
cin.getline(manager.residence.state, STATE_LENGTH);
cout << "ZIP Code: ";
cin.getline(manager.residence.zip, ZIP_LENGTH);
// Display the information just entered
cout << "\nHere is the manager's information:\n";
cout << manager.name << endl;
cout << "Employee number " << manager.employeeNumber << endl;
cout << "Date of birth: ";
cout << manager.birthDate.month << "-";
cout << manager.birthDate.day << "-";
cout << manager.birthDate.year << endl;
cout << "Place of residence:\n";
cout << manager.residence.address << endl;
cout << manager.residence.city << ", ";
cout << manager.residence.state << " ";
cout << manager.residence.zip << endl;
return 0;
}
```

## 程序输出（示例输入以粗体显示）

输入经理姓名：John Smith [Enter]
输入经理的员工编号：789 [Enter]
现在输入经理的出生日期。
月（最多 2 位数字）：10 [Enter]
日（最多 2 位数字）：14 [Enter]
年（2 位数字）：65 [Enter]
输入经理的街道地址：190 Disk Drive [Enter]
城市：Redmond [Enter]
州：WA [Enter]
邮政编码：98052 [Enter]

以下是经理的信息：
John Smith
员工编号 789
出生日期：10-14-65
居住地：
190 Disk Drive
Redmond, WA 98052

## 检查点

对于以下 11.4-11.7 题，假设 Product 结构体声明如下：

```
struct Product
{
   char description[50]; // Product description
   int partNum;          // Part number
   double cost;          // Product cost
};
```

- 11.4. 编写 100 个 Product 结构体数组的定义。不要初始化数组。
- 11.5. 编写一个循环，遍历你在问题 11.4 中定义的整个数组，将所有产品描述设置为空字符串，所有零件编号设置为零，所有成本设置为零。
- 11.6. 编写语句，将以下数据存储在你在问题 11.4 中定义的数组的第一个元素中：
  - 描述：爪锤
  - 零件编号：547
  - 零件成本：$8.29
- 11.7. 编写一个循环，显示你在问题 11.4 中创建的整个数组的内容。
- 11.8. 编写一个名为 Measurement 的结构体声明，包含以下成员：
  - miles，一个整数
  - meters，一个长整数
- 11.9. 编写一个名为 Destination 的结构体声明，包含以下成员：
  - city，一个 35 字符的字符数组
  - distance，一个 Measurement 结构体（在问题 11.8 中声明）
  - 同时定义此结构体类型的一个变量。
- 11.10. 编写语句，将以下数据存储在你在问题 11.9 中定义的变量中：
  - 城市：Tupelo
  - 英里：375
  - 米：603,375

