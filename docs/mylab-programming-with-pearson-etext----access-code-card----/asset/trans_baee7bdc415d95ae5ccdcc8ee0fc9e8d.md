

函数 print（第 93–99 行）显示 CommissionEmployee 对象的数据成员的值。

## 测试类 CommissionEmployee

图 11.6 测试类 CommissionEmployee。第 11–12 行实例化 CommissionEmployee 对象 employee 并调用构造函数，使用 "Sue" 作为名、"Jones" 作为姓、"222-22-2222" 作为社会安全号码、10000 作为总销售额和 .06 作为佣金率来初始化该对象。第 19–24 行使用 employee 的 get 函数显示其数据成员的值。第 26–27 行调用对象的成员函数 setGrossSales 和 setCommissionRate 来分别更改数据成员 grossSales 和 commissionRate 的值。第 31 行随后调用 employee 的 print 成员函数以输出更新后的 CommissionEmployee 信息。最后，第 34 行显示 CommissionEmployee 的收入，该收入由对象的 earnings 成员函数使用更新后的数据成员 grossSales 和 commissionRate 的值计算得出。

```
// Fig. 11.6: fig11_06.cpp
// CommissionEmployee class test program.
#include <iostream>
#include <iomanip>
#include "CommissionEmployee.h" // CommissionEmployee class definition
using namespace std;

int main()
{
   // instantiate a CommissionEmployee object
   CommissionEmployee employee(
      "Sue", "Jones", "222-22-2222", 10000, .06 );

   // set floating-point output formatting
   cout << fixed << setprecision( 2 );

   // get commission employee data
   cout << "\nEmployee information obtained by get functions: \n"
      << "\nFirst name is " << employee.getFirstName()
      << "\nLast name is " << employee.getLastName()
      << "\nSocial security number is "
      << employee.getSocialSecurityNumber()
      << "\nGross sales is " << employee.getGrossSales()
      << "\nCommission rate is " << employee.getCommissionRate() << endl;

   employee.setGrossSales( 8000 ); // set gross sales
   employee.setCommissionRate( .1 ); // set commission rate

   cout << "\nUpdated employee information output by print function: \n"
      << endl;
   employee.print(); // display the new employee information

   // display the employee's earnings
   cout << "\n\nEmployee's earnings: $" << employee.earnings() << endl;
} // end main
```

图 11.6 | CommissionEmployee 类测试程序。（第 1 部分，共 2 部分）。

```
Employee information obtained by get functions:
First name is Sue
Last name is Jones
Social security number is 222-22-2222
Gross sales is 10000.00
Commission rate is 0.06
Updated employee information output by print function:
commission employee: Sue Jones
social security number: 222-22-2222
gross sales: 8000.00
commission rate: 0.10
Employee's earnings: $800.00
```

![](img/0310f3cd20c160f0738f75124d000f05_526_0.png)

## 11.3.2 不使用继承创建 BasePlusCommissionEmployee 类

我们现在通过创建和测试（一个完全新的且独立的）类 BasePlusCommissionEmployee（图 11.7–11.8）来介绍继承的第二部分，该类包含名、姓、社会安全号码、总销售额、佣金率和基本工资。

```
// Fig. 11.7: BasePlusCommissionEmployee.h
// BasePlusCommissionEmployee class represents an employee
// that receives a base salary in addition to commission.
#ifndef BASEPLUS_H
#define BASEPLUS_H
#include <string> // C++ standard string class
class BasePlusCommissionEmployee
{
public:
BasePlusCommissionEmployee( const std::string &, const std::string &,
const std::string &, double = 0.0, double = 0.0, double = 0.0 );
void setFirstName( const std::string & ); // set first name
std::string getFirstName() const; // return first name
void setLastName( const std::string & ); // set last name
std::string getLastName() const; // return last name
void setSocialSecurityNumber( const std::string & ); // set SSN
std::string getSocialSecurityNumber() const; // return SSN
void setGrossSales( double ); // set gross sales amount
double getGrossSales() const; // return gross sales amount
void setCommissionRate( double ); // set commission rate
double getCommissionRate() const; // return commission rate

void setBaseSalary( double ); // set base salary
double getBaseSalary() const; // return base salary

double earnings() const; // calculate earnings
void print() const; // print BasePlusCommissionEmployee object

private:
std::string firstName;
std::string lastName;
std::string socialSecurityNumber;
double grossSales; // gross weekly sales
double commissionRate; // commission percentage
double baseSalary; // base salary
}; // end class BasePlusCommissionEmployee

#endif
```

![](img/0310f3cd20c160f0738f75124d000f05_526_1.png)

图 11.7 | BasePlusCommissionEmployee 类头文件。（第 2 部分，共 2 部分）。

