

## 简单结构类型

您按如下方式定义一个**结构类型**。_Structure_Tag_ 是结构类型的名称。

### 语法

```cpp
struct Structure_Tag
{
   Type_1 Member_Variable_Name_1;
   Type_2 Member_Variable_Name_2;
   .
   .
   .
   Type_Last Member_Variable_Name_Last;
};  <- Do not forget this semicolon
```

### 示例

```cpp
struct Automobile
{
   int year;
   int doors;
   double horse_power;
   char model;
};
```

虽然我们不会使用此功能，但您可以将相同类型的成员名称组合成一个由逗号分隔的单一列表。例如，以下定义与前面的结构定义等效：

```cpp
struct Automobile
{
   int year, doors;
   double horse_power;
   char model;
};
```

**结构类型的变量**可以与其他类型的变量以相同的方式声明。例如：

```cpp
Automobile my_car, your_car;
```

使用**点运算符**指定成员变量。例如，

```cpp
my_car.year, my_car.doors, my_car.horse_power, and
my_car.model.
```

## 初始化结构

您可以在声明结构的同时对其进行初始化。要为结构变量赋值，请在其后跟一个等号和用花括号括起来的成员值列表。例如，前一小节中给出的日期结构类型定义如下：

```cpp
struct Date
{
   int month;
   int day;
   int year;
};
```

定义 Date 类型后，您可以按如下方式声明并初始化名为 due_date 的结构变量：

```cpp
Date due_date = {12, 31, 2004};
```

请务必注意，初始化值必须按照结构类型定义中成员变量的顺序给出。在此示例中，due_date.month 接收第一个初始化值 12，due_date.day 接收第二个值 31，due_date.year 接收第三个值 2004。

如果初始化值的数量超过结构成员数量，则会出错。如果初始化值的数量少于结构成员数量，则按顺序使用提供的值来初始化数据成员。每个没有初始化值的数据成员都将初始化为变量适当类型的零值。

## 自测练习

- 1. 鉴于以下结构和结构变量声明：

```cpp
struct TermAccount
{
   double balance;
   double interest_rate;
   int term;
   char initial1;
   char initial2;
};
TermAccount account;
```

以下各项的类型是什么？标记任何不正确的项。

- a. account.balance
- b. account.interest_rate
- c. TermAccount.term
- d. savings_account.initial1
- e. account.initial2
- f. account

- 2. 考虑以下类型定义：

```cpp
struct ShoeType
{
   char style;
   double price;
};
```

鉴于此结构类型定义，以下代码将产生什么输出？

```cpp
ShoeType shoe1, shoe2;
shoe1.style = 'A';
shoe1.price = 9.99;
cout << shoe1.style << " $" << shoe1.price << endl;
shoe2 = shoe1;
shoe2.price = shoe2.price/9;
cout << shoe2.style << " $" << shoe2.price << endl;
```

- 3. 以下结构定义中有什么错误？您的编译器对此错误给出什么消息？用您自己的话说明错误是什么。

```cpp
struct Stuff
{
   int b;
   int c;
}
int main( )
{
   Stuff x;
   //other code
}
```

- 4. 鉴于以下结构定义：

```cpp
struct A
{
   int member_b;
   int member_c;
};
```

声明 x 具有此结构类型。将 x 的成员 member_b 和 member_c 分别初始化为值 1 和 2。

(注意：这请求的是初始化，而不是对成员的赋值。这一区别很重要，将在后面的章节中说明。)

- 5. 以下是结构类型的一个初始化。说明每个初始化会发生什么。注意这些初始化中的任何问题。

```cpp
struct Date
{
    int month;
    int day;
    int year;
};
```

- a. Date due_date = {12, 21};
- b. Date due_date = {12, 21, 20, 22};
- c. Date due_date = {12, 21, 20, 22};
- d. Date due_date = {12, 21, 22};

- 6. 为由一个人工资率、已累积假期（即若干整数天）和状态（按小时或按月薪）组成的记录编写一个结构类型定义。将状态表示为两个 char 值 'H' 和 'S' 之一。将类型命名为 EmployeeRecord。

