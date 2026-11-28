

其中一个是名为 length 的成员函数，它返回字符串对象中存储的字符串的长度。以下代码演示了这一点：

```
cout << city.length() << endl; // This prints 7
cout << state.length() << endl; // This prints 8
```

这些语句都调用同一个成员函数，但在每种情况下，它都使用对象自己的数据。city 中存储的数据是长度为 7 的字符串。state 中存储的数据是长度为 8 的字符串。

重要的是，要创建和使用字符串对象，我们不需要知道 string 类是如何实现的。我们只需要知道它可以持有什么类型的数据，以及可以调用哪些函数来操作数据。

## 创建您自己的类

要创建自己的类，必须编写类声明。以下是类声明的一般格式。

```
class ClassName    // Class declaration begins with
{                  // the key word class and a name.
   Declarations for class member variables
   and member functions go here.
};                 // Notice the required semicolon.
```

我们将通过一步步构建一个类来学习如何实现类。我们的示例将是图 7-1 中所示的简单 Circle 类。第一步是确定类应该具有哪些成员变量和成员函数。在此情况下，正如已经描述的那样，我们确定类需要一个成员变量来保存圆的半径，以及两个成员函数：setRadius 和 calcArea。

NOTE: 此信息连同其他设计信息，有时会使用面向对象建模“语言”（称为统一建模语言，或 UML）的一部分的可视化建模工具来表示。图 7-1 说明了一种常用的 UML 图类型，称为类图。您将在本章后面看到更多此类示例。

一旦类设计完成，下一步就是编写类声明。这告诉编译器类包含什么。以下是我们 Circle 类的声明。请注意，类名以大写字母开头。虽然这不是严格要求，但惯例是类名始终以大写字母开头。

```
class Circle
{  private:
   double radius;
   public:
   void setRadius(double r)
   {  radius = r;  }
   double calcArea()
   {  return 3.14 * pow(radius, 2);  }
};
```

## 访问说明符

类声明与图 7-1 非常相似，只是添加了每个成员函数的实际代码以及两个关键字 private 和 public。这些被称为访问说明符，因为它们指定谁可以访问类的各种成员。请注意，每个访问说明符后面都跟着一个冒号。公共成员变量可以被类外部的函数访问，公共成员函数可以被类外部的函数调用。另一方面，私有成员变量只能由同一个类的成员函数访问，私有成员函数只能由类的其他成员函数调用。如果我们完全省略了 public 和 private 这两个词，那么一切都将默认为私有。这将不太有用，因为除了特殊情况外，类外部的任何函数都无法使用该类。

在我们的 Circle 类中，成员变量 radius 被声明为私有，成员函数被声明为公共。这很常见。成员数据通常设为私有以保护它。然后创建公共函数，以便从类外部对这些数据进行精心控制的访问。目前，我们所有的类成员变量都将声明为私有，所有成员函数都将声明为公共。稍后您将看到使用私有成员函数的情况。

![](img/b0fd593dc94af7459b788a558d2ae110_447_0.png)

> NOTE: 如果类外部的程序语句尝试访问私有成员，将导致编译器错误。稍后您将学习如何给予外部函数特殊权限以访问私有类成员。

## private 和 public 成员的位置

无论我们先列出私有成员还是公共成员都无关紧要。事实上，甚至不要求相同访问说明的所有成员都声明在一起。下面两个示例都是 Circle 类的合法声明。

```
class Circle
{ public:
   void setRadius(double r)
   { radius = r; }
   double calcArea ()
   { return 3.14 * pow(radius, 2); }
private:
   double radius;
};

class Circle
{ public:
   void setRadius(double r)
   { radius = r; }
private:
   double radius;
public:
   double calcArea ()
   { return 3.14 * pow
      (radius, 2); }
};
```

大多数程序员认为将私有成员和公共成员分开更有条理，大多数教师也希望您这样做。在本文中，我们遵循标准做法，先列出私有成员，然后是公共成员，如最初的 Circle 声明所示。

## 7.4 创建和使用对象

**概念：** 对象是类的实例。它们在类声明后通过定义语句创建。

类声明类似于房子的蓝图。蓝图本身不是房子，而是对房子的详细描述。当我们使用蓝图来建造实际房子时，可以说我们正在构建蓝图所描述房子的一个实例。如果我们愿意，可以从同一张蓝图建造几座相同的房子。每座房子都是蓝图所描述房子的一个独立实例。此观点在图 7-3 中得到说明。

![](img/b0fd593dc94af7459b788a558d2ae110_448_0.png)

## 图 7-3

![](img/b0fd593dc94af7459b788a558d2ae110_448_1.png)

类声明起到类似的作用。它描述了从类创建的对象在构建时会是什么样子。从它创建的每个对象都称为类的一个 *实例*，定义类对象称为 *实例化* 类。

您定义的类的类对象是通过简单的定义语句创建的，就像头文件中定义的类的对象以及变量一样。例如，以下语句将 `circle1` 和 `circle2` 定义为 `Circle` 类的两个对象：

```
Circle circle1,
circle2;
```

它们是 `Circle` 类的两个不同实例，为其成员变量中存储的值分配了不同的内存。

## 访问对象的成员

类对象的公共成员通过点运算符访问。您在上一节中看到过这一点，当时我们为字符串对象 city 调用了 length 函数，使用如下语句：

```
cout << city.length() << endl;
```

以下语句调用 circle1 和 circle2 的 setRadius 函数。

```
circle1.setRadius(1.0); // This sets circle1's radius to 1.0
circle2.setRadius(2.5); // This sets circle2's radius to 2.5
```

请注意，成员函数就像常规函数一样，如果定义为接受参数，在调用时可以传递参数。我们定义 setRadius 以接受一个 double 参数。

如前所述，对象的成员变量通常声明为私有。但是，如果其中一个声明为公共，也可以通过使用点运算符从类外部访问它。如果 circle 类的 radius 变量是公共的，我们可以像这样设置它：

```
circle1.radius = 1.0;
circle2.radius = 2.5;
```

现在半径已经设置，我们可以调用 calcArea 成员函数来返回 Circle 对象的面积：

```
cout << "The area of circle1 is " << circle1.calcArea() << endl;
cout << "The area of circle2 is " << circle2.calcArea() << endl;
```

程序 7-1 是一个演示 Circle 类的完整程序。请注意，创建和使用 Circle 对象的语句在 main 中，而不是在类声明中。

## 程序 7-1

```
1 // This program demonstrates a simple class.
2 #include <iostream>
3 #include <cmath>
4
5 using namespace std;
6
7 // Circle class declaration
8 class Circle
9 { private:
10   double radius;
11
12  public:
13   void setRadius(double r)
14   { radius = r; }
15
16   double calcArea()
17   { return 3.14 * pow(radius, 2); }
18 };
```

