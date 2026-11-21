

## DISPLAY 11.1 相等函数（第 3 部分，共 3 部分）

### 示例对话

```
Enter today's date:
Enter the month as a number: 3
Enter the day of the month: 21
Today's date is month = 3, day = 21
J. S. Bach's birthday is month = 3, day = 21
Happy Birthday Johann Sebastian!
```

假设 today 和 bach_birthday 是类型为 DayOfYear 的两个对象，它们已被赋予表示某些日期的值。你可以使用以下布尔表达式来测试它们是否表示同一日期：

```
equal(today, bach_birthday)
```

对函数 equal 的此次调用，如果 today 和 bach_birthday 表示同一日期，则返回 true。在 Display 11.1 中，此布尔表达式用于控制 if-else 语句。

函数 equal 的定义很简单。如果两个日期表示相同的月份和相同的日期，则它们相等。equal 的定义使用访问器函数 get_month 和 get_day 来比较两个对象所表示的月份和日期。

请注意，我们没有将函数 equal 设为成员函数。可以将 equal 设为类 DayOfYear 的成员函数，但 equal 比较的是两个 DayOfYear 类型的对象。如果将 equal 设为成员函数，你必须决定调用对象应该是第一个日期还是第二个日期。与其任意选择两个日期中的一个作为调用对象，不如我们以相同的方式处理两个日期。我们将 equal 设为普通（非成员）函数，它接受两个日期作为其参数。

## SELF-TEST EXERCISE

- 1. 为名为 before 的函数编写函数定义，该函数接受两个类型为 DayOfYear 的参数（DayOfYear 在 Display 11.1 中定义）。该函数返回一个 bool 值，如果第一个参数表示的日期早于第二个参数表示的日期，则返回 true；否则，该函数返回 false；例如，1 月 5 日早于 2 月 2 日。

## 友元函数

如果你的类有一整套访问器函数，你可以使用访问器函数来定义一个用于测试相等性或执行任何其他依赖于私有成员变量的计算的函数。但是，虽然这可能让你访问私有成员变量，但可能无法让你高效地访问它们。请再看一遍 Display 11.1 中给出的函数 == 的定义。要读取月份，它必须调用访问器函数 get_month。要读取日期，它必须调用访问器函数 get_day。这可行，但如果我们可以直接访问成员变量，代码会更简单、更高效。

Display 11.1 中给出的函数 == 的一个更简单、更高效的定义如下：

```
bool ==(DayOfYear date1, DayOfYear date2)
{
    return (date1.month == date2.month &&
            date1.day == date2.day);
}
```

这个定义只有一个问题：它是非法的！之所以非法，是因为成员变量 month 和 day 是类 DayOfYear 的私有成员。除非函数是成员函数，否则私有成员变量（和私有成员函数）通常不能在函数体中引用，而 == 不是类 DayOfYear 的成员函数。但是，有一种方法可以给非成员函数与成员函数相同的访问权限。如果我们将函数 == 设为类 DayOfYear 的友元，那么 == 的前一个定义将是合法的。

### 友元可以访问私有成员

类的友元函数不是类的成员函数，但友元函数可以访问该类的私有成员，就像成员函数一样。友元函数可以直接读取成员变量的值，甚至可以直接更改成员变量的值，例如，使用赋值语句，其中私有成员变量位于赋值运算符的一侧。要将函数设为友元函数，你必须在类定义中将其命名为友元。例如，在 Display 11.2 中，我们重写了类 DayOfYear 的定义，使函数 == 成为该类的友元。你通过在类定义中列出函数声明，并在函数声明前放置关键字 friend，来将函数设为类的友元。

### 友元不是成员

友元函数通过列出其函数声明添加到类定义中，就像你列出成员函数的声明一样，只是你在函数声明前加上关键字 friend。但是，友元不是成员函数；相反，它确实是一个普通函数，但对类的数据成员具有非凡的访问权限。友元的定义和调用方式与它作为普通函数完全相同。特别是，Display 11.2 中显示的 == 函数定义不

## DISPLAY 11.2 作为友元的相等函数

```
1 //Demonstrates the function equal.
2 //In this version equal is a friend of the class DayOfYear.
3 #include <iostream>
4 using namespace std;
5
6 class DayOfYear
7 {
8 public:
9     friend bool equal(DayOfYear date1, DayOfYear date2);
10     //Precondition: date1 and date2 have values.
11     //Returns true if date1 and date2 represent the same date;
12     //otherwise, returns false.
13     DayOfYear(int the_month, int the_day);
14     //Precondition: the_month and the_day form a
15     //possible date. Initializes the date according
16     //to the arguments.
17     DayOfYear( );
18     //Initializes the date to January first.
19     void input( );
20     void output( );
21     int get_month( );
22     //Returns the month, 1 for January, 2 for February, etc.
23     int get_day( );
24     //Returns the day of the month.
25 private:
26     void check_date( );
27     int month;
28     int day;
29 };
30
31 int main( )
32 {
```

<程序的主体部分与 Display 11.1 相同。>

```
33 }
34
35 bool equal(DayOfYear date1, DayOfYear date2)
36 {
37     return (date1.month == date2.month &&
38             date1.day == date2.day);
39 }
40
```

<此显示的其余部分，包括示例对话，与 Display 11.1 相同。>

> 请注意，私有成员变量 month 和 day 可以通过名称访问。

不包括函数标题中的限定符 DayOfYear::。另外，equal 函数不是通过点运算符调用的。函数 equal 以与任何其他非成员函数接受任何其他类型的参数相同的方式接受 DayOfYear 类型的对象作为参数。但是，友元函数定义可以通过名称访问类的私有成员变量和私有成员函数，因此它具有与成员函数相同的访问权限。

## 编程提示 同时定义访问器函数和友元函数

你可能会觉得，如果将所有基本函数都设为类的友元，那么就不需要在类中包含访问器和修改器函数了。毕竟，友元函数可以访问私有成员变量，因此不需要访问器或修改器函数。这并非完全错误。如果你将世界上所有函数都设为类的友元，你确实不需要访问器或修改器函数。但是，将所有函数都设为友元是不切实际的。

为了理解你为何仍然需要访问器函数，请考虑 Display 11.2 中给出的类 DayOfYear 的示例。你可能会在另一个程序中使用这个类，而那个程序很可能想要对 DayOfYear 对象的月份部分做些什么。例如，该程序可能想要计算一年中还剩下多少个月份。具体来说，程序的主体部分可能包含以下内容：

```
DayOfYear today;
cout << "Enter today's date: \n";
today.input();
cout << "There are " << (12 - today.get_month())
     << " months left in this year.\n";
```

你不能将 today.get_month() 替换为 today.month，因为 month 是类的私有成员。你需要访问器函数 get_month。

你刚刚看到，你肯定需要在类中包含访问器函数。其他情况需要修改器函数。你可能会认为，因为你通常需要访问器和修改器函数，所以不需要友元。从某种意义上说，这是真的。请注意，你可以将函数 equal 定义为友元并使用访问器函数（如在 Display 11.2 中），或者不将其定义为友元并使用访问器函数（如在 Display 11.1 中）。在大多数情况下，将函数设为友元的唯一原因是使函数定义更简单、更高效；但有时，这已经足够了。

