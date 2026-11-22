

```cpp
int main(void)
{
    stemp s[3];
    int i, t;
    for(i = 0; i < 3; i++)
    {
        cout << "Enter type [1 for int, 2 for float, 3 for double \n";
        cin >> t;
        cout << "Enter name \n";
        cin >> s[i].name;
        if (t == 1)
        {
            cout << "Enter an integer value \n";
            cin >> s[i].u.i;
        }
        else if (t == 2)
        {
            cout << "Enter a float value \n";
            cin >> s[i].u.f;
        }
        else
        {
            cout << "Enter a double value \n";
            cin >> s[i].u.d;
        }
        s[i].type = t;
    }
    for(i = 0; i < 3; i++)
    {
        if (s[i].type == 1)
        {
            cout << "integer" << setw(10) << s[i].name
                 << setw(5) << s[i].u.i << "\n";
        }
        else if (s[i].type == 2)
        {
            cout << "float " << setw(10) << s[i].name
                 << setw(5) << s[i].u.f << "\n";
        }
        else
        {
            cout << "double" << setw(10) << s[i].name
                 << setw(5) << s[i].u.d << "\n";
        }
    }
    return 0;
}
```

输入-输出：
输入类型 [1 表示 int，2 表示 float，3 表示 double ]
1
输入名称
counter
输入一个整数值
10
输入类型 [1 表示 int，2 表示 float，3 表示 double ]
2
输入名称
salary
输入一个浮点数值
23000
输入类型 [1 表示 int，2 表示 float，3 表示 double ]
3
输入名称
Total
输入一个双精度数值
23400000.00

整数       counter       10
浮点数     salary        23000.00
双精度     Total         23400000.00

## 说明

在程序 10.17 中，联合模板 utemp 定义了三个成员 i、f 和 d，类型分别为 int、float 和 double。已知，union utemp 类型的变量在任意给定时间点只能存储其中一种类型的值。结构体 struct stemp 定义了三个成员 type、name 和 u，类型分别为 int、char 数组和 union utemp 类型。因此，struct stemp 类型的变量将存储符号表的一条记录，包含三个字段：整数值（name）、变量名（name）及其值（u）。请注意，在 struct stemp 类型的数组 s 中，不同记录的成员 u 存储的是整数值、浮点数值或双精度值之一，而 u 中存储的值的类型通过存储类型所分配的数字代码（1 表示整数，2 表示浮点数，3 表示双精度数）来记住。

## 10.9.2 结构体嵌套于联合体中

沿着在结构体中嵌套联合体的思路，我们甚至可以考虑将结构体作为联合体的成员。以下示例说明了这一点：

```cpp
struct date
{
int day, month, year;
};
union emp
{
int age;
date dob;
};
```

emp 类型的变量可用于存储某人的年龄或其出生日期。

## 10.9.3 联合体中的数组

以下示例说明，我们可以将数组作为联合体的成员：

```cpp
union student
{
   int reg_no;
   char name[20];
}
```

在 student 类型的变量中，可以存储学生的 reg_no 或 name 之一。

## 10.9.4 匿名联合体

我们知道，联合体的概念使我们能够使用单个内存位置存储多个成员，这些成员可能属于不同类型，且一次只能访问一个。每个成员都通过点运算符来访问，点运算符左侧是联合体的标记名，右侧是成员名本身。C++ 允许我们定义没有标记名的联合体。这些联合体称为 **匿名联合体**。匿名联合体的成员无需借助点运算符即可访问。

```cpp
union
{
   type m1;
   type m2;
   type m3;
   :
   :
   type mn;
};
```

例如，语句 m1 = 10; 是有效的。请注意联合体中成员 m1 没有标记名和点运算符。

## 程序 10.18 说明匿名联合体

```cpp
#include <iostream.h>

int main(void)
{
   union
   {
      int qty_in_stock;
      int qty_balance;
   };
   int qty_sold;

   qty_in_stock = 100;
   cout << "Enter the quantity sold \n";
   cin >> qty_sold;

   qty_in_stock -= qty_sold;

   cout << "Qty_balance =" << qty_balance << "\n";

   return 0;
}
```

输入-输出：
输入销售数量
25
qty_balance = 75

## 说明

