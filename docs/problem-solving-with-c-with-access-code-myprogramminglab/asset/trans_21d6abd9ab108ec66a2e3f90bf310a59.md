

条形码的第一位和最后一位数字始终是 1。去掉这些数字后，剩下 25 位数字。如果将这 25 位数字每 5 位分成一组，则得到 10100 10100 01010 11000 01001

接下来，考虑每组 5 位数字。每组数字中始终恰好有两个 1。每个数字代表一个数值。从左到右，这些数字编码的值为 7、4、2、1 和 0。将对应的值与数字相乘并计算总和，以获得邮编的最终编码数字。下表显示了 10100 的编码。

| Bar Code Digits | 1 | 0 | 1 | 0 | 0 |
|---|---|---|---|---|---|
| Value | 7 | 4 | 2 | 1 | 0 |
| Product of Digit * Value | 7 | 0 | 2 | 0 | 0 |

Zip Code Digit = 7 + 0 + 2 + 0 + 0 = 9

对每组 5 位数字重复此过程并连接，以获得完整的邮编。有一个特殊值。如果一组 5 位数字的和为 11，则这表示数字 0（这是必要的，因为每组两个数字无法表示零）。示例条形码的邮编解码为 99504。虽然 POSTNET 方案可能看起来不必要地复杂，但其设计允许机器检测扫描邮编时是否出现错误。

编写一个邮编类，用于对美国邮政服务在信封上使用的 5 位条形码进行编码和解码。该类应有两个构造函数。第一个构造函数应以整数形式输入邮编，第二个构造函数应以由 0 和 1 组成的条形码字符串形式输入邮编，如上所述。虽然有两种输入邮编的方式，但内部，该类应仅使用一种格式存储邮编（您可以选择将其存储为条形码字符串或邮编数字）。该类还应至少有两个公共成员函数，一个用于以整数形式返回邮编，另一个用于以字符串形式返回条形码格式的邮编。所有辅助函数应声明为私有。将类定义嵌入到合适的测试程序中。如果将无效条形码传递给构造函数，您的程序应打印错误消息。

14. 考虑一个包含电影信息的类 Movie。该类具有以下属性：
- 电影名称
- MPAA 分级（例如，G、PG、PG-13、R）
- 将电影评为 1（糟糕）的人数
- 将电影评为 2（差）的人数
- 将电影评为 3（一般）的人数
- 将电影评为 4（好）的人数
- 将电影评为 5（优秀）的人数

为电影名称和 MPAA 分级实现具有访问器和修改器函数的类。编写一个函数 addRating()，它以整数作为输入参数。该函数应验证参数是否为 1 到 5 之间的数字，如果是，则递增与输入参数匹配的评分电影人数。例如，如果输入参数为 3，则将电影评为 3 的人数应加 1。编写另一个函数 getAverage，它返回所有电影评分的平均值。最后，添加一个构造函数，允许程序员使用指定的名称和 MPAA 分级创建对象。在构造函数中，评分电影的人数应设置为 0。

通过编写一个 main 函数来测试该类，该函数创建至少两个电影对象，为每个电影添加至少五个评分，并输出每个电影对象的电影名称、MPAA 分级和平均评分。

## 类中的友元、重载运算符和数组 11

- 11.1 友元函数 602
- 编程示例：相等函数 602
- 友元函数 606
- 编程提示：同时定义访问器函数和友元函数 606
- 编程提示：同时使用成员函数和非成员函数 610
- 编程示例：货币类（版本 1）610
- digit_to_int 的实现（可选）617
- 陷阱：数字常量中的前导零 618
- const 参数修饰符 620
- 陷阱：const 的使用不一致 621
- 11.2 运算符重载 625
- 重载运算符 626
- 用于自动类型转换的构造函数 629
- 重载一元运算符 631
- 重载 >> 和 << 632
- 11.3 数组和类 642
- 类的数组 642
- 作为类成员的数组 646
- 编程示例：部分填充数组的类 647
- 11.4 类和动态数组 649
- 编程示例：字符串变量类 650
- 析构函数 653
- 陷阱：作为按值传递参数的指针 656
- 拷贝构造函数 657
- 重载赋值运算符 662

