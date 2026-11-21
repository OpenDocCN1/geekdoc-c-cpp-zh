

第 106 行返回将员工基本工资与佣金率和员工总销售额乘积相加的结果。

## 测试类 BasePlusCommissionEmployee

图 11.9 测试类 BasePlusCommissionEmployee。第 11–12 行实例化类 BasePlusCommissionEmployee 的对象 employee，将 "Bob"、"Lewis"、"333-33-3333"、5000、.04 和 300 分别作为名、姓、社会安全号码、总销售额、佣金率和基本工资传递给构造函数。第 19–25 行使用 BasePlusCommissionEmployee 的 get 函数检索对象数据成员的值以供输出。第 27 行调用对象的 setBaseSalary 成员函数以更改基本工资。成员函数 setBaseSalary（图 11.8，第 89–95 行）确保数据成员 baseSalary 不会被赋予负值，因为员工的基本工资不能为负。图 11.9 的第 31 行调用对象的 print 成员函数以输出更新后的 BasePlusCommissionEmployee 信息，第 34 行调用成员函数 earnings 以显示 BasePlusCommissionEmployee 的收入。

```cpp
// Fig. 11.9: fig11_09.cpp
// BasePlusCommissionEmployee class test program.
#include <iostream>
#include <iomanip>
#include "BasePlusCommissionEmployee.h"
using namespace std;

int main()
{
   // instantiate BasePlusCommissionEmployee object
   BasePlusCommissionEmployee
      employee( "Bob", "Lewis", "333-33-3333", 5000, .04, 300 );

   // set floating-point output formatting
   cout << fixed << setprecision( 2 );

   // get commission employee data
   cout << "Employee information obtained by get functions: \n"
      << "\nFirst name is " << employee.getFirstName()
      << "\nLast name is " << employee.getLastName()
      << "\nSocial security number is "
      << employee.getSocialSecurityNumber()
      << "\nGross sales is " << employee.getGrossSales()
      << "\nCommission rate is " << employee.getCommissionRate()
      << "\nBase salary is " << employee.getBaseSalary() << endl;

   employee.setBaseSalary( 1000 ); // set base salary

   cout << "\nUpdated employee information output by print function: \n"
      << endl;
   employee.print(); // display the new employee information

   // display the employee's earnings
   cout << "\n\nEmployee's earnings: $" << employee.earnings() << endl;
} // end main
```

图 11.9 | BasePlusCommissionEmployee 类测试程序。（第 1 部分，共 2 部分）

```
Employee information obtained by get functions:
First name is Bob
Last name is Lewis
Social security number is 333-33-3333
Gross sales is 5000.00
Commission rate is 0.04
Base salary is 300.00
Updated employee information output by print function:
base-salaried commission employee: Bob Lewis
social security number: 333-33-3333
gross sales: 5000.00
commission rate: 0.04
base salary: 1000.00
Employee's earnings: $1200.00
```

图 11.9 | BasePlusCommissionEmployee 类测试程序。（第 2 部分，共 2 部分）

## 探索类 BasePlusCommissionEmployee 与类 CommissionEmployee 之间的相似之处

类 BasePlusCommissionEmployee（图 11.7–11.8）的大部分代码与类 CommissionEmployee（图 11.4–11.5）的代码相似，甚至相同。例如，在类 BasePlusCommissionEmployee 中，私有数据成员 firstName 和 lastName 以及成员函数 setFirstName、getFirstName、setLastName 和 getLastName 与类 CommissionEmployee 中的相同。类 CommissionEmployee 和 BasePlusCommissionEmployee 都包含私有数据成员 socialSecurityNumber、commissionRate 和 grossSales，以及用于操作这些成员的 get 和 set 函数。此外，BasePlusCommissionEmployee 构造函数与类 CommissionEmployee 的构造函数几乎相同，只是 BasePlusCommissionEmployee 的构造函数还会设置 baseSalary。添加到类 BasePlusCommissionEmployee 的其他内容是私有数据成员 baseSalary 和成员函数 setBaseSalary 和 getBaseSalary。类 BasePlusCommissionEmployee 的 print 成员函数与类 CommissionEmployee 的几乎相同，只是 BasePlusCommissionEmployee 的 print 还会输出数据成员 baseSalary 的值。

我们实际上是从类 CommissionEmployee 复制代码并粘贴到类 BasePlusCommissionEmployee 中，然后修改类 BasePlusCommissionEmployee 以包含基本工资和操作基本工资的成员函数。这种复制粘贴方法容易出错且耗时。

