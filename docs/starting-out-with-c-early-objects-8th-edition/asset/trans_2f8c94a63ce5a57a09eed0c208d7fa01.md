
程序 7-4 包含一个名为 Demo 的类，其构造函数除了打印一条消息外什么也不做。之所以这样编写，是为了演示构造函数何时执行。因为 Demo 对象在两条 cout 语句之间创建，构造函数会在这两条语句产生的输出行之间打印其消息。

## 程序 7-4

```
// This program demonstrates when a constructor executes.
#include <iostream>
using namespace std;

class Demo
{
public:
   Demo() // Constructor
   {
      cout << "Now the constructor is running.\n";
   }
};

int main()
{
   cout << "This is displayed before the object is created.\n";
   Demo demoObj; // Define a Demo object
   cout << "This is displayed after the object is created.\n";
   return 0;
}
```

### 程序输出

在创建对象之前显示此内容。
构造函数正在运行。
在创建对象之后显示此内容。

在程序 7-4 中，我们将构造函数定义为类声明内部的内联函数。然而，与其他任何类成员函数一样，我们也可以只在类声明中放置其原型，然后在类外部定义它。在这种情况下，我们需要在函数名前面添加函数所属的类名和作用域解析运算符。但构造函数的名称与类名相同，因此名称会出现两次。如果在类外部定义 Demo 构造函数，函数头将如下所示。

```
Demo::Demo() // Constructor
{
   cout << "Now the constructor is running.\n";
}
```

## 程序 7-5

```
// This program uses a constructor to initialize a member variable.
#include <iostream>
#include <cmath>
using namespace std;

// Circle class declaration
class Circle
{ private:
    double radius;

public: // Member function prototypes
    Circle();
    void setRadius(double);
    double getArea();
};

// Circle member function implementation section

/**********************************************************************
* Circle::Circle
* This is the constructor. It initializes
* the radius class member variable.
**********************************************************************/
Circle::Circle()
{ radius = 1.0;
}

/**********************************************************************
* Circle::setRadius
* This function validates the value passed
* to it before assigning it to the radius
* member variable.
**********************************************************************/
void Circle::setRadius(double r)
{ if (r >= 0.0)
    radius = r;
// else leave it set to its previous value
}

/**********************************************************************
* Circle::getArea
* This function calculates and returns the
* Circle object's area. It does not need any
* parameters because it can directly access
* the member variable radius.
**********************************************************************/
```

### 程序 7-5（续）

```
47 double Circle::getArea()
48 { return 3.14 * pow(radius, 2);
49 }
50
51 /****************************************************************
52 * main *
53 * The main function creates and uses *
54 * 2 Circle objects. *
55 *****************************************************************/
56 int main()
57 {
58 // Define a Circle object. Because the setRadius function
59 // is never called for it, it will keep the value set
60 // by the constructor.
61 Circle circle1;
62
63 // Define a second Circle object and set its radius to 2.5
64 Circle circle2;
65 circle2.setRadius(2.5);
66
67 // Get and display each circle's area
68 cout << "The area of circle1 is " << circle1.getArea() << endl;
69 cout << "The area of circle2 is " << circle2.getArea() << endl;
70
71 return 0;
72 }
```

### 程序输出

circle1 的面积是 3.14
circle2 的面积是 19.625

## 重载构造函数

回顾第 6 章的内容，当两个或多个函数共享相同名称时，该函数名被认为是重载的。在 C++ 程序中，可以存在多个同名函数，只要它们的参数列表不同即可。

任何类成员函数都可以被重载，包括构造函数。例如，一个构造函数可能接受整数参数，而另一个构造函数接受 double。甚至可能有一个第三个构造函数接受两个整数。只要每个构造函数都有不同的参数列表，编译器就能将它们区分开来。