```
// Fig. 11.8: BasePlusCommissionEmployee.cpp
// Class BasePlusCommissionEmployee member-function definitions.
#include <iostream>
#include <stdexcept>
#include "BasePlusCommissionEmployee.h"
using namespace std;

// constructor
BasePlusCommissionEmployee::BasePlusCommissionEmployee(
const string &first, const string &last, const string &ssn,
double sales, double rate, double salary )
{
firstName = first; // should validate
lastName = last; // should validate
socialSecurityNumber = ssn; // should validate
setGrossSales( sales ); // validate and store gross sales
setCommissionRate( rate ); // validate and store commission rate
setBaseSalary( salary ); // validate and store base salary
} // end BasePlusCommissionEmployee constructor

// set first name
void BasePlusCommissionEmployee::setFirstName( const string &first )
{
firstName = first; // should validate
} // end function setFirstName

// return first name
string BasePlusCommissionEmployee::getFirstName() const
{
30 return firstName;
31 } // end function getFirstName
32
33 // set last name
34 void BasePlusCommissionEmployee::setLastName( const string &last )
35 {
36 lastName = last; // should validate
37 } // end function setLastName
38
39 // return last name
40 string BasePlusCommissionEmployee::getLastName() const
41 {
42 return lastName;
43 } // end function getLastName
44
45 // set social security number
46 void BasePlusCommissionEmployee::setSocialSecurityNumber(
47 const string &ssn )
48 {
49 socialSecurityNumber = ssn; // should validate
50 } // end function setSocialSecurityNumber
51
52 // return social security number
53 string BasePlusCommissionEmployee::getSocialSecurityNumber() const
54 {
55 return socialSecurityNumber;
56 } // end function getSocialSecurityNumber
57
58 // set gross sales amount
59 void BasePlusCommissionEmployee::setGrossSales( double sales )
60 {
61 if ( sales > 0.0 )
62 grossSales = sales;
63 else
64 throw invalid_argument( "Gross sales must be >= 0.0" );
65 } // end function setGrossSales
66
67 // return gross sales amount
68 double BasePlusCommissionEmployee::getGrossSales() const
69 {
70 return grossSales;
71 } // end function getGrossSales
72

// set commission rate
void BasePlusCommissionEmployee::setCommissionRate( double rate )
{
   if ( rate > 0.0 && rate < 1.0 )
      commissionRate = rate;
   else
      throw invalid_argument( "Commission rate must be > 0.0 and < 1.0" );
} // end function setCommissionRate

// return commission rate
double BasePlusCommissionEmployee::getCommissionRate() const
{
   return commissionRate;
} // end function getCommissionRate

// set base salary
void BasePlusCommissionEmployee::setBaseSalary( double salary )
{
   if ( salary >= 0.0 )
      baseSalary = salary;
   else
      throw invalid_argument( "Salary must be >= 0.0" );

   // end function setBaseSalary
}

// return base salary
double BasePlusCommissionEmployee::getBaseSalary() const
{
   return baseSalary;
} // end function getBaseSalary

// calculate earnings
double BasePlusCommissionEmployee::earnings() const
{
   return baseSalary + ( commissionRate * grossSales );
} // end function earnings

// print BasePlusCommissionEmployee object
void BasePlusCommissionEmployee::print() const
{
   cout << "base-salaried commission employee: " << firstName << ' '
      << lastName << "\nsocial security number: " << socialSecurityNumber
      << "\ngross sales: " << grossSales
      << "\ncommission rate: " << commissionRate
      << "\nbase salary: " << baseSalary;
} // end function print
```

图 11.8 | BasePlusCommissionEmployee 类表示一个除了佣金之外还获得基本工资的员工。（第 1 部分，共 3 部分）。

图 11.8 | BasePlusCommissionEmployee 类表示一个除了佣金之外还获得基本工资的员工。（第 2 部分，共 3 部分）。

图 11.8 | BasePlusCommissionEmployee 类表示一个除了佣金之外还获得基本工资的员工。（第 3 部分，共 3 部分）

## 定义类 BasePlusCommissionEmployee

BasePlusCommissionEmployee 头文件（图 11.7）指定了类 BasePlusCommissionEmployee 的公共服务，其中包括 BasePlusCommissionEmployee 构造函数（第 12–13 行）以及成员函数 earnings（第 33 行）和 print（第 34 行）。第 15–31 行为类的私有数据成员（在第 36–41 行声明）firstName、lastName、socialSecurityNumber、grossSales、commissionRate 和 baseSalary 声明了公共 get 和 set 函数。这些变量和成员函数封装了基本薪金佣金员工的所有必要特性。请注意本类与类 CommissionEmployee（图 11.4–11.5）之间的相似性——在此示例中，我们尚未利用这种相似性。

类 BasePlusCommissionEmployee 的成员函数 earnings（在图 11.8 的第 104–107 行中定义）计算基本薪金佣金员工的收入。