- 7. 为以下函数声明提供一个函数定义。（ShoeType 类型在自测练习 2 中给出。）

```cpp
void read_shoe_record(ShoeType& new_shoe);
//Fills new_shoe with values read from the keyboard.
```

- 8. 为以下函数声明提供一个函数定义。（ShoeType 类型在自测练习 2 中给出。）

```cpp
ShoeType discount(ShoeType old_record);
//Returns a structure that is the same as its argument,
//but with the price reduced by 10%.
```

- 9. 为名为 StockRecord 的类型提供结构定义，该类型有两个成员变量，一个名为 shoe_info，类型为自测练习 2 中给出的 ShoeType，另一个名为 arrival_date，类型为自测练习 5 中给出的 Date。

- 10. 声明一个 StockRecord 类型的变量（在上一练习中给出），并编写一条语句，将到达日期的年份设置为 2006。

## 10.2 类

> 我不在乎加入任何愿意接纳我为会员的俱乐部。
> 格鲁乔·马克斯，《格鲁乔书信》

### 定义类和成员函数

类是一种数据类型，其变量为对象。在第 6 章中，我们将对象描述为既具有成员函数又能够保存数据值的变量。因此，在 C++ 程序中，类的定义应是一种数据类型定义，它描述变量可以保存哪些类型的值以及成员函数是什么。结构定义描述了其中一些内容。结构是一种定义的类型，它允许您通过定义成员变量来定义结构类型的值。要从结构获得一个类，您只需添加一些成员函数即可。

Display 10.3 中所示的程序给出了一个示例类定义。在那里定义的 DayOfYear 类型是一个类定义，其值为日期，例如 1 月 1 日或 7 月 4 日。这些值可用于记录假期、生日和其他特殊日期。在此 DayOfYear 定义中，月份记录为 int 值，1 代表 1 月，2 代表 2 月，以此类推。月份中的日期记录在第二个 int 成员变量中。类 DayOfYear 具有一个名为 output 的成员函数，该函数没有参数，并将月份和日期值输出到屏幕。让我们详细查看类 DayOfYear 的定义。

成员函数

类 DayOfYear 的定义显示在 Display 10.3 的顶部附近。暂时忽略包含关键字 public 的行。该行仅表示成员变量和函数没有限制。我们将在本章后面解释这一行。类 DayOfYear 定义的其余部分非常类似于结构定义，只是它使用关键字 class 而不是 struct，并且列出了成员函数 output（以及成员变量 month 和 day）。请注意，成员函数 output 仅通过给出其函数声明来列出。成员函数的定义在其他地方给出。（在 C++ 类定义中，您可以随意混合成员变量和成员函数的顺序，但我们将遵循的风格倾向于先列出成员函数，再列出成员变量。）类类型的对象（即变量）的声明方式与预定义类型的变量以及结构变量的声明方式相同。

### 显示 10.3 带有成员函数的类（第 1 部分，共 2 部分）

```cpp
1 //Program to demonstrate a very simple example of a class.
2 //A better version of the class DayOfYear will be given in
3 //Display 10.4.
4 #include <iostream>
5 using namespace std;
6 class DayOfYear
7 {
8 public:
9 void output( );
10 int month;
11 int day;
12 };
13 int main( )
14 {
15 DayOfYear today, birthday;
16 cout << "Enter today's date:\n";
17 cout << "Enter month as a number: ";
18 cin >> today.month;
19 cout << "Enter the day of the month: ";
20 cin >> today.day;
21 cout << "Enter your birthday:\n";
22 cout << "Enter month as a number: ";
23 cin >> birthday.month;
24 cout << "Enter the day of the month: ";
25 cin >> birthday.day;
26 cout << "Today's date is ";
27 today.output( );
28 cout << "Your birthday is ";
29 birthday.output( );
30 if (today.month == birthday.month
31 && today.day == birthday.day)
32 cout << "Happy Birthday!\n";
33 else
34 cout << "Happy Unbirthday!\n";
35 return 0;
36 }
37 //Uses iostream:
38 void DayOfYear::output( )
39 {
40 cout << "month = " << month
41 << ", day = " << day << endl;
```

成员函数声明

对成员函数 output 的调用

成员函数定义

