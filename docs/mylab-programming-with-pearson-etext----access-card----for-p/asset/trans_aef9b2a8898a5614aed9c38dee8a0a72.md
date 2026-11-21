

yet_another_object 将使用默认构造函数进行初始化，具体如下：

```
YourClass yet_another_object;
```

- 23. 修改后的类定义如下：

```
class DayOfYear
{
public:
    DayOfYear(int the_month, int the_day);
    // Precondition: the_month and the_day form a
    // possible date. Initializes the date according to
    // the arguments.
    DayOfYear();
    // Initializes the date to January first.
    void input();
    void output();
    int get_month();
    // Returns the month, 1 for January, 2 for February, etc.
    int get_day();
    // Returns the day of the month.
private:
    void check_date();
    int month;
    int day;
};
```

请注意，我们已省略成员函数 set，因为构造函数使得 set 变得多余。你还必须添加以下函数定义（并删除 DayOfYear::set 的函数定义）：

```
DayOfYear::DayOfYear(int the_month, int the_day)
{
    month = the_month;
    day = the_day;
    check_date();
}
DayOfYear::DayOfYear()
{
    month = 1;
    day = 1;
}
```

- 24. 类定义与上一题相同。构造函数定义将更改为以下内容：

```
DayOfYear::DayOfYear(int the_month, int the_day)
: month(the_month), day(the_day)
{
    check_date();
}
DayOfYear::DayOfYear() : month(1), day(1)
{
    // Body intentionally empty.
}
```

- 25. 所有成员变量都应为私有。作为抽象数据类型（ADT）接口一部分的成员函数（即作为 ADT 操作的成员函数）应为公有。你也可以拥有仅用于其他成员函数定义的辅助帮助函数。这些辅助函数应为私有。

- 26. 所有私有成员变量的声明都是实现的一部分。（不应有公有成员变量。）类中所有公有成员函数的函数声明（这些声明列在类定义中）以及这些函数声明的解释性注释都是接口的一部分。所有私有成员函数的注释声明都是实现的一部分。所有成员函数定义（无论函数是公有还是私有）都是实现的一部分。

- 27. 你只需阅读接口部分。也就是说，你只需阅读类中公有成员的函数声明（这些声明列在类定义中）以及这些函数声明的解释性注释。你无需阅读任何私有成员函数的注释声明、私有成员变量的声明、公有成员函数的定义或私有成员函数的定义。

- 28. BankAccount::BankAccount(int dollars, int cents, double rate) : dollars_part(dollars), cents_part(cents), interest_rate(fraction(rate))
{
    if ((dollars < 0) || (cents < 0) || (rate < 0))
    {
        cout << "Illegal values for money or interest rate.\n";
        exit(1);
    }
}

BankAccount::BankAccount(int dollars, double rate)
: dollars_part(dollars), cents_part(0),
interest_rate(fraction(rate))
{
    if ((dollars < 0) || (rate < 0))
    {
        cout << "Illegal values for money or interest rate.\n";
        exit(1);
    }
}

- 29. 为父类定义的函数和数据可以在派生类中使用，从而无需在派生类中重新定义这些函数和数据。这增强了可维护性，因为现在多个类之间没有代码重复，因此代码中可能需要更改的位置只有一个。此外，继承提供了一种干净的方式来隔离仅适用于派生类的代码。由于此类代码仅出现在派生类的定义中，因此通常更易于阅读。

- 30. 不可以，但派生类可以通过公有函数间接访问父类的私有成员变量。

- 31. 可以，派生类将拥有相同函数的访问权限。在第 15 章中，我们将讨论如何使函数对 SportsCar 类的对象和 Automobile 类的对象执行不同的操作。

## 实践程序

实践程序通常可以通过一个直接应用本章所介绍编程原则的短程序来解决。

- 1. 将显示 10.1 中的 CDAccount 重新定义为类而不是结构体。使用与显示 10.1 相同的成员变量，但将其设为私有。包括以下每一项的成员函数：一个用于返回初始余额，一个用于返回到期余额，一个用于返回利率，一个用于返回期限。包括一个构造函数，用于将所有成员变量设置为任何指定的值，以及一个默认构造函数。将类定义嵌入测试程序中。

![](img/5a11fc34633840a56950175c34ea4b9c_641_0.png)

- 2. 重新实践程序 1 中的类 CDAccount 定义，使其具有相同的接口但不同的实现。新实现在许多方面与显示 10.7 中给出的类 BankAccount 的第二个实现相似。你对类 CDAccount 的新实现将把余额记录为两个 int 类型的值：一个用于美元，一个用于美分。利率的成员变量将以分数而非百分比形式存储利率。例如，利率 4.3% 将存储为 double 类型的值 0.043。以与显示 10.1 相同的方式存储期限。

- 3. 为名为 CounterType 的类型定义一个类。此类型的对象用于计数事物，因此它记录一个非负整数计数。包括一个将计数器设置为零的默认构造函数和一个带有一个参数的构造函数，用于将计数器设置为其参数指定的值。包括用于将计数增加 1 和减少 1 的成员函数。确保没有成员函数允许计数器的值变为负数。此外，包括一个返回当前计数值的成员函数和一个将计数输出到流的成员函数。用于执行输出的成员函数将具有一个类型为 ostream 的形式参数，用于接收输出的输出流。将类定义嵌入测试程序中。

## 编程项目

编程项目比实践程序需要更多的问题解决能力，通常可以用多种不同的方式解决。访问 www.myprogramminglab.com 在线完成许多这些编程项目并获得即时反馈。

- 1. 为一个班级编写一个评分程序，采用以下评分政策：

  - a. 有两次小测验，每次按 10 分制评分。
  - b. 有一次期中考试和一次期末考试，每次按 100 分制评分。
  - c. 期末考试占成绩的 50%，期中考试占 25%，两次小测验合计占 25%。（不要忘记归一化小测验分数。在平均计算之前，应先将其转换为百分比。）

任何分数在 90 分或以上为 A，80 分或以上（但低于 90 分）为 B，70 分或以上（但低于 80 分）为 C，60 分或以上（但低于 70 分）为 D，低于 60 分为 F。

该程序将读取学生的分数并输出学生的记录，该记录包括两次小测验和两次考试的分数，以及学生整个课程的平均分数和最终字母等级。为学生记录定义并使用一个结构体。如果这是课堂作业，请向你的教师询问输入/输出应使用键盘和屏幕还是使用文件。如果要使用文件，请向教师询问文件名的说明。

- 2. 重新实现编程项目 1（或第一次实现），但这次将学生记录类型设为类类型而不是结构体类型。学生记录类应具有编程项目 1 中描述的所有输入数据的成员变量，以及学生整个课程的加权平均分数的成员变量，以及学生最终字母等级的成员变量。将所有成员变量设为私有。包括以下每一项的成员函数：用于将每个成员变量设置为作为函数参数给定的值的成员函数，用于从每个...检索数据的成员函数

