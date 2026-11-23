
## 显示 15.1 家庭自动化设备的继承层次结构示例

![](img/c90b04008604404dac5baf37159858ca_867_0.png)

DoorDevice 或 ThermostatDevice 类型的对象包括在 Device 中定义的函数和变量，例如 model 和 serialNumber。

status() 函数可以被重写。如果将 DoorDevice 对象视为 Device 对象，则调用 status() 将调用 DoorDevice 的 status() 函数，而不是 Device 的 status() 函数。当 Device 类不知道返回什么作为状态，而只有派生类可以返回信息时，这是必要的。

Device 类中的 public string 变量。这使我们免去了重新定义 Device 类中的代码和变量的工作。

我们可以指定 status() 函数的行为略有不同。当我们在基类和派生类中都定义相同的函数时，本章后面将看到我们有两个选项：重新定义函数或重写函数。在此例中，我们希望重写该函数。如果有一个类型为 ThermostatDevice 的对象 thermostat，但随后将其视为 Device 类型（例如，将 thermostat 传递给参数定义为 Device 类型的函数），则调用 status() 将调用与 ThermostatDevice 关联的定义，而不是与 Device 关联的定义。在此例中，这种行为很重要，因为 Device 类不知道返回什么作为状态！本主题将在 15.3 节中更详细地探讨。

继承的另一个应用示例，请考虑第 10 章中的 CD 账户。我们讨论过，CD 账户是储蓄账户的更专业版本。通过从 SavingsAccount 派生 CDAccount 类，当我们创建 CDAccount 对象时，会自动继承 SavingsAccount 的所有公共函数和变量。C++ 也在预定义类中使用继承。在使用流进行文件 I/O 时，预定义类 ifstream 是通过添加 open 和 close 等成员函数，从（预定义）类 istream 派生而来的。流 cin 属于所有输入流的类（即 istream 类），但不属于输入文件流的类（即不属于 ifstream），部分原因是它缺少派生类 ifstream 的成员函数 open 和 close。

## 派生类

假设我们正在设计一个记录保存程序，其中包含受薪员工和按小时计酬员工的记录。对这些类进行分组有一个自然的层次结构。这些都是共享“员工”属性的人员类。

按小时领取工资的员工是员工的一个子集。另一个子集由每月或每周领取固定工资的员工组成。虽然程序可能不需要对应于所有员工集合的任何类型，但从更一般的员工概念来思考可能很有用。例如，所有员工都有姓名和社会安全号码，设置和更改姓名及社会安全号码的成员函数对受薪员工和按小时计酬员工是相同的。

在 C++ 中，你可以定义一个名为 Employee 的类，它包含所有员工（无论是受薪还是按小时计酬），然后使用此类来定义按小时计酬员工和受薪员工的类。显示 15.2 和 15.3 展示了 Employee 类的一个可能定义。

你可以拥有一个（未区分的）Employee 对象，但我们定义 Employee 类的原因是为了能够为不同种类的员工定义派生类。特别是，函数 print_check 的定义将在派生类中始终更改，以便不同种类的员工可以有不同种类的支票。这体现在 Employee 类的函数 print_check 的定义中（显示 15.3）。为这样一个（未区分的）Employee 打印支票几乎没有意义。我们对该员工的薪资细节一无所知。因此，我们实现了 Employee 类的函数 print_check，以便如果为基类 Employee 对象调用 print_check，程序会停止并显示错误消息。正如你将看到的，派生类将有足够的信息来重新定义函数 print_check 以生成有意义的员工支票。

从 Employee 类派生的类将自动拥有 Employee 类的所有成员变量（name、ssn 和 net_pay）。从 Employee 类派生的类还将拥有 Employee 类的所有成员函数，例如 print_check、get_name、set_name 以及显示 15.2 中列出的其他成员函数。这通常通过说派生类继承了成员变量和成员函数来表达。

Employee 类的两个派生类的类定义接口文件分别在显示 15.4（HourlyEmployee）和 15.5（SalariedEmployee）中给出。我们已将 Employee 类和两个派生类放在同一个命名空间中。C++ 不要求它们在同一个命名空间中，但由于它们是相关类，将它们放在那里是合理的。我们将首先讨论显示 15.4 中给出的派生类 HourlyEmployee。

请注意，派生类的定义像任何其他类定义一样开始，但添加了冒号、保留字 public 和

## 显示 15.2 基类 Employee 的接口

```cpp
//This is the header file employee.h.
//This is the interface for the class Employee.
//This is primarily intended to be used as a base class to derive
//classes for different kinds of employees.
#ifndef EMPLOYEE_H
#define EMPLOYEE_H
#include <string>
using namespace std;

namespace employeessavitch
{
    class Employee
    {
    public:
        Employee( );
        Employee(string the_name, string the_ssn);
        string get_name( ) const;
        string get_ssn( ) const;
        double get_net_pay( ) const;
        void set_name(string new_name);
        void set_ssn(string new_ssn);
        void set_net_pay(double new_net_pay);
        void print_check( );
    private:
        string name;
        string ssn;
        double net_pay;
    };
}//employeessavitch
#endif //EMPLOYEE_H
```

## 显示 15.3 基类 Employee 的实现（第 1 部分，共 2 部分）

```cpp
1 //This is the file: employee.cpp.
2 //This is the implementation for the class Employee.
3 //The interface for the class Employee is in the header file employee.h.
4 #include <string>
5 #include <cstddef>
6 #include <iostream>
7 #include "employee.h"
8 using namespace std;
9 
10 namespace employeessavitch
11 {
12 Employee::Employee( ) : name("No name yet"), ssn("No number yet"), net_pay(0)
13 {
14 //deliberately empty
15 }
16 
17 Employee::Employee(string the_name, string the_number)
18 : name(the_name), ssn(the_number), net_pay(0)
19 {
20 //deliberately empty
21 }
22 
23 string Employee::get_name( ) const
24 {
25 return name;
26 }
27 
28 string Employee::get_ssn( ) const
29 {
30 return ssn;
31 }
32 
33 double Employee::get_net_pay( ) const
34 {
35 return net_pay;
36 }
37 
38 void Employee::set_name(string new_name)
39 {
40 name = new_name;
41 }
42 void Employee::set_ssn(string new_ssn)
43 {
44 ssn = new_ssn;
45 }
```

## 显示 15.3 基类 Employee 的实现（第 2 部分，共 2 部分）

```cpp
void Employee::set_net_pay (double new_net_pay)
{
    net_pay = new_net_pay;
}
void Employee::print_check( ) const
{
    cout << "\nERROR: print_check FUNCTION CALLED FOR AN \n"
    << "UNDIFFERENTIATED EMPLOYEE. Aborting the program.\n"
    << "Check with the author of the program about this bug.\n";
    exit(1);
}
}//employeessavitch
```

## 显示 15.4 派生类 HourlyEmployee 的接口（第 1 部分，共 2 部分）

```cpp
//This is the header file hourlyemployee.h.
//This is the interface for the class HourlyEmployee.
#ifndef HOURLYEMPLOYEE_H
#define HOURLYEMPLOYEE_H
#include <string>
#include "employee.h"
using namespace std;
namespace employeessavitch
{
class HourlyEmployee : public Employee
{
public:
    HourlyEmployee( );
    HourlyEmployee(string the_name, string the_ssn,
    double the_wage_rate, double the_hours);
    void set_rate(double new_wage_rate);
    double get_rate( ) const;
    void set_hours(double hours_worked);
    double get_hours( ) const;
```