在程序 10.18 中，联合体定义了两个 int 类型的成员 qty_in_stock 和 qty_balance。该联合体没有关联的标记名。联合体的成员现在可以像任何其他 int 类型变量一样使用。语句 qty_in_stock = 100; 将值 100 赋给该成员。在 main() 中接受 int 类型局部变量 qty_sold 的值后，将执行语句 qty_in_stock -= qty_sold;。此后，qty_in_stock 减少 100。然后使用成员 qty_balance 显示该成员的值，qty_balance 是内存位置内容更直观的名称。全局匿名联合体应声明为 static。

## 10.10 位段

假设程序中的一个变量取值为 0 或 1。由于 0 和 1 都是整数，我们可能倾向于声明一个 int 类型的变量。int 类型变量占用 2 字节内存空间。仔细查看变量将取的值会发现，仅 1 位就足够了。当使用 int 类型变量时，16 位（2 字节 = 16 位）中只有一位会被使用。剩余的 15 位被浪费！但我们无法决定为变量分配多少位。是否有办法利用剩余的 15 位？位段的概念回答了这个问题。

位段基本上是内存字中一组相邻的位。结构体的成员可以包含位段。通过将位段作为结构体的成员，我们可以将多个信息项打包到一个字中，从而优化内存使用。低级指令（由操作码、寻址方式说明符和操作数地址组成）就是以这种方式打包到单个字中的。

使用位段定义结构体模板的语法如下：

```cpp
struct tag_name
{
    data-type m1 : size;
    data-type m2 : size;
    .
    .
    .
    data-type mn : size;
};
```

data-type 只能是 int 或 unsigned int。size 可从 1 变化到 16，即内存的字长。

### 需要注意的事项：

- 1. 位段不能组成数组。
- 2. 无法获取位段的地址。因此，指向位段的指针概念不存在。
- 3. 如果位段无法放入一个字中，则该位段将放入下一个字。
- 4. 结构体中的某些成员也可以是普通数据类型。

## 程序 10.19 说明位段的概念

```cpp
#include <iostream.h>
struct temp
{
 int a : 3;
 int b : 3;
 unsigned int c : 2;
};
int main(void)
{
 temp t;
 t.a = 3;
 t.b = 2;
 t.c = 3;
 cout << "t.a = " << t.a << "\n";
 cout << "t.b = " << t.b << "\n";
 cout << "t.c = " << t.c << "\n";
 cout << "size = " << sizeof(struct temp);
 return 0;
}
```

### 输入-输出：

t.a = 3
t.b = 2
t.c = 3
size = 1

## 说明

在程序 10.19 中，结构体 temp 定义了三个位段成员 a、b 和 c。成员 a 和 b 为 int 类型，大小为三位。因此，a 和 b 表示的值的范围为 –4 到 3（–2^2 到 2^2–1）。位段成员 c 为 unsigned int 类型，大小为三位。因此，c 可以存储的值的范围为 0 到 3（0 到 2^3–1）。temp 类型的变量需要 1 字节内存。可以看出，三个数据项可以存储在 1 字节内存中。

## 程序 10.20 说明位段

```cpp
#include <iostream.h>
#include <iomanip.h>
struct date
{
unsigned int day : 5;
unsigned int month : 4;
unsigned int year : 7;
};

struct emp
{
    date doj;
    unsigned mar_status : 2;
    unsigned grade : 2;
    int emno;
    char name[20];
    float salary;
};

int main(void)
{
    emp e;
    unsigned int day, month, year, mar_status, grade;
    cout << "Enter emno, name and salary \n";
    cin >> e.emno >> e.name >> e.salary;
    cout << "Enter date of joining \n";
    cin >> day >> month >> year;
    e.doj.day = day;
    e.doj.month = month;
    e.doj.year = year;
    cout << "Enter marital status [1-3] \n";
    cin >> mar_status;
    e.mar_status = mar_status;
    cout << "Enter grade [1-3] \n";
    cin >> grade;
    e.grade = grade;
    cout << setw(6) << e.emno << setw(10) << e.name << setw(9) << e.salary;
    cout << e.doj.day << "/" << e.doj.month << "/" << e.doj.year;
    cout << e.mar_status << e.grade;
    return 0;
}
```

### 输入-输出：

输入 emno、姓名和薪水
121
Raghav
2345
输入入职日期
12

