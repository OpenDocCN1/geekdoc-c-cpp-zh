

```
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
{
    return grossSales;
} // end function getGrossSales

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
    return getCommissionRate() * getGrossSales();
} // end function earnings

// print CommissionEmployee object
void CommissionEmployee::print() const
{
    cout << "commission employee: ";
    cout << getFirstName() << ' ' << getLastName()
    << "\nsocial security number: " << getSocialSecurityNumber()
    << "\ngross sales: " << getGrossSales()
    << "\ncommission rate: " << getCommissionRate();
} // end function print
```

图 11.14 | CommissionEmployee 类实现文件：CommissionEmployee 类使用成员函数操纵其私有数据。（第 2 部分，共 2 部分）

### 性能提示 11.2

使用成员函数访问数据成员的值可能比直接访问数据稍慢。然而，当今的优化编译器经过精心设计，可以隐式执行许多优化（例如内联 set 和 get 成员函数调用）。您应该编写遵循正确软件工程原则的代码，并将优化留给编译器。一个好的规则是，“不要对编译器的决策置疑。”

## 对类 BasePlusCommissionEmployee 成员函数定义的更改

类 BasePlusCommissionEmployee 继承 CommissionEmployee 的公共成员函数，并可以通过继承的成员函数访问私有基类成员。该类的头文件与图 11.10 保持不变。该类的成员函数实现有多处更改（图 11.15），这使其区别于该类的先前版本（图 11.10–11.11）。成员函数 earnings（图 11.15，第 34–37 行）和 print（第 40–48 行）均调用成员函数 getBaseSalary 以获取基本工资值，而不是直接访问 baseSalary。这使得 earnings 和 print 免受数据成员 baseSalary 实现可能变更的影响。例如，如果我们决定重命名数据成员 baseSalary 或更改其类型，则只需更改成员函数 setBaseSalary 和 getBaseSalary。

```
// Fig. 11.15: BasePlusCommissionEmployee.cpp
// Class BasePlusCommissionEmployee member-function definitions.
#include <iostream>
#include <stdexcept>
#include "BasePlusCommissionEmployee.h"
using namespace std;

// constructor
BasePlusCommissionEmployee::BasePlusCommissionEmployee(
   const string &first, const string &last, const string &ssn,
   double sales, double rate, double salary )
   // explicitly call base-class constructor
   : CommissionEmployee( first, last, ssn, sales, rate ) {
   setBaseSalary( salary ); // validate and store base salary
} // end BasePlusCommissionEmployee constructor

// set base salary
void BasePlusCommissionEmployee::setBaseSalary( double salary ) {
   if ( salary >= 0.0 ) {
      baseSalary = salary;
   } // end if
   else {
      throw invalid_argument( "Salary must be >= 0.0" );
   } // end function setBaseSalary

// return base salary
double BasePlusCommissionEmployee::getBaseSalary() const
```

图 11.15 | 从类 CommissionEmployee 继承但不能直接访问该类私有数据的类 BasePlusCommissionEmployee。（第 1 部分，共 2 部分）

```
return baseSalary;
} // end function getBaseSalary

// calculate earnings
double BasePlusCommissionEmployee::earnings() const
{
   return getBaseSalary() + CommissionEmployee::earnings();
} // end function earnings

void BasePlusCommissionEmployee::print() const
{
   cout << "base-salaried ";

   // invoke CommissionEmployee's print function
   CommissionEmployee::print();

   cout << "\nbase salary: " << getBaseSalary();
} // end function print
```

图 11.15 | 从类 CommissionEmployee 继承但不能直接访问该类私有数据的类 BasePlusCommissionEmployee。（第 2 部分，共 2 部分）

## BasePlusCommissionEmployee 成员函数 earnings

