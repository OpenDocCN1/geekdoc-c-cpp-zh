
（例如，基类的公有成员成为派生类的公有成员，并且，正如我们很快将看到的，基类的保护成员成为派生类的保护成员）。通过继承的基类成员函数，派生类可以操纵基类的私有成员（如果这些继承的成员函数在基类中提供此类功能）。请注意，友元函数不会被继承。

继承并不适用于每种类关系。在第9章中，我们讨论了has-a关系，即类拥有作为其他类对象的成员。此类关系通过组合现有类来创建类。例如，给定类Employee、BirthDate和TelephoneNumber，说一个Employee是一个BirthDate或一个Employee是一个TelephoneNumber是不恰当的。但是，说一个Employee有一个BirthDate和一个Employee有一个TelephoneNumber是恰当的。

可以以类似的方式处理基类对象和派生类对象；它们的共同点体现在基类的成员中。所有从共同基类派生的类的对象都可以视为该基类的对象（即，此类对象与基类具有is-a关系）。在第12章中，我们将考虑许多利用此关系的示例。

## 11.3 基类与派生类之间的关系

在本节中，我们使用包含公司工资应用程序中员工类型的继承层次结构来讨论基类与派生类之间的关系。佣金员工（将表示为基类的对象）按其销售额的一定百分比获得报酬，而基础薪资佣金员工（将表示为派生类的对象）则获得基础薪资加上其销售额的一定百分比。我们将关于佣金员工和基础薪资佣金员工之间关系的讨论分为一系列精心安排的五个示例。

### 11.3.1 创建和使用CommissionEmployee类

让我们来看看CommissionEmployee的类定义（图11.4–11.5）。CommissionEmployee头文件（图11.4）指定了类CommissionEmployee的公共服务，其中包括构造函数（第11–12行）和成员函数earnings（第29行）和print（第30行）。第14–27行声明了公共get和set函数，用于操纵类的数据成员（在第32–36行声明）firstName、lastName、socialSecurityNumber、grossSales和commissionRate。例如，成员函数setGrossSales（在图11.5的第57–63行定义）和setCommissionRate（在图11.5的第72–78行定义）在将值分别赋给数据成员grossSales和commissionRate之前，会先验证其参数。

```
1 // Fig. 11.4: CommissionEmployee.h
2 // CommissionEmployee class definition represents a commission employee.
3 #ifndef COMMISSION_H
4 #define COMMISSION_H
5
6 #include <string> // C++ standard string class
7

```

图11.4 | CommissionEmployee类头文件：（第1部分，共2部分）。

```
class CommissionEmployee
{
public:
   CommissionEmployee( const std::string &, const std::string &,
      const std::string &, double = 0.0, double = 0.0 );

   void setFirstName( const std::string & ); // set first name
   std::string getFirstName() const; // return first name

   void setLastName( const std::string & ); // set last name
   std::string getLastName() const; // return last name

   void setSocialSecurityNumber( const std::string & ); // set SSN
   std::string getSocialSecurityNumber() const; // return SSN

   void setGrossSales( double ); // set gross sales amount
   double getGrossSales() const; // return gross sales amount

   void setCommissionRate( double ); // set commission rate (percentage)
   double getCommissionRate() const; // return commission rate

   double earnings() const; // calculate earnings
   void print() const; // print CommissionEmployee object

private:
   std::string firstName;
   std::string lastName;
   std::string socialSecurityNumber;
   double grossSales; // gross weekly sales
   double commissionRate; // commission percentage
}; // end class CommissionEmployee

#endif
```

**图11.4** | CommissionEmployee类头文件。（第2部分，共2部分）

```
// Fig. 11.5: CommissionEmployee.cpp
// Class CommissionEmployee member-function definitions.

#include <iostream>
#include <stdexcept>
#include "CommissionEmployee.h" // CommissionEmployee class definition
using namespace std;

// constructor
CommissionEmployee::CommissionEmployee(
   const string &first, const string &last, const string &ssn,
   double sales, double rate )
{
   firstName = first; // should validate
   lastName = last; // should validate
   socialSecurityNumber = ssn; // should validate
   setGrossSales( sales ); // validate and store gross sales
```

**图11.5** | 表示按总销售额百分比获得报酬的员工的CommissionEmployee类实现文件。（第1部分，共3部分。）

```
setCommissionRate( rate ); // validate and store commission rate
} // end CommissionEmployee constructor

// set first name
void CommissionEmployee::setFirstName( const string &first )
{
   firstName = first; // should validate
} // end function setFirstName

// return first name
string CommissionEmployee::getFirstName() const
{
   return firstName;
} // end function getFirstName

// set last name
void CommissionEmployee::setLastName( const string &last )
{
   lastName = last; // should validate
} // end function setLastName

// return last name
string CommissionEmployee::getLastName() const
{
   return lastName;
} // end function getLastName

// set social security number
void CommissionEmployee::setSocialSecurityNumber( const string &ssn )
{
   socialSecurityNumber = ssn; // should validate
} // end function setSocialSecurityNumber

// return social security number
string CommissionEmployee::getSocialSecurityNumber() const
{
   return socialSecurityNumber;
} // end function getSocialSecurityNumber

// set gross sales amount
void CommissionEmployee::setGrossSales( double sales )
{
   if ( sales >= 0.0 )
      grossSales = sales;
   else
      throw invalid_argument( "Gross sales must be >= 0.0" );
} // end function setGrossSales

// return gross sales amount
double CommissionEmployee::getGrossSales() const
```

图11.5 | 表示按总销售额百分比获得报酬的员工的CommissionEmployee类实现文件。（第2部分，共3部分。）

```
return grossSales;
// end function getGrossSales

// set commission rate
void CommissionEmployee::setCommissionRate( double rate )
{
   if ( rate > 0.0 && rate < 1.0 )
      commissionRate = rate;
   else
      throw invalid_argument( "Commission rate must be > 0.0 and < 1.0" );
} // end function setCommissionRate

// return commission rate
double CommissionEmployee::getCommissionRate() const
{
   return commissionRate;
} // end function getCommissionRate

// calculate earnings
double CommissionEmployee::earnings() const
{
   return commissionRate * grossSales;
} // end function earnings

// print CommissionEmployee object
void CommissionEmployee::print() const
{
   cout << "\ncommission employee: " << firstName << ' ' << lastName
      << "\nsocial security number: " << socialSecurityNumber
      << "\ngross sales: " << grossSales
      << "\ncommission rate: " << commissionRate;
} // end function print
```

图11.5 | 表示按总销售额百分比获得报酬的员工的CommissionEmployee类实现文件。（第3部分，共3部分。）

### CommissionEmployee构造函数

本节前几个示例中的CommissionEmployee构造函数定义故意不使用成员初始化器语法，以便我们可以演示private和protected说明符如何影响派生类中的成员访问。如图11.5所示，第13–15行，我们在构造函数体中为数据成员firstName、lastName和socialSecurityNumber赋值。本节稍后，我们将在构造函数中返回使用成员初始化器列表。

我们在将构造函数的参数first、last和ssn的值赋给相应的数据成员之前，不会先对其进行验证。我们当然可以验证名和姓——例如，通过确保它们长度合理。同样，可以验证社会安全号码，以确保其包含九位数字，可以带连字符，也可以不带（例如，123-45-6789或123456789）。

### CommissionEmployee成员函数earnings和print

成员函数earnings（第87–90行）计算CommissionEmployee的收入。第89行将commissionRate乘以grossSales并返回结果。成员