## 引言

本章将教授您更多关于为类定义函数和运算符的技术，包括重载常见运算符（如 *、+ 和 /），以便它们可以与您定义的类一起使用，就像与 int 和 double 等预定义类型一起使用一样。

## 先修知识

本章使用第 2 章至第 10 章的内容。

## 11.1 友元函数

> 信任你的朋友。
> 常见建议

到目前为止，我们已将类操作（如输入、输出、访问器函数等）实现为类的成员函数，但对于某些操作，将其实现为普通（非成员）函数更自然。在本节中，我们将讨论将对象上的操作定义为非成员函数的技术。我们从一个简单的示例开始。

### 编程示例 相等函数

在第 10 章中，我们开发了一个名为 DayOfYear 的类，用于记录日期（例如 1 月 1 日或 7 月 4 日），这可能是节日、生日或其他年度活动。我们提供了该类的逐渐改进的版本。最终版本是在第 10 章的自测练习 23 中生成的。在显示 11.1 中，我们重复了 DayOfYear 类的最终版本，并进一步增强了该类，添加了一个名为 equal 的函数，该函数可以测试两个 DayOfYear 类型的对象，以查看它们的值是否表示相同的日期。

### 显示 11.1 相等函数（第 1 部分，共 3 部分）

```
1 //Program to demonstrate the function equal. The class DayOfYear
2 //is the same as in Self-Test Exercises 23-24 in Chapter 10.
3 #include <iostream>
4 using namespace std;
5
6 class DayOfYear
7 {
8 public:
9     DayOfYear(int the_month, int the_day);
10   //Precondition: the_month and the_day form a
11   //possible date. Initializes the date according
12   //to the arguments.
13
14    DayOfYear( );
15    //Initializes the date to January first.
16
17    void input( );
18
19    void output( );
20
21    int get_month( );
22    //Returns the month, 1 for January, 2 for February, etc.
23
24    int get_day( );
25    //Returns the day of the month.
26
27 private:
28    void check_date( );
29    int month;
30    int day;
31 };
32
33 bool equal(DayOfYear date1, DayOfYear date2);
34 //Precondition: date1 and date2 have values.
35 //Returns true if date1 and date2 represent the same date;
36 //otherwise, returns false.
37
38 int main( )
39 {
40    DayOfYear today, bach_birthday(3, 21);
41
42    cout << "Enter today's date:\n";
43    today.input( );
44    cout << "Today's date is ";
45    today.output( );
46    cout << "]. S. Bach's birthday is ";
```

### 显示 11.1 相等函数（第 2 部分，共 3 部分）

```
41 bach_birthday.output();
42
43 if (equal(today, bach_birthday))
44 cout << "Happy Birthday Johann Sebastian!\n";
45 else
46 cout << "Happy Unbirthday Johann Sebastian!\n";
47 return 0;
48 }
49
50 bool equal(DayOfYear date1, DayOfYear date2)
51 {
52 return ( date1.get_month() == date2.get_month() &&
53 date1.get_day() == date2.get_day() );
54 }
55
56 DayOfYear::DayOfYear(int the_month, int the_day)
57 : month(the_month), day(the_day)
58 {
59 check_date();
60 }
61
62 int DayOfYear::get_month()
63 {
64 return month;
65 }
66
67 int DayOfYear::get_day()
68 {
69 return day;
70 }
71
72 //Uses iostream:
73 void DayOfYear::input( )
74 {
75 cout << "Enter the month as a number: ";
76 cin >> month;
77 cout << "Enter the day of the month: ";
78 cin >> day;
79 }
80
81 //Uses iostream:
82 void DayOfYear::output( )
83 {
84 cout << "month = " << month
85 << ", day = " << day << endl;
86 }
```

> 省略的函数和构造函数定义与第 10 章中的相同。自测练习 14 和 24，但这些细节对于我们在这里所做的工作不是必需的。

