

## 第 5 章

### 5.1
- A) 4
- B) 0。测试条件初始为假，因此循环体永远不会执行。
- C) 0。注意 while 测试表达式后的分号。这会导致一个什么也不打印的无限循环。
- D) 注意缺少的花括号。这意味着递增 count 的那一行不在循环中，因此 count 始终小于 5，导致无限循环。cout 语句会反复执行，直到用户停止程序。

### 5.2
1 3 5 7 9

### 5.3
- A) 3 2    D) 3 4
- B) 3 3    E) 这是真的！
- C) 2 3    F) 这是真的！

### 5.4
计数器是 x，累加器是 t。当然，你在代码中应该使用更具描述性的名称。这些名称故意设得不明确，以便通过变量在代码中的工作方式来判断哪个变量是哪个。

### 5.5
- 计数器变量 count 未初始化为 0。
- 累加器 sum 未初始化为 0。
- count 变量从未递增，导致无限循环。
- val 变量中存储的值被赋给 sum，而不是加到 sum 上。

```cpp
int score, numScores = 0;
double total = 0.0;

cout << "Enter the first test score (or -99 to quit): ";
cin >> score;

while (score != -99)
{
    numScores++;
    total += score;
    cout << "Enter the next test score (or -99 to quit): ";
    cin >> score;
}

if (numScores == 0)
    cout << "No scores were entered." << endl;
else
{
    cout << "The average of the " << numScores
         << " scores is " << total / numScores << endl;
}
```

### 5.7
- A) Hello World
- B) 5 5 5 5 5 5 5...（无限循环）
- C) 8 4

```cpp
do
{
cout << "Enter an integer: ";
cin >> num;
if (num % 2 == 0)
cout << "That integer is even.\n";
else
cout << "That integer is odd.\n";
cout << "Do you want to test another number (y/n)? ";
cin >> reply;
} while (reply == 'y' || reply == 'Y');
```

将答案 5.5 的最后一行更改为以下内容：
while(toupper(reply) == 'Y')

初始化表达式、测试表达式和更新表达式

- A) count = 1
- B) count <= 50
- C) count++
- D) for (count = 1; count <= 50; count++)
- cout << "I love to program.\n";

```cpp
for (int count = 1; count <= 10; count++)
cout << "Put your name here.\n";
```

```cpp
for (int num = 1; num < 50; num += 2)
cout << num << endl;
```

```cpp
for (int num = 0; num <= 100; num += 5)
cout << num << endl;
```

```cpp
int sum = 0;
for (int num = 1; num <= 10; num++)
sum += num * num;
cout << "The sum of the squares of the integers \n"
<< "from 1 through 10 is " << sum << endl;
```

```cpp
int sum = 0;
for (int num = 1; num <= 9; num += 2)
sum += num * num;
cout << "The sum of the squares of the odd integers \n"
<< "from 1 through 9 is " << sum;
```

```cpp
int count, number, total = 0;
for (count = 0; count < 7; count++)
{
cout << "Enter a number: ";
cin >> number;
total += number;
}
cout << "The total is " << total << endl;
```

```cpp
double x, y, quotient, total = 0.0;
for (x = 1, y = 30; x <= 30; x++, y--)
{
   quotient = x / y;
   total += quotient;
}
cout << "The total is " << total << endl;
```

```cpp
double total = 0.0;
for (int denom = 2; denom <= 1024; denom *= 2)
   total += 1.0 / denom;
cout << "The total of the series is " << total << endl;
```

- A) for
- B) do-while
- C) while
- D) while
- E) for

- A) 600（每行 30 个星号，共 20 行）
- B) 220（由于 break 语句，每行只有 11 个星号，共 20 行）

1 3 7 12

- A) 输出文件是程序可以向其写入输出的文件。
- B) 输入文件是程序可以从中读取输入的文件。

fstream

- 包含执行文件输入/输出所需的 fstream 头文件。
- 定义文件流对象。
- 打开文件。
- 使用文件。
- 关闭文件。

文本文件包含已编码为文本的数据，因此可以用文本编辑器读取。二进制文件包含未转换为文本的二进制数据，因此不能用文本编辑器查看。

顺序访问文件包含只能按从头到尾的顺序访问的数据。随机访问文件允许直接访问任何数据，而无需读取其前面的数据。

ofstream

ifstream

```cpp
C) dataFile << hourlyPay;
```

```cpp
D) dataFile >> hourlyPay;
```

```cpp
for (int num = 1; num <= 10; num++)
   outfile << num << endl;
```

## 第 6 章

### 6.1
函数头