> 软件工程观察 11.1
> 将一个类的代码复制并粘贴到另一个类中，会在系统中散布大量相同代码的物理副本，并可能将错误散布到整个系统，造成代码维护噩梦。为避免重复代码（以及可能的错误），在希望一个类“吸收”另一个类的数据成员和成员函数的情况下，应使用继承，而不是“复制粘贴”方法。

> 软件工程观察 11.2
> 使用继承时，层次结构中所有类的公共数据成员和成员函数都在基类中声明。当需要对这些公共功能进行更改时，只需在基类中进行更改，派生类将继承这些更改。如果没有继承，则需要对包含相关代码副本的所有源代码文件进行更改。

## 11.3.3 创建 CommissionEmployee–BasePlusCommissionEmployee 继承层次结构

现在我们创建并测试一个新的 BasePlusCommissionEmployee 类（图 11.10–11.11），该类派生自类 CommissionEmployee（图 11.4–11.5）。在此示例中，BasePlusCommissionEmployee 对象是一个 CommissionEmployee（因为继承传递了类 CommissionEmployee 的功能），但类 BasePlusCommissionEmployee 还具有数据成员 baseSalary（图 11.10，第 22 行）。类定义第 10 行中的冒号 (:) 表示继承。关键字 public 表示继承的类型。作为派生类（使用公有继承形成），BasePlusCommissionEmployee 继承类 CommissionEmployee 的所有成员，但构造函数除外——每个类都提供特定于该类的自身构造函数。（析构函数也不被继承。）因此，BasePlusCommissionEmployee 的公共服务包括其构造函数（第 13–14 行）以及从类 CommissionEmployee 继承的公共成员函数——尽管我们无法在 BasePlusCommissionEmployee 的源代码中看到这些继承的成员函数，但它们仍然是派生类 BasePlusCommissionEmployee 的一部分。派生类的公共服务还包括成员函数 setBaseSalary、getBaseSalary、earnings 和 print（第 16–20 行）。

```cpp
1 // Fig. 11.10: BasePlusCommissionEmployee.h
2 // BasePlusCommissionEmployee class derived from class
3 // CommissionEmployee.
4 #ifndef BASEPLUS_H
5 #define BASEPLUS_H
6
7 #include <string> // C++ standard string class
8 #include "CommissionEmployee.h" // CommissionEmployee class declaration
9
10 class BasePlusCommissionEmployee : public CommissionEmployee
11 {
12 public:
13 BasePlusCommissionEmployee( const std::string &, const std::string &,
14 const std::string &, double = 0.0, double = 0.0 );
15
16 void setBaseSalary( double ); // set base salary
17 double getBaseSalary() const; // return base salary
18
19 double earnings() const; // calculate earnings
20 void print() const; // print BasePlusCommissionEmployee object
```

图 11.10 | BasePlusCommissionEmployee 类定义，指示与类 CommissionEmployee 的继承关系。（第 1 部分，共 2 部分）

```cpp
21 private:
22 double baseSalary; // base salary
23 }; // end class BasePlusCommissionEmployee
24
25 #endif
```

图 11.10 | BasePlusCommissionEmployee 类定义，指示与类 CommissionEmployee 的继承关系。（第 2 部分，共 2 部分）

```cpp
1 // Fig. 11.11: BasePlusCommissionEmployee.cpp
2 // Class BasePlusCommissionEmployee member-function definitions.
3 #include <iostream>
4 #include <stdexcept>
5 #include "BasePlusCommissionEmployee.h"
6 using namespace std;
7
8 // constructor
9 BasePlusCommissionEmployee::BasePlusCommissionEmployee(
10 const string &first, const string &last, const string &ssn,
11 double sales, double rate, double salary )
12 : CommissionEmployee( first, last, ssn, sales, rate )
13 {
14 setBaseSalary( salary ); // validate and store base salary
15 } // end BasePlusCommissionEmployee constructor
16
17 // set base salary
18 void BasePlusCommissionEmployee::setBaseSalary( double salary )
19 {
20 if ( salary >= 0.0 )
21 baseSalary = salary;
22 else
23 throw invalid_argument( "Salary must be >= 0.0" );
24 } // end function setBaseSalary
25
26 // return base salary
27 double BasePlusCommissionEmployee::getBaseSalary() const
28 {
29 return baseSalary;
30 } // end function getBaseSalary
31
32 // calculate earnings
33 double BasePlusCommissionEmployee::earnings() const
34 {
35 // derived class cannot access the base class's private data
36 return baseSalary + ( commissionRate * grossSales );
37 } // end function earnings
```

图 11.11 | BasePlusCommissionEmployee 实现文件：私有基类数据无法从派生类访问。（第 1 部分，共 2 部分）