程序 7-6 声明并使用了一个名为 Sale 的类，该类有两个构造函数。第一个有一个接受销售税率的参数。第二个用于免税销售，没有参数。它将税率设置为 0。像这样没有参数的构造函数称为默认构造函数。

## 程序 7-6

```
// This program demonstrates the use of overloaded constructors.
#include <iostream>
#include <iomanip>
using namespace std;

// Sale class declaration
class Sale
{
private:
   double taxRate;

public:
   Sale(double rate)      // Constructor with 1 parameter
   { taxRate = rate;      // handles taxable sales
   }

   Sale()                 // Default constructor
   { taxRate = 0.0        // handles tax-exempt sales
   }

   double calcSaleTotal(double cost)
   { double total = cost + cost*taxRate;
      return total;
   }
};

int main()
{
   Sale cashier1(.06);    // Define a Sale object with 6% sales tax
   Sale cashier2;         // Define a tax-exempt Sale object

   // Format the output
   cout << fixed << showpoint << setprecision(2);

   // Get and display the total sale price for two $24.95 sales
   cout << "With a 0.06 sales tax rate, the total\n";
   cout << "of the $24.95 sale is $";
   cout << cashier1.calcSaleTotal(24.95) << endl;

   cout << "\nOn a tax-exempt purchase, the total\n";
   cout << "of the $24.95 sale is, of course, $";
   cout << cashier2.calcSaleTotal(24.95) << endl;
   return 0;
}
```

### 程序输出

销售税率为 0.06 时，总计
$24.95 销售的总计为 $26.45

免税购买时，总计
$24.95 销售的总计当然为 $24.95

请注意程序 7-6 第 29 行和第 30 行中两个 Sale 对象的定义方式。

```
Sale cashier1(.06);
Sale cashier2;
```

cashier1 名称后面有一对括号，用于传递给单参数构造函数的值。然而，cashier2 名称后面没有括号，因为它不发送任何参数。在 C++ 中，当使用默认构造函数定义对象时，不传递参数，因此不能有任何括号。

```
Sale cashier2(); // Wrong!
Sale cashier2; // Correct
```

## 默认构造函数

Sale 类需要一个默认构造函数来处理免税销售。其他类可能看起来不需要一个——例如，如果从它们创建的对象总是预期将参数传递给构造函数。然而，每当你设计一个将有构造函数的类时，包含一个默认构造函数被视为良好的编程实践。如果你没有默认构造函数，而程序尝试在不传递任何参数的情况下创建对象，它将无法编译。这是因为必须有一个构造函数来创建对象。为了创建一个不传递任何参数的对象，必须有一个不期望任何参数的构造函数——即默认构造函数。如果程序员为类没有编写任何构造函数，编译器会自动为其创建一个默认构造函数。然而，当程序员编写一个或多个构造函数（即使它们都有参数）时，编译器不会创建默认构造函数。因此，这是程序员的责任。

一个类可以有多个构造函数，但只能有一个默认构造函数。这是因为如果多个函数具有相同的名称，编译器必须能够从它们的参数列表中确定在任何给定时间调用的是哪一个。它使用传递给函数的参数的数量和类型来确定调用哪个重载函数。因为只能有一个能够接受无参数的类名函数，所以只能有一个默认构造函数。

通常，如 Sale 类所示，默认构造函数没有参数。但是，可以有一个带参数的默认构造函数，前提是所有参数都有默认值，这样它就可以不带参数调用。创建一个不接受参数的构造函数和另一个带参数但允许所有参数都有默认值的构造函数是错误的。这本质上会创建两个“默认”构造函数。以下类声明非法地这样做了。

```
class Sale // Illegal declaration!
{
 private:
 double taxRate;

 public:
 Sale() // Default constructor with no arguments
 { taxRate = 0.05; }

 Sale(double r = 0.05) // Default constructor with a default argument
 { taxRate = r; }

 double calcSaleTotal(double cost)
 { double total = cost + cost * taxRate;
 return total;
 }
};