### 6.2
函数调用

### 6.3
3

### 6.4
4

### 6.5
14

```
The History of Computers
I called printHeading
The History of Computers
I called printHeading
The History of Computers
I called printHeading
```

### 6.7
第一行是函数头。
第二行是函数原型。
第三行是函数调用。

### 6.8
- A) void timesTen(int number)
- B) void timesTen(int number); 或 void timesTen(int);
- C) timesTen(5);
- D) timesTen(boxes);

### 6.9
```
0 1.5
1.5 0
0 10
0 1.5
```

### 6.10
```cpp
void showDollars(double pay)
{
    cout << fixed << showpoint << setprecision(2);
    cout << "Your wages are $" << pay << endl;
}
```

### 6.11
一个

### 6.12
```cpp
double distance(double rate, double time)
```

### 6.13
```cpp
int days(int years, int months, int weeks)
```

### 6.14
```cpp
char getKey()
```

### 6.15
```cpp
long lightYears(long miles)
```

### 6.16
静态局部变量的作用域限于定义它的函数。
全局变量的作用域是从其定义处到程序结束的部分。

### 6.17
```
100
50
100
```

### 6.18
它显示 10 到 19 的数字，每行打印一个。

### 6.19
字面量和常量

```
Prototype:
void compute(double, int = 5, long = 65536);
Header:
void compute(double x, int y, long z)
```

```
Prototype:
void calculate(long, double &, int = 47);
Header:
void calculate(long x, double &y, int z)
```

5 10 15
9 10 15
6 15 15
4 11 16

0 00
输入两个数字：12 14
12 140
14 15-1
14 15-1

不同的参数列表

1.2

30

## 第 7 章

### 7.1
B

### 7.2
A

### 7.3
C

```cpp
class Date
{
private:
int month;
int day;
int year;
public:
void setDate(int m, int d, int y)
{ month = m; day = d; year = y; }
int getMonth()
{ return month; }
int getDay()
{ return day; }
int getYear()
{ return year; }
};
```

或者，这些可以是独立的 setMonth、setDay 和 setYear 成员函数，用于分别验证和设置日期的每个组件。

创建类对象时会自动调用构造函数。它用于初始化成员变量或执行设置操作。

### 7.6
A

### 7.7
A

### 7.8
ClassAct sally(25);

### 7.9
真

### 7.10
假

### 7.11
B

### 7.12
假

### 7.13
50
50
20

### 7.14
4
7
goodbye
goodbye
goodbye

### 7.15
D

### 7.16
A

### 7.17
B

### 7.18
假。它们既可以传递给函数，也可以由函数返回。

### 7.19
假。按值传递可以确保它不会被更改，但最好将其作为常量引用传递。

### 7.20
D

```cpp
class Circle
{
private:
double radius; // In inches
public:
void setRadius(double r)
{
radius = r; }
double calcArea() // In sq. in.
{ return (3.14159 * radius * radius); }
};
```

```cpp
class Pizza
{
private:
double price;
Circle size;
public:
void setPrice(double p)
{ price = p; }
void setSize(double r)
{ size.setRadius(r); }
double costPerSqIn()
{ return (price / size.getArea()); }
};
```

可以使用其他价格和尺寸。
```cpp
Pizza myPizza;
myPizza.setPrice(12.99);
myPizza.setSize(14);
cout << "Price per square inch $" << myPizza.costPerSqIn();
```

BasePay 类声明将位于 Basepay.h 中
BasePay 成员函数定义将位于 Basepay.cpp 中
Overtime 类声明将位于 Overtime.h 中
Overtime 成员函数声明将位于 Overtime.cpp 中

Basepay.h 和 Overtime.h

```cpp
struct Student
{ int id;
  int entryYear;
  double gpa;
};
Student s1(1234, 2008, 3.41);
Student s2(5678, 2010);
```

```cpp
struct Account
{ string acctNum;
  double acctBal;
  double intRate;
  double avgBal;
  Account(string num, double bal, double rate, double avg)
  { acctNum = num; acctBal = bal;
    intRate = rate; avgBal = avg;
  }
};
Account savings("ACZ42137", 4512.59, .04, 4217.07);
```

```cpp
#include <iostream>
#include <string>
using namespace std;
struct MovieInfo
{ string name;
  string director;
  int year;
};
int main()
{ MovieInfo movie;
cout << "Enter the following information about your "
     << " favorite movie.\n" << "Name: ";
getline(cin, movie.name);
cout << "Director: ";
getline(cin, movie.director);
cout << "Year of Release: ";
cin >> movie.year;
}
```

