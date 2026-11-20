

为了展示其外观，此处将其编写为类外的成员函数定义。我将其指定为内联，因为我们可以在不显著增加代码大小的情况下获得速度提升。假设你已在类的公有部分声明了该函数，则可以通过编写如下语句来使用它：

```
double len = box2.GetLength(); // Obtain data member length
```

你只需为希望向外部公开的每个数据成员编写类似的函数，即可在不影响类安全性的前提下访问其值。当然，如果将这些函数的定义放在类定义内部，它们默认也是内联的。

## 类的友元函数

出于种种原因，你可能希望某些非类成员的特定函数仍能访问类的所有成员——这相当于一个拥有特殊权限的精英群体。此类函数称为类的友元函数，使用关键字 friend 定义。你可以在类定义中包含友元函数的原型，也可以包含完整的函数定义。在类定义内部定义的友元函数默认也是内联的。

> 注意 友元函数不是类的成员，因此访问属性不适用于它们。它们只是拥有特殊权限的普通全局函数。

假设你想在 CBox 类中实现一个友元函数，用于计算 CBox 对象的表面积。

## 试一试：使用友元计算表面积

你可以通过以下示例了解友元函数的工作原理：

```
// Ex7_08.cpp
// Creating a friend function of a class
#include <iostream>
using std::cout;
using std::endl;

class CBox
{
public:
   // Constructor definition
   explicit CBox(double lv = 1.0, double bv = 1.0, double hv = 1.0)
   {
      cout << endl << "Constructor called.";
      m_Length = lv; // Set values of
      m_Width = bv;                 // data members
      m_Height = hv;
   }
   // Function to calculate the volume of a box
   double Volume()
   {
      return m_Length*m_Width*m_Height;
   }
private:
   double m_Length;          // Length of a box in inches
   double m_Width;           // Width of a box in inches
   double m_Height;          // Height of a box in inches
   // Friend function
   friend double BoxSurface(CBox aBox);
}
// friend function to calculate the surface area of a Box object
double BoxSurface(CBox aBox)
{
   return 2.0*aBox.m_Length*aBox.m_Width +
         aBox.m_Length*aBox.m_Height +
         aBox.m_Height*aBox.m_Width;
}
int main()
{
   CBox match(2.2, 1.1, 0.5);   // Declare match box
   CBox box2;                   // Declare box2 - no initial values
cout << endl
      << "Volume of match = "
      << match.Volume();
cout << endl
      << "Surface area of match = "
      << BoxSurface(match);
cout << endl
      << "Volume of box2 = "
      << box2.Volume();
cout << endl
      << "Surface area of box2 = "
      << BoxSurface(box2);
cout << endl;
return 0;
}
```

## 工作原理

你通过在函数原型前加上关键字 friend，将 BoxSurface() 函数声明为 CBox 类的友元。由于 BoxSurface() 函数本身是一个全局函数，因此将友元声明放在类定义的任何位置都无区别，但将此类声明放置在一致的位置是个好主意。你可以看到，我选择将其放在类的所有公有和私有成员之后。请记住，友元函数不是类的成员，因此访问属性不适用。

函数定义紧随类定义之后。请注意，你在 BoxSurface() 的定义中指定对对象数据成员的访问，使用作为参数传递给函数的 CBox 对象。由于友元函数不是类成员，数据成员不能仅通过其名称引用。每个数据成员都必须由对象名称限定，这与在普通函数中的方式完全相同，当然，普通函数不能访问类的私有成员。友元函数与普通函数相同，区别在于它可以不受限制地访问其作为友元的类或类的所有成员。

该示例产生以下输出：

```
Constructor called.
Constructor called.
Volume of match = 1.21
Surface area of match = 8.14
Volume of box2 = 1
Surface area of box2 = 6
```

这正是你所期望的结果。友元函数正在根据私有成员的值计算 CBox 对象的表面积。

## 将友元函数定义放在类内部

