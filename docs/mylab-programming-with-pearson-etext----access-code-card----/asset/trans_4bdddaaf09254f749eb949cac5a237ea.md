

```cpp
14 virtual ~CommissionEmployee() {} // virtual destructor
15
16 void setCommissionRate( double ); // set commission rate
17 double getCommissionRate() const; // return commission rate
18
19 void setGrossSales( double ); // set gross sales amount
20 double getGrossSales() const; // return gross sales amount
21
22 // keyword virtual signals intent to override
23 virtual double earnings() const override; // calculate earnings
24 virtual void print() const override; // print object
25 private:
26 double grossSales; // gross weekly sales
27 double commissionRate; // commission percentage
28 }; // end class CommissionEmployee
29
30 #endif // COMMISSION_H
```

### 图 12.13 | CommissionEmployee 类头文件。（第 2 部分，共 2 部分）

```cpp
// Fig. 12.14: CommissionEmployee.cpp
// CommissionEmployee class member-function definitions.
#include <iostream>
#include <stdexcept>
#include "CommissionEmployee.h" // CommissionEmployee class definition
using namespace std;
// constructor
CommissionEmployee::CommissionEmployee( const string &first,
const string &last, const string &ssn, double sales, double rate )
: Employee( first, last, ssn )
{
setGrossSales( sales ); // validate and store gross sales
setCommissionRate( rate );
} // end CommissionEmployee constructor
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
{
return grossSales;
} // end function getGrossSales
```

### 图 12.14 | CommissionEmployee 类实现文件。（第 1 部分，共 2 部分）

```cpp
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

// calculate earnings; override pure virtual function earnings in Employee
double CommissionEmployee::earnings() const
{
   return getCommissionRate() * getGrossSales();
} // end function earnings

// print CommissionEmployee's information
void CommissionEmployee::print() const
{
   cout << "commission employee: ";
   Employee::print(); // code reuse
   cout << "\ngross sales: " << getGrossSales()
      << "\ncommission rate: " << getCommissionRate();
} // end function print
```

### 图 12.14 | CommissionEmployee 类实现文件。（第 2 部分，共 2 部分）。

## 12.6.4 创建间接具体派生类 BasePlusCommissionEmployee

类 BasePlusCommissionEmployee（图 12.15–12.16）直接继承自类 CommissionEmployee（图 12.15 的第 9 行），因此是类 Employee 的间接派生类。类 BasePlusCommissionEmployee 的成员函数实现包括一个构造函数（图 12.16 的第 9–15 行），它以名、姓、社会安全号码、销售额和基本工资作为参数。然后它将名、姓、社会安全号码、销售比率和佣金比率传递给 CommissionEmployee 构造函数（第 12 行）以初始化继承的成员。BasePlusCommissionEmployee 还包含一个设置函数（第 18–24 行），用于为数据成员 baseSalary 赋予新值，以及一个获取函数（第 27–30 行），用于返回 baseSalary 的值。函数 earnings（第 34–37 行）计算 BasePlusCommissionEmployee 的收入。函数 earnings 中的第 36 行调用基类 CommissionEmployee 的 earnings 函数，以计算雇员收入中基于佣金的部分。这是代码复用的又一个绝佳示例。BasePlusCommissionEmployee 的 print 函数（第 40–45 行）输出“带基础薪水的”，接着是基类 CommissionEmployee 的 print 函数的输出（代码复用的又一个示例），然后是基本工资。生成的输出以“带基础薪水的佣金雇员：”开头，后跟 BasePlusCommissionEmployee 的其余信息。请记住，CommissionEmployee 的 print 通过调用其基类（即 Employee）的 print 函数来显示雇员的名、姓和社会安全号码——这也是代码复用的又一个示例。BasePlusCommissionEmployee 的 print 发起了一条跨越 Employee 层次结构所有三个层级的函数调用链。

```cpp
// Fig. 12.15: BasePlusCommissionEmployee.h
// BasePlusCommissionEmployee class derived from CommissionEmployee.
#ifndef BASEPLUS_H
#define BASEPLUS_H
#include <string> // C++ standard string class
#include "CommissionEmployee.h" // CommissionEmployee class definition
class BasePlusCommissionEmployee : public CommissionEmployee
{
public:
   BasePlusCommissionEmployee( const std::string &, const std::string &,
      const std::string &, double = 0.0, double = 0.0, double = 0.0 );
   virtual ~CommissionEmployee() {} // virtual destructor
   void setBaseSalary( double ); // set base salary
   double getBaseSalary() const; // return base salary
   // keyword virtual signals intent to override
   virtual double earnings() const override; // calculate earnings
   virtual void print() const override; // print object
private:
   double baseSalary; // base salary per week
}; // end class BasePlusCommissionEmployee
#endif // BASEPLUS_H
```

### 图 12.15 | BasePlusCommissionEmployee 类头文件。

```cpp
// Fig. 12.16: BasePlusCommissionEmployee.cpp
// BasePlusCommissionEmployee member-function definitions.
#include <stdexcept>
#include "BasePlusCommissionEmployee.h"
using namespace std;
// constructor
BasePlusCommissionEmployee::BasePlusCommissionEmployee(
   const string &first, const string &last, const string &ssn,
   double sales, double rate, double salary )
   : CommissionEmployee( first, last, ssn, sales, rate )
{
   setBaseSalary( salary ); // validate and store base salary
} // end BasePlusCommissionEmployee constructor
```

### 图 12.16 | BasePlusCommissionEmployee 类实现文件。（第 1 部分，共 2 部分）

```cpp
// set base salary
void BasePlusCommissionEmployee::setBaseSalary( double salary )
{
   if ( salary >= 0.0 )
      baseSalary = salary;
   else
      throw invalid_argument( "Salary must be >= 0.0" );
   // end function setBaseSalary
} // end function setBaseSalary

double BasePlusCommissionEmployee::getBaseSalary() const
{
   return baseSalary;
} // end function getBaseSalary

// calculate earnings;
// override virtual function earnings in CommissionEmployee
double BasePlusCommissionEmployee::earnings() const
{
   return getBaseSalary() + CommissionEmployee::earnings();
} // end function earnings

// print BasePlusCommissionEmployee's information
void BasePlusCommissionEmployee::print() const
{
   cout << "base-salaried ";
   CommissionEmployee::print(); // code reuse
   cout << "; base salary: " << getBaseSalary();
} // end function print
```

### 图 12.16 | BasePlusCommissionEmployee 类实现文件。（第 2 部分，共 2 部分）

## 12.6.5 演示多态处理

要测试我们的 Employee 层次结构，图 12.17 中的程序为三个具体类 SalariedEmployee、CommissionEmployee 和 BasePlusCommissionEmployee 中的每一个创建一个对象。该程序首先使用静态绑定，然后使用多态（通过 Employee 指针的 vector）来操作这些对象。第 22–27 行为三个具体 Employee 派生类中的每一个创建对象。第 32–38 行输出每个 Employee 的信息和收入。第 32–37 行中的每个成员函数调用都是静态绑定的示例——在编译时，因为我们使用的是名称句柄（而不是可以在执行时设置的指针或引用），编译器可以识别每个对象的类型以确定调用哪些 print 和 earnings 函数。

```cpp
// Fig. 12.17: fig12_17.cpp

// Processing Employee derived-class objects individually
// and polymorphically using dynamic binding.
#include <iostream>
#include <vector>
```

### 图 12.17 | Employee 类层次结构驱动程序。（第 1 部分，共 4 部分）

