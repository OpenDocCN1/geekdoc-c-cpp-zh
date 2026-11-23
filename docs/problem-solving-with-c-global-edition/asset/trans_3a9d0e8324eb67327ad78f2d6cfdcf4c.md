

## 显示 11.1 相等函数（第 3 部分，共 3 部分）

### 示例对话

```
Enter today's date:
Enter the month as a number: 3
Enter the day of the month: 21
Today's date is month = 3, day = 21
J. S. Bach's birthday is month = 3, day = 21
Happy Birthday Johann Sebastian!
```

假设 today 和 bach_birthday 是类型为 DayOfYear 的两个对象，已赋值表示某些日期。您可以使用以下布尔表达式来测试它们是否表示同一日期：

```
equal1(today, bach_birthday)
```

如果 today 和 bach_birthday 表示同一日期，则对函数 equal1 的此调用返回 true。在显示 11.1 中，此布尔表达式用于控制 if-else 语句。

函数 equal1 的定义很简单。如果两个日期表示同一月和同一日期，则它们相等。equal1 的定义使用访问器函数 get_month 和 get_day 来比较两个对象表示的月份和日期。

请注意，我们没有将函数 equal1 设为成员函数。可以将 equal1 设为类 DayOfYear 的成员函数，但 equal1 比较的是两个类型为 DayOfYear 的对象。如果将 equal1 设为成员函数，则必须决定调用对象应该是第一个日期还是第二个日期。与其任意选择两个日期中的一个作为调用对象，不如以相同的方式处理两个日期。我们将 equal1 设为普通（非成员）函数，以两个日期作为其参数。

## 自我测试练习

- 1. 为名为 before 的函数编写函数定义，该函数接受两个类型为 DayOfYear 的参数（该类型在显示 11.1 中定义）。该函数返回一个 bool 值，如果第一个参数表示的日期早于第二个参数表示的日期，则返回 true；否则返回 false；例如，1 月 5 日早于 2 月 2 日。

## 友元函数

如果您的类具有一整套访问器函数，可以使用访问器函数来定义用于测试相等性或执行任何其他依赖于私有成员变量的计算的函数。但是，虽然这可能让您访问私有成员变量，但可能无法让您高效地访问它们。请再次查看显示 11.1 中给出的函数 equal 的定义。要读取月份，它必须调用访问器函数 get_month。要读取日期，它必须调用访问器函数 get_day。这可行，但如果我们可以直接访问成员变量，代码会更简单、更高效。

显示 11.1 中给出的函数 equal 的更简单、更高效的定义如下：

```
bool equal(DayOfYear date1, DayOfYear date2)
{
    return (date1.month == date2.month &&
            date1.day == date2.day);
}
```

此定义只有一个问题：它是非法的！之所以非法，是因为成员变量 month 和 day 是类 DayOfYear 的私有成员。除非函数是成员函数，否则私有成员变量（和私有成员函数）通常不能在函数体中引用，而 equal 不是类 DayOfYear 的成员函数。但是，有一种方法可以赋予非成员函数与成员函数相同的访问权限。如果我们将函数 equal 设为类 DayOfYear 的友元，则之前的 equal 定义将合法。

### 友元可以访问私有成员

类的友元函数不是类的成员函数，但友元函数可以访问该类的私有成员，就像成员函数一样。友元函数可以直接读取成员变量的值，甚至可以直接更改成员变量的值，例如，在赋值语句中，赋值运算符的一侧是私有成员变量。要将函数设为友元函数，必须在类定义中将其命名为友元。例如，在显示 11.2 中，我们重写了类 DayOfYear 的定义，使函数 equal 成为该类的友元。将函数设为类的友元的方法是在类定义中列出函数声明，并在函数声明前放置关键字 friend。

### 友元不是成员

友元函数通过列出其函数声明添加到类定义中，就像列出成员函数的声明一样，只是在函数声明前加上关键字 friend。但是，友元不是成员函数；相反，它确实是一个普通函数，但对类的数据成员拥有非同寻常的访问权限。友元的定义和调用方式与它作为的普通函数完全相同。特别是，显示 11.2 中所示的函数 equal 的定义在函数头中不包括限定符 DayOfYear::。此外，equal 函数不是通过点运算符调用的。函数 equal 以与任何其他非成员函数接受任何其他类型的参数相同的方式，接受类型为 DayOfYear 的对象作为参数。但是，友元函数定义可以按名称访问类的私有成员变量和私有成员函数，因此它拥有与成员函数相同的访问权限。

## 显示 11.2 作为友元的相等函数

```
//Demonstrates the function equal.
//In this version equal is a friend of the class DayOfYear.
//Include <iostream>
using namespace std;
class DayOfYear
{
public:
    friend bool equal(DayOfYear date1, DayOfYear date2);
    //Precondition: date1 and date2 have values.
    //Returns true if date1 and date2 represent the same date;
    //otherwise, returns false.
    DayOfYear(int the_month, int the_day);
    //Precondition: the_month and the_day form a
    //possible date. Initializes the date according
    //to the arguments.
    DayOfYear( );
    //Initializes the date to January first.
    void input( );
    void output( );
    int get_month( );
    //Returns the month, 1 for January, 2 for February, etc.
    int get_day( );
    //Returns the day of the month.
private:
    void check_date( );
    int month;
    int day;
};
int main( )
{
```

<程序的主体部分与显示 11.1 中相同。>

```
{
bool equal(DayOfYear date1, DayOfYear date2)
{
    return (date1.month == date2.month &&
            date1.day == date2.day);
}
```

<此显示的其余部分（包括示例对话）与显示 11.1 中相同。>

## 编程提示 同时定义访问器函数和友元函数

乍一看，如果将所有基本函数都设为类的友元，那么在类中包含访问器和修改器函数似乎没有必要。毕竟，友元函数可以访问私有成员变量，因此不需要访问器或修改器函数。这并非完全错误。确实，如果将世界上所有函数都设为类的友元，就不需要访问器或修改器函数了。但是，将所有函数都设为友元并不实际。

为了了解为何仍然需要访问器函数，请考虑显示 11.2 中给出的类 DayOfYear 的示例。您可能会在另一个程序中使用此类，而该程序很可能希望对 DayOfYear 对象的月份部分做些什么。例如，该程序可能希望计算当年还剩下多少个月。具体来说，程序的主体部分可能包含以下内容：

```
DayOfYear today;
cout << "Enter today's date: \n";
today.input();
cout << "There are " << (12 - today.get_month())
     << " months left in this year.\n";
```

您不能用 today.month 替换 today.get_month()，因为 month 是类的私有成员。您需要访问器函数 get_month。

您刚刚看到，您肯定需要在类中包含访问器函数。其他情况需要修改器函数。您可能认为，因为通常需要访问器和修改器函数，所以不需要友元。从某种意义上说，这是真的。请注意，您可以将函数 equal 定义为不使用访问器函数的友元（显示 11.2），或者不将其定义为友元而使用访问器函数（如显示 11.1 所示）。在大多数情况下，将函数设为友元的唯一原因是使函数定义更简单、更高效；但有时，这已经足够了。

