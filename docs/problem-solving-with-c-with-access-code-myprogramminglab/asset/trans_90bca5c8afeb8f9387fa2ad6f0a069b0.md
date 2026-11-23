

- c. 在类中，此类部分默认为私有部分。

- d. 在结构体中，此类部分默认为公有部分。

- 19. 一个可能的正确答案如下：

```
double difference(BankAccount account1, BankAccount account2)
{
   return (account1.get_balance() - account2.get_balance());
}
```

请注意，以下内容不正确，因为 balance 是私有成员。

```
double difference(BankAccount account1, BankAccount account2)
{
   return (account1.balance - account2.balance); //ILLEGAL
}
```

- 20. void double_update(BankAccount& the_account)

```
{
   the_account.update();
   the_account.update();
}
```

请注意，由于这不是成员函数，调用 update 时必须提供对象名和点运算符。

- 21. BankAccount new_account(BankAccount old_account)

```
{
   BankAccount temp;
   temp.set(0, old_account.get_rate());
   return temp;
}
```

```
YourClass an_object(42, 'A'); //LEGAL
YourClass another_object; //LEGAL
YourClass yet_another_object(); //PROBLEM
an_object = YourClass(99, 'B'); //LEGAL
an_object = YourClass(); //LEGAL
an_object = YourClass; //ILLEGAL
```

标记为 //PROBLEM 的语句严格来说并不非法，但它的含义可能不符合你的预期。如果你意图将其声明为一个名为 yet_another_object 的对象，那么这是错误的。它是一个名为 yet_another_object、不带参数且返回 YourClass 类型值的函数的正确函数声明，但这并非预期含义。从实际角度来看，你大概可以将其视为非法。声明一个名为 yet_another_object 并使用默认构造函数进行初始化的对象的正确方式如下：

```
YourClass yet_another_object;
```

- 23. 修改后的类定义如下：

```
class DayOfYear
{
public:
    DayOfYear(int the_month, int the_day);
    //Precondition: the_month and the_day form a
    //possible date. Initializes the date according to
    //the arguments.
    DayOfYear();
    //Initializes the date to January first.
    void input();
    void output();
    int get_month();
    //Returns the month, 1 for January, 2 for February, etc.
    int get_day();
    //Returns the day of the month.
private:
    void check_date();
    int month;
    int day;
};
```

请注意，我们省略了成员函数 set，因为构造函数使得 set 变得多余。你还必须添加以下函数定义（并删除 DayOfYear::set 的函数定义）：

```
DayOfYear::DayOfYear(int the_month, int the_day)
{
    month = the_month;
    day = the_day;
    check_date();
}
```

```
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
    //Body intentionally empty.
}
```

- 25. 所有成员变量都应为私有。作为抽象数据类型（ADT）接口一部分的成员函数（即作为 ADT 操作的成员函数）应为公有。你也可以拥有仅在其他成员函数定义中使用的辅助帮助函数。这些辅助函数应为私有。

- 26. 所有私有成员变量的声明都是实现的一部分。（不应有公有成员变量。）类中所有公有成员函数的函数声明（这些声明列在类定义中）以及这些函数声明的说明性注释都是接口的一部分。所有私有成员函数的函数声明都是实现的一部分。所有成员函数定义（无论函数是公有还是私有）都是实现的一部分。

- 27. 你只需阅读接口部分。也就是说，你只需阅读类中公有成员的函数声明（这些声明列在类定义中）以及这些函数声明的说明性注释。你无需阅读任何私有成员函数的函数声明、私有成员变量的声明、公有成员函数的定义或私有成员函数的定义。

- 28. BankAccount::BankAccount(int dollars, int cents,
double rate) : dollars_part(dollars),
cents_part(cents), interest_rate(fraction(rate))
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

- 31. 可以，派生类将拥有相同函数的访问权限。在第 15 章中，我们将讨论如何使函数对 SportsCar 类对象和 Automobile 类对象执行不同的操作。

## 编程项目

访问 www.myprogramminglab.com 在线完成许多编程项目并获得即时反馈。

![](img/298fcbdcc3d8829b3c53e1cb0b8e9bd9_625_0.png)

- 1. 为一个班级编写一个成绩评定程序，采用以下评分政策：

  - a. 有两次小测验，每次按 10 分制评分。

  - b. 有一次期中考试和一次期末考试，每次按 100 分制评分。

  - c. 期末考试占成绩的 50%，期中考试占 25%，两次小测验合计占 25%。（不要忘记对小测验分数进行归一化。在计算平均值之前，应将其转换为百分制。）

任何分数在 90 分或以上为 A，80 分或以上（但低于 90 分）为 B，70 分或以上（但低于 80 分）为 C，60 分或以上（但低于 70 分）为 D，低于 60 分为 F。

该程序将读取学生的分数并输出学生的记录，该记录包括两次小测验和两次考试的分数，以及学生整个课程的平均分数和最终等级。为学生记录定义并使用一个结构体。如果这是课堂作业，请向教师询问输入/输出应使用键盘和屏幕还是文件。如果使用文件，请向教师询问文件名的说明。

- 2. 重做编程项目 1（或第一次做），但这次将学生记录类型设为类类型而非结构体类型。学生记录类应包含编程项目 1 中描述的所有输入数据的成员变量、一个用于学生整个课程加权平均分数的成员变量，以及一个用于学生最终等级的成员变量。将所有成员变量设为私有。包括以下各项的成员函数：用于将每个成员变量设置为作为函数参数给定的值的成员函数、用于从每个成员变量检索数据的成员函数、一个 `void` 函数（用于计算学生整个课程的加权平均分数并设置相应的成员变量），以及一个 `void` 函数（用于计算学生的最终等级并设置相应的成员变量）。

- 3. 将显示 10.1 中的 CDAccount 重新定义为类而非结构体。使用与显示 10.1 相同的成员变量，但将其设为私有。包括以下各项的成员函数：一个用于返回初始余额，一个用于返回到期时的余额，一个用于返回利率，以及一个用于返回期限。包括一个将所有成员变量设置为任何指定值的构造函数，以及一个默认构造函数。将类定义嵌入测试程序中。

![](img/298fcbdcc3d8829b3c53e1cb0b8e9bd9_626_0.png)

- 4. 重做编程项目 3 中 CDAccount 类的定义，使其具有相同的接口但不同的实现。新实现在许多方面与显示 10.7 中给出的 BankAccount 类的第二个实现类似。你对 CDAccount 类的新实现将把余额记录为两个 `int` 类型的值：一个用于美元，一个用于美分。利率的成员变量将以分数而非百分比形式存储利率。例如，利率 4.3% 将存储为 `double` 类型的值 0.043。以与显示 10.1 相同的方式存储期限。

- 5. 为名为 CounterType 的类型定义一个类。此类型的对象用于计数，因此它记录一个非负整数计数。包括一个将计数器设置为零的默认构造函数和一个带有一个参数的构造函数，用于将计数器设置为其参数指定的值。包括用于将计数增加 1 和减少 1 的成员函数。确保没有成员函数允许计数器的值变为负数。此外，包括一个返回当前计数值的成员函数和一个将计数输出到流的成员函数。用于输出的成员函数将具有一个类型为 `ostream` 的形式参数，用于接收输出的输出流。将类定义嵌入测试程序中。

- 6. 定义一个名为 Month 的类，作为月份的抽象数据类型。你的类将具有一个类型为 `int` 的成员变量来表示月份

