

```cpp
// print BasePlusCommissionEmployee object
void BasePlusCommissionEmployee::print() const
{
   // derived class cannot access the base class's private data
   cout << "base-salaried commission employee: " << firstName << ' '
      << lastName << "\nsocial security number: " << socialSecurityNumber
      << "\ngross sales: " << grossSales
      << "\ncommission rate: " << commissionRate
      << "\nbase salary: " << baseSalary;
} // end function print
```

## Xcode 4.5 中 LLVM 编译器的编译错误

```
BasePlusCommissionEmployee.cpp:37:26:
'commissionRate' is a private member of 'CommissionEmployee'
BasePlusCommissionEmployee.cpp:37:43:
'grossSales' is a private member of 'CommissionEmployee'
BasePlusCommissionEmployee.cpp:44:53:
'firstName' is a private member of 'CommissionEmployee'
BasePlusCommissionEmployee.cpp:45:10:
'lastName' is a private member of 'CommissionEmployee'
BasePlusCommissionEmployee.cpp:45:40:
'socialSecurityNumber' is a private member of 'CommissionEmployee'
BasePlusCommissionEmployee.cpp:45:54:
'grossSales' is a private member of 'CommissionEmployee'
BasePlusCommissionEmployee.cpp:45:73:
'commissionRate' is a private member of 'CommissionEmployee'
BasePlusCommissionEmployee.cpp:47:31:
'grossSales' is a private member of 'CommissionEmployee'
BasePlusCommissionEmployee.cpp:47:35:
'commissionRate' is a private member of 'CommissionEmployee'
```

### 图 11.11 | BasePlusCommissionEmployee 实现文件：派生类无法访问私有基类数据。（第 2 部分，共 2 部分。）

图 11.11 显示了 BasePlusCommissionEmployee 的成员函数实现。构造函数（第 9–16 行）引入了基类初始化器语法（第 13 行），该语法使用成员初始化器将参数传递给基类（CommissionEmployee）构造函数。C++ 要求派生类构造函数调用其基类构造函数，以初始化继承到派生类中的基类数据成员。第 13 行通过显式调用名为 CommissionEmployee 的构造函数来实现此操作，将构造函数的参数 first、last、ssn、rate 作为参数传递，以分别初始化基类数据成员 firstName、lastName、socialSecurityNumber、grossSales 和 commissionRate。如果 BasePlusCommissionEmployee 的构造函数未显式调用类 CommissionEmployee 的构造函数，C++ 将尝试隐式调用类 CommissionEmployee 的默认构造函数——但该类没有这样的构造函数，因此编译器将发出错误。回顾第 3 章，编译器会为任何未显式包含构造函数的类提供一个无参数的默认构造函数。但是，CommissionEmployee 确实显式包含了一个构造函数，因此不提供默认构造函数。

> **常见编程错误 11.1**
> 当派生类构造函数调用基类构造函数时，传递给基类构造函数的参数必须与基类构造函数中指定的某个构造函数的参数数量和类型一致；否则，将发生编译错误。

**性能提示 11.1**
在派生类构造函数中，在成员初始化列表中显式调用基类构造函数并初始化成员对象，可防止重复初始化（即先调用默认构造函数，然后在派生类构造函数体中再次修改数据成员）。

## 访问基类私有成员时的编译错误

编译器为图 11.11 第 37 行生成错误，因为基类 CommissionEmployee 的数据成员 commissionRate 和 grossSales 是私有的——派生类 BasePlusCommissionEmployee 的成员函数不允许访问基类 CommissionEmployee 的私有数据。出于同样的原因，编译器还会在 BasePlusCommissionEmployee 的 print 成员函数的第 44–47 行发出其他错误。可以看出，C++ 严格执行对私有数据成员访问的限制，以至于即使是派生类（与其基类关系密切）也无法访问基类的私有数据。

## 防止 BasePlusCommissionEmployee 中的错误

我们故意在图 11.11 中包含了错误代码，以强调派生类的成员函数无法访问其基类的私有数据。BasePlusCommissionEmployee 中的错误本可通过使用从类 CommissionEmployee 继承的 get 成员函数来防止。例如，第 37 行本可调用 getCommissionRate 和 getGrossSales 来分别访问 CommissionEmployee 的私有数据成员 commissionRate 和 grossSales。同样，第 44–47 行本可使用适当的 get 成员函数来检索基类数据成员的值。在下一个示例中，我们将展示使用受保护数据也能让我们避免本示例中遇到的错误。

