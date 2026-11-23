

cout << "The sum of " << net_pay << " Dollars\n";
cout << "\n";
cout << "Check Stub: NOT NEGOTIABLE\n";
cout << "Employee Number: " << ssn << endl;
cout << "Hourly Employee. \nHours worked: " << hours
<< " Rate: " << wage_rate << " Pay: " << net_pay
<< endl;
cout << "\n";

在派生类 HourlyEmployee 中，继承的成员变量 name、net_pay 和 ssn 可以通过名称访问，前提是它们在基类 Employee 中被标记为 protected（而不是 private）。然而，在任何不是从类 Employee 派生的类中，这些成员变量都被视为标记为 private。

在基类中标记为 protected 的成员变量，在任何派生类中都表现得好像也被标记为 protected。例如，假设你定义了类 HourlyEmployee 的派生类 PartTimeHourlyEmployee。类 PartTimeHourlyEmployee 继承类 HourlyEmployee 的所有成员变量，包括 HourlyEmployee 从类 Employee 继承的成员变量。因此，类 PartTimeHourlyEmployee 将拥有成员变量 net_pay、name 和 ssn。如果这些成员变量在类 Employee 中被标记为 protected，那么它们可以在类 PartTimeHourlyEmployee 的函数定义中通过名称使用。除了派生类（以及派生类的派生类等）之外，标记为 protected 的成员变量的处理方式与标记为 private 相同。

我们主要讨论 protected 成员变量，是因为你会看到它们被使用，并且应该熟悉它们。许多，但并非所有编程权威都认为使用 protected 成员变量是不良风格。他们说这违背了隐藏类实现的原则，所有成员变量都应该标记为 private。如果所有成员变量都标记为 private，则继承的成员变量不能在派生类函数定义中通过名称访问。然而，这并不像听起来那么糟糕。继承的 private 成员变量可以通过调用继承的函数间接访问，这些函数要么读取要么更改继承的 private 变量。由于权威观点不一，你必须自己决定是否使用 protected 成员。

## protected 成员

如果在类的成员变量前使用限定符 protected，而不是 private 或 public，那么对于除了派生类（或派生类的派生类等）之外的任何类或函数，情况与该成员变量标记为 `private` 相同。
然而，在派生类的成员函数定义中，该变量可以通过名称访问。同样，如果在类的成员函数前使用限定符 `protected`，那么对于除了派生类（或派生类的派生类等）之外的任何类或函数，情况与该成员函数标记为 `private` 相同。
然而，在派生类的成员函数定义中，可以使用 protected 函数。
继承的 protected 成员在派生类中被继承，就好像它们在派生类中被标记为 `protected`。换句话说，如果一个成员在基类中被标记为 `protected`，那么它可以在所有派生类的定义中通过名称访问，而不仅仅是直接从基类派生的那些类。

## 自测练习

- 1. 以下程序是否合法（假设已添加适当的 #include 和 using 指令）？

```cpp
void show_employee_data(const Employee object);

int main()
{
    HourlyEmployee joe("Mighty Joe",
        "123-45-6789", 20.50, 40);
    SalariedEmployee boss("Mr. Big Shot",
        "987-65-4321", 10500.50);
    show_employee_data(joe);
    show_employee_data(boss);

    return 0;
}

void show_employee_data(const Employee object)
{
    cout << "Name: " << object.get_name() << endl;
    cout << "Social Security Number: "
        << object.get_ssn() << endl;
}
```

- 2. 为类 SmartBut 给出一个定义，它是基类 Smart 的派生类，我们在此为你复现 Smart 类。无需考虑 #include 指令或命名空间细节。

```cpp
class Smart
{
   public:
      Smart( );
      void print_answer( ) const;
   protected:
      int a;
      int b;
};
```

该类应有一个额外的数据字段 crazy，类型为 bool，一个不带参数且返回 bool 类型值的额外成员函数，以及合适的构造函数。新函数名为 is_crazy。你不需要给出任何实现，只需给出类定义。

