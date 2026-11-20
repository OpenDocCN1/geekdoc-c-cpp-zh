

![](img/cd2ccde59e96c04ece6f9813fb59cffa_414_0.png)

## 图 7-5

> **注意** 当然，编译器确保将函数内联展开不会导致变量名或作用域方面的任何问题。

编译器并不总能将函数代码内联插入（例如递归函数或你已获取其地址的函数），但通常情况下它会起作用。它最适合用于非常短小、简单的函数，例如 CBox 类中的函数 Volume()，因为此类函数执行速度更快，且插入函数体代码不会显著增加可执行模块的大小。

当函数定义位于类定义之外时，编译器将该函数视为普通函数，函数调用将以通常方式工作；不过，你也可以告诉编译器，如果可能，你希望该函数被视为内联函数。只需将关键字 inline 放在函数头部开头即可实现。因此，对于此函数，定义如下：

```
// Function to calculate the volume of a box
inline double CBox::Volume()
{
    return m_Length*m_Width*m_Height;
}
```

使用此函数定义后，程序将与原程序完全相同。这样，如果你选择，可以将成员函数定义放在类定义之外，同时仍保留内联的执行性能优势。

你可以将关键字 inline 应用于程序中与类无关的普通函数，以获得相同的效果。不过，请记住，它最适合用于短小、简单的函数。

你现在需要进一步了解声明类对象时会发生什么。

## 类构造函数

在前面的程序示例中，你声明了 CBox 对象 box1 和 box2，然后费力地逐个处理每个对象的每个数据成员，以便为其赋予初始值。这种方法从多个方面来说都不尽如人意。首先，很容易忽略初始化某个数据成员，尤其是当类拥有比 CBox 类多得多的数据成员时。为复杂类的多个对象初始化数据成员可能需要大量的赋值语句。这种方法的最后限制在于，当你定义不具有 public 属性的类数据成员时，无论如何你都无法从类外部访问它们。必须有一种更好的方法，当然，确实存在——它被称为类构造函数。

### 什么是构造函数？

类构造函数是类中的一种特殊函数，负责在需要时创建新对象。因此，构造函数提供了在创建对象时对其进行初始化，并确保数据成员仅包含有效值的机会。一个类可以有多个构造函数，使你能够以多种方式创建对象。

在类中命名构造函数没有任何余地——它们始终与定义它们的类同名。例如，函数 CBox() 是我们类 CBox 的构造函数。它也没有返回类型。为构造函数指定返回类型是错误的；你甚至不能将其写为 void。类构造函数的主要目的是为类的数据元素赋予初始值，构造函数不需要也不允许有返回类型。如果你不小心为构造函数指定了返回类型，编译器将以错误号 C2380 将其报告为错误。

### 尝试一下 向 CBox 类添加构造函数

让我们扩展 CBox 类以包含一个构造函数。

![](img/cd2ccde59e96c04ece6f9813fb59cffa_415_0.png)

// Ex7_04.cpp
// Using a constructor
#include <iostream>
using std::cout;
using std::endl;

class CBox
{
public:
   double m_Length;   // Length of a box in inches
   double m_Width;    // Width of a box in inches
   double m_Height;   // Height of a box in inches

   // Constructor definition
   CBox(double lv, double bv, double hv)
   {
      cout << endl << "Constructor called.";
      m_Length = lv;   // Set values of
      m_Width = bv;
      m_Height = hv;
      // data members
   }

   // Function to calculate the volume of a box
   double Volume()
   {
      return m_Length * m_Width * m_Height;
   }

   int main()
   {
      CBox box1(78.0, 24.0, 18.0); // Declare and initialize box1
      CBox cigarBox(8.0, 5.0, 1.0); // Declare and initialize cigarBox

      double boxVolume(0.0); // Stores the volume of a box

      boxVolume = box1.Volume(); // Calculate volume of box1
      cout << endl
           << "Volume of box1 = " << boxVolume;

      cout << endl
           << "Volume of cigarBox = "
           << cigarBox.Volume();

      cout << endl;
      return 0;
   }
代码清单 Ex7_04.cpp

### 工作原理

CBox() 构造函数带有三个 double 类型的参数，分别对应 CBox 对象的 m_Length、m_Width 和 m_Height 成员的初始值。构造函数中的第一条语句会输出一条消息，以便你了解它何时被调用。在生产程序中你不会这样做，但由于它在显示构造函数何时被调用方面非常有帮助，因此在测试程序时经常使用。我会为了说明目的定期使用它。构造函数体中的代码非常简单。它只是将你在调用构造函数时传递的参数赋值给相应的数据成员。如果需要，你还可以包含检查，确保提供了有效的非负参数，在实际场景中你可能也希望这样做，但我们在这里的主要兴趣是了解该机制的工作原理。

在 main() 中，你按顺序为数据成员 m_Length、m_Width 和 m_Height 提供初始化值来声明对象 box1。这些值位于对象名称后面的括号中。这使用了函数式初始化表示法，如你在第 2 章中所见，也可应用于初始化基本类型的普通变量。你还声明了第二个 CBox 类型的对象，名为 cigarBox，它也具有初始化值。

box1 的体积使用成员函数 Volume() 计算，如同前面的示例一样，然后在屏幕上显示。你还会显示 cigarBox 的体积值。示例的输出如下：

```
Constructor called.
Constructor called.
Volume of box1 = 33696
Volume of cigarBox = 40
```

前两行是构造函数 CBox() 的两次调用输出的，每个声明的对象各一次。当声明 CBox 对象时，类定义中你提供的构造函数会自动被调用，因此两个 CBox 对象都使用声明中出现的初始化值进行初始化。这些值按声明中编写的顺序作为参数传递给构造函数。如你所见，box1 的体积与之前相同，而 cigarBox 的体积看起来可疑地像是其尺寸的乘积，这真是一种解脱。

### 默认构造函数

尝试修改上一个示例中的构造函数，添加你之前在 Ex7_03.cpp 中拥有的 box2 声明：

```
CBox box2;        // Declare box2 of type CBox
```

在这里，你没有为 box2 提供初始化值。当你重新生成此版本的程序时，会收到错误消息：

```
error C2512: 'CBox': no appropriate default constructor available
```

这意味着编译器正在为 box2 查找默认构造函数（也称为无参构造函数，因为调用时不需要参数），因为你没有为数据成员提供任何初始化值。默认构造函数是不需要提供任何参数的构造函数，它可以是构造函数定义中未指定任何参数的构造函数，也可以是所有参数均为可选的构造函数。嗯，这条语句在 Ex7_02.cpp 中完全可行，那么为什么现在不行呢？

答案是，前一个示例使用了编译器提供的默认无参构造函数，编译器之所以提供构造函数，是因为你没有提供一个。由于在本示例中，你确实提供了一个构造函数，编译器假设你已处理好一切，因此没有提供默认构造函数。所以，如果你仍想使用未初始化的 CBox 对象声明，你就必须自己包含默认构造函数的定义。默认构造函数到底长什么样？在最简单的情况下，它只是一个不接受任何参数的构造函数；它甚至不需要执行任何操作：

```
CBox()            // Default constructor
{                 // Totally devoid of statements
}
```

你可以看到这样的构造函数在起作用。