## 在派生类头文件中使用 #include 包含基类头文件

请注意，我们在派生类的头文件中 #include 基类的头文件（图 11.10 第 8 行）。出于三个原因，这是必要的。首先，为了让派生类在第 10 行中使用基类的名称，我们必须告诉编译器基类存在——CommissionEmployee.h 中的类定义正好做到了这一点。

第二个原因是，编译器使用类定义来确定该类对象的大小（如第 3.6 节中所讨论）。创建类对象的客户端程序 #include 类定义，以使编译器能够为对象预留适当的内存量。在使用继承时，派生类对象的大小取决于其类定义中显式声明的数据成员以及从其直接基类和间接基类继承的数据成员。在第 8 行中包含基类的定义，允许编译器确定成为派生类对象一部分的基类数据成员的内存要求，从而有助于派生类对象的总大小。

第 8 行的最后一个原因是，允许编译器确定派生类是否正确地使用了基类的继承成员。例如，在图 11.10–11.11 的程序中，编译器使用基类的头文件来确定派生类正在访问的数据成员在基类中是私有的。由于这些成员对派生类不可访问，编译器会生成错误。编译器还使用基类的函数原型来验证派生类对继承的基类函数所做的函数调用。

## 继承层次结构中的链接过程

在第 3.7 节中，我们讨论了创建可执行 GradeBook 应用程序的链接过程。在该示例中，您看到客户端的目标代码与类 GradeBook 的目标代码以及客户端代码或类 GradeBook 中使用的任何 C++ 标准库类的目标代码进行了链接。

链接过程与使用继承层次结构中类的程序类似。该过程需要程序中使用的所有类的目标代码，以及程序所使用的任何派生类的直接基类和间接基类的目标代码。假设客户端想要创建一个使用类 BasePlusCommissionEmployee 的应用程序，该类是 CommissionEmployee 的派生类（我们将在第 11.3.4 节中看到此示例）。在编译客户端应用程序时，客户端的目标代码必须与类 BasePlusCommissionEmployee 和 CommissionEmployee 的目标代码进行链接，因为 BasePlusCommissionEmployee 从其基类 CommissionEmployee 继承成员函数。代码还将与类 CommissionEmployee、类 BasePlusCommissionEmployee 或客户端代码中使用的任何 C++ 标准库类的目标代码进行链接。这为程序提供了访问程序可能使用的所有功能实现的途径。

## 11.3.4 使用受保护数据的 CommissionEmployee–BasePlusCommissionEmployee 继承层次结构

第 3 章介绍了访问说明符 公共 和 私有。基类的公共成员可在其体内以及程序持有该类或其派生类对象的句柄（即名称、引用或指针）的任何位置访问。基类的私有成员仅可在其体内及其友元访问。在本节中，我们将介绍访问说明符 **受保护**。

使用受保护访问提供了介于公共访问和私有访问之间的中级保护。为了使类 BasePlusCommissionEmployee 能够 **直接访问** CommissionEmployee 数据成员 firstName、lastName、socialSecurityNumber、grossSales 和 commissionRate，我们在基类中将这些成员声明为 **受保护**。基类的受保护成员 **可以** 在该基类的体内、由该基类的成员和友元访问，以及由从该基类派生的任何类的成员和友元访问。

## 使用受保护数据定义基类 CommissionEmployee

类 CommissionEmployee（图 11.12）现在将数据成员 firstName、lastName、socialSecurityNumber、grossSales 和 commissionRate 声明为受保护（第 31–36 行），而非私有。成员函数实现与图 11.5 中的相同，因此此处不显示 CommissionEmployee.cpp。

```
1 // Fig. 11.12: CommissionEmployee.h
2 // CommissionEmployee class definition with protected data.
3 #ifndef COMMISSION_EMPLOYEE_H
4 #define COMMISSION_EMPLOYEE_H
5
```

### 图 11.12 | 声明受保护数据以允许派生类访问的 CommissionEmployee 类定义。（第 1 部分，共 2 部分。）