- 3. 以下是否是自测练习 2 中讨论的派生类 SmartBut 的成员函数 is_crazy 的合法定义？请解释你的答案。（请记住，问题问的是是否合法，而不是是否是一个合理的定义。）

```cpp
bool SmartBut::is_crazy( ) const
{
   if (a > b)
      return false;
   else
      return true;
}
```

## 成员函数的重定义

在派生类 HourlyEmployee 的定义中（显示 15.3），我们给出了新成员函数 set_rate、get_rate、set_hours 和 get_hours 的声明。我们还只给出了从类 Employee 继承的成员函数中仅一个函数的声明。未给出函数声明的继承成员函数（例如 set_name 和 set_ssn）将保持不变地继承。它们在类 HourlyEmployee 中的定义与在基类 Employee 中的定义相同。当你定义像 HourlyEmployee 这样的派生类时，你只列出那些你希望更改定义并在派生类中具有不同定义的继承成员函数的函数声明。如果你查看显示 15.5 中给出的类 HourlyEmployee 的实现，你会发现我们已经重新定义了继承的成员函数 print_check。类 SalariedEmployee 也为成员函数 print_check 给出了新定义，如显示 15.6 所示。而且，这两个类给出了彼此不同的定义。函数 print_check 在派生类中被重新定义。

### 重新定义继承的函数

派生类继承属于基类的所有成员函数（以及成员变量）。但是，如果派生类需要为继承的成员函数提供不同的实现，则该函数可以在派生类中重新定义。当成员函数被重新定义时，即使声明与基类中的相同，你也必须在派生类的定义中列出其声明。如果你不希望重新定义从基类继承的成员函数，则它不会出现在派生类的定义中。

## 显示 15.6 派生类 SalariedEmployee 的实现（第 1 部分，共 2 部分）

```cpp
//This is the file salariedemployee.cpp.
//This is the implementation for the class SalariedEmployee.
//The interface for the class SalariedEmployee is in
//the header file salariedemployee.h.
#include <iostream>
#include <string>
#include "salariedemployee.h"
using namespace std;

namespace employeessavitch
{
SalariedEmployee::SalariedEmployee( ) : Employee( ), salary(0)
{
//deliberately empty
}
SalariedEmployee::SalariedEmployee(string the_name, string the_number,
double the_weekly_salary)
: Employee(the_name, the_number), salary(the_weekly_salary)
{
//deliberately empty
}
double SalariedEmployee::get_salary( ) const
{
return salary;
}
void SalariedEmployee::set_salary(double new_salary)
{
salary = new_salary;
}
```

## 显示 15.6 派生类 SalariedEmployee 的实现（第 2 部分，共 2 部分）

```cpp
void SalariedEmployee::print_check( )
{
    set_net_pay(salary);
    cout << "\n";
    cout << "Pay to the order of " << get_name( ) << endl;
    cout << "The sum of " << get_net_pay( ) << " Dollars\n";
    cout << "\n";
    cout << "Check Stub NOT NEGOTIABLE \n";
    cout << "Employee Number: " << get_ssn( ) << endl;
    cout << "Salaried Employee. Regular Pay: "
    << salary << endl;
    cout << "\n";
}//employeessavitch
```

显示 15.7 提供了一个示例程序，说明了派生类 HourlyEmployee 和 SalariedEmployee 的用法。

## 显示 15.7 使用派生类（第 1 部分，共 2 部分）

```cpp
#include <iostream>
#include "hourlyemployee.h"
#include "salariedemployee.h"
using std::cout;
using std::endl;
using namespace employeessavitch;

int main( )
{
    HourlyEmployee joe;
    joe.set_name("Mighty Joe");
    joe.set_ssn("123-45-6789");
    joe.set_rate(20.50);
    joe.set_hours(40);
```

