

函数 getBaseSalary 和 setBaseSalary。编译器对这两个调用都生成错误，因为它们不是针对基类 CommissionEmployee 的成员函数进行的。句柄只能用于调用与该句柄关联的类类型的成员函数。（在此例中，仅针对 CommissionEmployee *，我们只能调用 CommissionEmployee 成员函数 setFirstName、getFirstName、setLastName、getLastName、setSocialSecurityNumber、getSocialSecurityNumber、setGrossSales、getGrossSales、setCommissionRate、getCommissionRate、earnings 和 print。）

```
// Fig. 12.3: fig12_03.cpp
// Attempting to invoke derived-class-only member functions
// via a base-class pointer.

#include <string>
#include "CommissionEmployee.h"
#include "BasePlusCommissionEmployee.h"
using namespace std;

int main()
{
   CommissionEmployee *commissionEmployeePtr = nullptr; // base class ptr
   BasePlusCommissionEmployee basePlusCommissionEmployee(
      "Bob", "Lewis", "333-33-3333", 5000, .04, 300 ); // derived class
   // aim base-class pointer at derived-class object (allowed)
   commissionEmployeePtr = &basePlusCommissionEmployee;

   // invoke base-class member functions on derived-class
   // object through base-class pointer (allowed)
   string firstName = commissionEmployeePtr->getFirstName();
   string lastName = commissionEmployeePtr->getLastName();
   string ssn = commissionEmployeePtr->getSocialSecurityNumber();
   double grossSales = commissionEmployeePtr->getGrossSales();
   double commissionRate = commissionEmployeePtr->getCommissionRate();

   // attempt to invoke derived-class-only member functions
   // on derived-class object through base-class pointer (disallowed)
   double baseSalary = commissionEmployeePtr->getBaseSalary();
   commissionEmployeePtr->setBaseSalary( 500 );
} // end main
```

GNU C++ 编译器错误消息：

```
fig12_03.cpp:28:47: error: 'class CommissionEmployee' has no member named
'getBaseSalary'
fig12_03.cpp:29:27: error: 'class CommissionEmployee' has no member named
'setBaseSalary'
```

图 12.3 | 通过基类指针尝试调用仅派生类的函数。

## 向下转型

编译器允许从指向派生类对象的基类指针访问仅派生类的成员，前提是我们显式地将基类指针强制转换为派生类指针——这称为向下转型。如您所知，可以将基类指针指向派生类对象。但是，如我们在图 12.3 中所示，基类指针只能用于调用基类中声明的 *仅* 函数。向下转型允许对由基类指针指向的派生类对象执行派生类特定的操作。向下转型后，程序可以调用不在基类中的派生类函数。向下转型是一项潜在的危险操作。第 12.8 节演示了如何安全地使用向下转型。

> **软件工程观察 12.3**
> 如果派生类对象的地址已赋给其某个直接或间接基类的指针，则将该基类指针强制转换回派生类类型的指针是可以接受的。事实上，必须这样做才能调用不在基类中出现的派生类成员函数。

## 12.3.4 虚函数和虚析构函数

在第 12.3.1 节中，我们将基类 CommissionEmployee 指针指向派生类 BasePlusCommissionEmployee 对象，然后通过该指针调用成员函数 print。请回顾，句柄的类型决定了调用哪个类的功能。在这种情况下，CommissionEmployee 指针在 BasePlusCommissionEmployee 对象上调用了 CommissionEmployee 成员函数 print，尽管该指针指向的是带有其自定义 print 函数的 BasePlusCommissionEmployee 对象。

> **软件工程观察 12.4**
> 使用虚函数时，用于调用成员函数的句柄类型决定了调用哪个版本的虚函数。

### 为什么虚函数有用

首先，我们来看看为什么虚函数有用。假设 Circle、Triangle、Rectangle 和 Square 等形状类都派生自基类 Shape。这些类中的每一个可能都被赋予了通过成员函数 draw 自身绘制的能力，但每个形状的函数都截然不同。在绘制一组形状的程序中，能够将所有形状统一视为基类 Shape 的对象将非常有用。然后，要绘制任何形状，我们可以简单地使用基类 Shape 指针调用函数 draw，并让程序根据基类 Shape 指针在任何给定时间所指向的对象的类型，*动态地*（即，在运行时）确定使用哪个派生类 draw 函数。这就是多态行为。

### 声明虚函数

要启用此行为，我们在基类中将 draw 声明为 **virtual** 函数，并在每个派生类中 **override** draw 以绘制相应的形状。从实现角度来看，**重写**函数与 *重新定义* 函数并无不同（即我们迄今为止一直采用的方法）。派生类中被重写的函数与其在基类中重写的函数具有 *相同的签名和返回类型*（即，*原型*）。如果不将基类函数声明为 virtual，则可以 *重新定义* 该函数。相比之下，如果将基类函数声明为 virtual，则可以 **override** 该函数以启用多态行为。我们通过在基类中将关键字 **virtual** 放在函数原型之前来声明虚函数。例如，

```
virtual void draw() const;
```

将出现在基类 Shape 中。前面的原型声明函数 draw 是一个不接受参数且不返回任何内容的虚函数。此函数被声明为 const，因为 draw 函数通常不会对其调用所在的 Shape 对象进行更改——虚函数不必是 const 函数。

> **软件工程观察 12.5**
> 一旦函数被声明为 virtual，它从该点开始在整个继承层次结构中都保持为 virtual，即使在派生类重写该函数时没有显式地将其声明为 virtual。

> **良好编程实践 12.1**
> 尽管某些函数由于类层次结构中较高处的声明而隐式为 virtual，但仍应在类层次结构的每个级别显式地将这些函数声明为 virtual，以提高程序的清晰度。

> **软件工程观察 12.6**
> 当派生类选择不重写来自其基类的虚函数时，派生类仅继承其基类的虚函数实现。

### 通过基类指针或引用调用虚函数

如果程序通过指向派生类对象的基类指针（例如，shapePtr->draw()）或指向派生类对象的基类引用（例如，shapeRef.draw()）调用虚函数，则程序将根据对象类型（而不是指针或引用类型）在执行时（即运行时）动态选择正确的派生类函数。在执行时（而不是在编译时）选择要调用的适当函数称为动态绑定或晚期绑定。

### 通过对象名调用虚函数

当通过引用特定对象的名称并使用点成员选择运算符（例如，squareObject.draw()）来调用虚函数时，函数调用在编译时解析（这称为静态绑定），并且被调用的虚函数是为该特定对象的类定义的（或继承的）函数——这不是多态行为。因此，虚函数的动态绑定仅发生在指针上（以及，如我们很快将看到的，引用上）。

### CommissionEmployee 层次结构中的虚函数

现在让我们看看虚函数如何在我们的员工层次结构中实现多态行为。图 12.4–12.5 分别是类 CommissionEmployee 和 BasePlusCommissionEmployee 的头文件。我们修改了这些文件，以将每个类的 earnings 和 print 成员函数声明为 virtual（图 12.4 的第 29–30 行和图 12.5 的第 19–20 行）。因为成员函数 earnings 和 print 在类 CommissionEmployee 中是 virtual，所以类 BasePlusCommissionEmployee 的 earnings 和 print 函数重写了类 CommissionEmployee 的相应函数。此外，类 BasePlusCommissionEmployee 的 earnings 和 print 函数被声明为 override。