你本可以将函数定义与其作为 CBox 类友元的声明合并在类定义中，代码将像以前一样运行。类中的函数定义如下：

```
friend double BoxSurface(CBox aBox)
{
    return 2.0*(aBox.m_Length*aBox.m_Width +
                aBox.m_Length*aBox.m_Height +
                aBox.m_Height*aBox.m_Width);
}
```

然而，这在代码可读性方面存在若干缺点。虽然该函数仍然具有全局作用域，但代码读者可能并不明显，因为该函数隐藏在类定义的主体中。

## 默认拷贝构造函数

假设你使用以下语句声明并初始化一个 CBox 对象 box1：

```
CBox box1(78.0, 24.0, 18.0);
```

现在你想创建另一个与第一个完全相同的 CBox 对象。你希望使用 box1 初始化第二个 CBox 对象。让我们试一下。

## 试一试：在实例之间复制信息

以下示例展示了此过程：

![](img/285328c3dc38864544b261ce1963585c_430_0.png)

```
// Ex7_09.cpp
// Initializing an object with an object of the same class
#include <iostream>
using std::cout;
using std::endl;

class CBox
{ // Class definition at global scope
public:
    // Constructor definition
    // explicit CBox(double lv = 1.0, double bv = 1.0, double hv = 1.0)
    {
        cout << endl << "Constructor called.";
        m_Length = lv; // Set values of
        m_Width = bv; // data members
        m_Height = hv;
    }

    // Function to calculate the volume of a box
    double Volume()
    {
        return m_Length*m_Width*m_Height;
    }

private:
    double m_Length; // Length of a box in inches
    double m_Width; // Width of a box in inches
    double m_Height; // Height of a box in inches
};

int main()
{
    CBox box1(78.0, 24.0, 18.0);
    CBox box2 = box1; // Initialize box2 with box1

    cout << endl
        << "box1 volume = " << box1.Volume()
        << endl
        << "box2 volume = " << box2.Volume();

    cout << endl;
    return 0;
}
```

该示例产生以下输出：

```
Constructor called.
box1 volume = 33696
box2 volume = 33696
```

## 工作原理

显然，程序运行正常，两个盒子的体积相同。然而，如输出所示，我们的构造函数仅为 box1 的创建被调用了一次。问题是，box2 是如何创建的？其机制类似于你未定义构造函数而编译器提供默认构造函数以允许创建对象时所经历的机制。在此情况下，编译器生成所谓拷贝构造函数的默认版本。

拷贝构造函数正是我们在此所做的事情——它通过用同一类的现有对象进行初始化来创建类的对象。拷贝构造函数的默认版本通过逐个成员地复制现有对象来创建新对象。

这对于 CBox 这样的简单类来说没问题，但对于许多类——例如，具有指针或数组作为成员的类——则无法正常工作。事实上，对于此类类，默认拷贝构造函数可能在你的程序中创建严重错误。在这些情况下，你必须创建自己的类拷贝构造函数。这需要一种特殊的方法，你将在本章末尾和下一章中更全面地探讨。

## this 指针

在 CBox 类中，你在类定义中使用类成员名称编写了 Volume() 函数。当然，你创建的每个 CBox 类型对象都包含这些成员，因此必须有一种机制让函数引用调用该函数的特定对象的成员。

当任何成员函数执行时，它会自动包含一个名为 this 的隐藏指针，该指针指向用于函数调用的对象。因此，在执行期间访问 Volume() 函数中的成员 m_Length 时，它实际上是指 this->m_Length，即对正在使用的对象成员的完全限定引用。编译器负责将必要的指针名称 this 添加到函数中的成员名称。

如果需要，你可以在成员函数中显式使用 this 指针。例如，你可能希望返回指向当前对象的指针。

## 试一试：显式使用 this

你可以向 CBox 类添加一个公有函数，用于比较两个 CBox 对象的体积。

```
// Ex7_10.cpp
// Using the pointer this
#include <iostream>
#include <cstdlib>
using std::cout;
using std::endl;
```

