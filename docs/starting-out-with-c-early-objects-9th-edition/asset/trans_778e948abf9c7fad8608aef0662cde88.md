
## 访问器和修改器

### 程序 7-1（续）

```cpp
int main()
{
    // Define 2 Circle objects
    Circle circle1,
           circle2;

    // Call the setRadius function for each circle
    circle1.setRadius(1);   // This sets circle1's radius to 1.0
    circle2.setRadius(2.5); // This sets circle2's radius to 2.5

    // Call the calcArea function for each circle and
    // display the returned result
    cout << "The area of circle1 is " << circle1.calcArea() << endl;
    cout << "The area of circle2 is " << circle2.calcArea() << endl;

    return 0;
}
```

### 程序输出

```
The area of circle1 is 3.14
The area of circle2 is 19.625
```

请注意程序 7-1 中第 13 行和第 16 行，类成员函数 setRadius 和 calcArea 如何使用成员变量 radius。它们不需要使用点运算符来引用它，因为类的成员函数可以像访问普通变量一样访问同一类的成员变量，无需任何额外表示法。还要注意，类成员函数 calcArea 只使用但不修改成员变量 radius。像这样的函数，使用类变量的值但不更改它，称为访问器。另一方面，函数 setRadius 修改 radius 的内容。像这样的成员函数，将值存储在成员变量中或更改其值，称为修改器。有些程序员将修改器称为设置函数或 setter 函数，因为它们设置类变量的值，并将访问器称为获取函数或 getter 函数，因为它们只是检索或使用值。

## 7.5 定义成员函数

概念：类成员函数可以在类声明内部或外部定义。

类成员函数的定义与普通函数类似。除了我们稍后将介绍的少数特殊情况外，它们都有一个函数头，包括返回类型（可能是 void）、函数名和参数列表（可能为空）。执行函数操作的语句包含在函数头后面的一对花括号内。

在前一节中，当我们定义 `Circle` 类时，我们在类声明本身中定义了它的两个成员函数。当类函数在那里定义时，它被称为内联函数。内联函数提供了一种在类声明中包含函数信息的便捷方式，但它们只能在函数体非常短时使用，通常是一行。当函数体较长时，我们在类声明中放置函数的原型，而不是函数定义本身。然后我们将函数定义放在类声明外部，要么紧随其后，要么放在单独的文件中。

尽管我们 `Circle` 类中的两个函数足够短，可以编写为内联函数，但我们将把它们重写为常规函数，定义在类声明外部，以说明如何操作。在类声明内部，函数将被以下原型替换：

```
void setRadius(double);
double calcArea();
```

在类声明之后，我们将放置一个函数实现部分，包含以下函数定义：

```
void Circle::setRadius(double r)
{
   radius = r;
}

double Circle::calcArea()
{   return 3.14 * pow(radius, 2);
}
```

请注意，这些看起来像普通函数，只是类名和双冒号（::）放在函数返回类型之后，紧挨着函数名之前。:: 符号称为作用域解析运算符。它用于指示这些是类成员函数，并告诉编译器它们属于哪个类。

> **警告！** 类名和作用域解析运算符是函数名的扩展。当函数在类声明外部定义时，这些必须存在，并且必须位于函数头中函数名的紧前面。

以下是一些其他示例，说明当类函数在类声明外部定义时如何使用作用域解析。

```
double calcArea()        // Wrong! The class name and scope
                         // resolution operator are missing.

Circle::double calcArea() // Wrong! The class name and scope
                          // resolution operator are misplaced.

double Circle::calcArea() // Correct!
```

程序 7-2 修订了程序 7-1，以在类外部定义类成员函数。

```
// This program demonstrates a simple class with member functions
// defined outside the class declaration.
#include <iostream>
#include <cmath>
using namespace std;

// Circle class declaration
class Circle
{
   private:
      double radius; // This is a member variable.

   public:
      void setRadius(double); // These are just prototypes
      double calcArea(); // for the member functions.
};

// The member function implementation section follows. It contains the
// actual function definitions for the Circle class member functions.

/***********************************************************
 * Circle::setRadius
 * This function copies the argument passed into the parameter to *
 * the private member variable radius. *
 ***********************************************************/
void Circle::setRadius(double r)
{
   radius = r;
}

/***********************************************************
 * Circle::calcArea
 * This function calculates and returns the Circle object's area. *
 * It does not need any parameters because it already has access *
 * to the member variable radius. *
 ***********************************************************/
double Circle::calcArea()
{ return 3.14 * pow(radius, 2);
}

/***********************************************************
 * main
 ***********************************************************/
int main()
{
   Circle circle1,
          circle2; // Define 2 Circle objects

   circle1.setRadius(1); // This sets circle1's radius to 1.0
   circle2.setRadius(2.5); // This sets circle2's radius to 2.5
```

### 程序 7-2（续）

```
// Get and display each circle's area
cout << "The area of circle1 is " << circle1.calcArea() << endl;
cout << "The area of circle2 is " << circle2.calcArea() << endl;
return 0;
}
```

### 程序输出与程序 7-1 相同。

## 类成员函数的命名约定

程序 7-3 提供了使用类和对象的另一个示例。它声明并实现了一个 Rectangle 类，该类有两个私有成员变量和五个公共成员函数。请注意，程序 7-3 中四个成员函数的名称以单词 set 或 get 开头。函数 setLength 和 setWidth 是修改器，或设置函数。通常使用单词 set 后跟要设置其值的成员变量的名称来命名修改器。如您所料，setLength 函数设置 length 成员变量的值，setWidth 函数设置 width 成员变量的值。

成员函数 getLength 和 getWidth 是访问器，或获取函数。通常使用单词 get 后跟要获取其值的成员变量的名称来命名访问器，前提是它只返回变量中存储的值。函数 getLength 返回 length 成员变量中存储的值，而 getWidth 返回 width 成员变量中存储的值。最后一个成员函数 calcArea 是一个访问器函数，因为它只是使用类变量中存储的值而不更改它。但是，它的名称不以 get 开头，因为它计算要返回的值，而不是仅仅检索类变量中存储的值。

### 程序 7-3

```
// This program implements a Rectangle class.
#include <iostream>
using namespace std;
// Rectangle class declaration
class Rectangle
{
private:
   double length;
   double width;
public:
   void setLength(double);
   void setWidth(double);
   double getLength();
   double getWidth();
   double calcArea();
};
```