类 BasePlusCommissionEmployee 的 earnings 函数（图 11.15，第 34–37 行）重新定义了类 CommissionEmployee 的 earnings 成员函数（图 11.14，第 85–88 行），以计算有基本工资的佣金雇员的收入。类 BasePlusCommissionEmployee 的 earnings 版本通过调用基类 CommissionEmployee 的 earnings 函数（表达式 CommissionEmployee::earnings()，图 11.15，第 36 行）来获取仅基于佣金的雇员收入部分。然后，BasePlusCommissionEmployee 的 earnings 函数将基本工资加到该值上，以计算雇员的总收入。请注意从派生类调用重新定义的基类成员函数所使用的语法——在基类成员函数名称之前放置基类名称和作用域解析运算符 (::)。这种成员函数调用是良好的软件工程实践：回顾第 9 章，如果一个对象的成员函数执行了另一个对象所需的操作，我们应该调用该成员函数，而不是复制其代码体。通过让 BasePlusCommissionEmployee 的 earnings 函数调用 CommissionEmployee 的 earnings 函数来计算 BasePlusCommissionEmployee 对象收入的一部分，我们避免了代码重复，并减少了代码维护问题。

> **常见编程错误 11.2**
> 当基类成员函数在派生类中被重新定义时，派生类版本通常会调用基类版本来完成额外工作。在引用基类成员函数时，如果未使用带有基类名称前缀的 :: 运算符，会导致无限递归，因为派生类成员函数将调用自身。

## BasePlusCommissionEmployee 成员函数 print

同样，BasePlusCommissionEmployee 的 print 函数（图 11.15，第 40–48 行）重新定义了类 CommissionEmployee 的 print 函数（图 11.14，第 91–98 行），以输出适当的有基本工资的佣金雇员信息。新版本通过调用 CommissionEmployee 的 print 成员函数（使用限定名 CommissionEmployee::print()，图 11.15，第 45 行）来显示 BasePlusCommissionEmployee 对象信息的一部分（即字符串 "commission employee" 和类 CommissionEmployee 的私有数据成员的值）。然后，BasePlusCommissionEmployee 的 print 函数输出 BasePlusCommissionEmployee 对象信息的其余部分（即类 BasePlusCommissionEmployee 的基本工资值）。

## 测试修改后的类层次结构

再次，此示例使用图 11.9 中的 BasePlusCommissionEmployee 测试程序，并生成相同的输出。尽管每个“有基本工资的佣金雇员”类的行为都相同，但本示例中的版本是设计最好的。通过使用继承并调用隐藏数据并确保一致性的成员函数，我们高效且有效地构建了一个设计良好的类。

## CommissionEmployee-BasePlusCommissionEmployee 示例总结

在本节中，您看到了一组精心设计的演进式示例，旨在教授使用继承进行良好软件工程的关键能力。您学习了如何使用继承创建派生类、如何使用受保护的基类成员使派生类能够访问继承的基类数据成员，以及如何重新定义基类函数以提供更适合派生类对象的版本。此外，您还学习了如何应用第 9 章和本章中的软件工程技术，来创建易于维护、修改和调试的类。

## 11.4 派生类中的构造函数和析构函数

如前一节所述，实例化派生类对象会启动一系列构造函数调用，其中派生类构造函数在执行自身任务之前，要么显式（通过基类成员初始化器）要么隐式（调用基类的默认构造函数）调用其直接基类的构造函数。同样，如果基类自身又是从另一个类派生而来，则基类构造函数需要调用层次结构中下一个更高层类的构造函数，以此类推。此链中最后被调用的构造函数是层次结构底层类的构造函数，其实际最先完成执行。最派生类构造函数的函数体最后完成执行。每个基类构造函数初始化派生类对象继承的基类数据成员。在我们一直在研究的 CommissionEmployee/BasePlusCommissionEmployee 层次结构中，当程序创建 BasePlusCommissionEmployee 对象时，会调用 CommissionEmployee 构造函数。由于类 CommissionEmployee 位于层次结构的底层，其构造函数会执行，初始化作为 BasePlusCommissionEmployee 对象一部分的私有 CommissionEmployee 数据成员。当 CommissionEmployee 的构造函数执行完毕后，它将控制权返回给 BasePlusCommissionEmployee 的构造函数，后者初始化 BasePlusCommissionEmployee 对象的 baseSalary。

![](img/0310f3cd20c160f0738f75124d000f05_544_0.png)

