

这完成了 CBox 类，但你仍然需要定义实现运算符的全局函数，用于将 CBox 对象的体积与数值进行比较。

## 添加全局函数

你需要创建一个 .cpp 文件，其中将包含支持对 CBox 对象进行操作的全局函数定义。该文件还需要成为项目的一部分。单击“解决方案资源管理器”选项卡以显示（当前将显示“类视图”选项卡），然后右键单击“源文件”文件夹。从上下文菜单中选择“添加 ➤ 新建项...”以显示对话框。在对话框右侧窗格中，将类别选择为“代码”，模板选择为“C++ 文件 (.cpp)”，并将文件名输入为 BoxOperators。

现在可以在编辑器窗格中输入以下代码：

```cpp
// BoxOperators.cpp
// CBox object operations that don't need to access private members
#include "Box.h"

// Function for testing if a constant is > a CBox object
bool operator>(const double& value, const CBox& aBox)
{
  return value > aBox.Volume();
}

// Function for testing if a constant is < CBox object
bool operator<(const double& value, const CBox& aBox)
{
  return value < aBox.Volume();
}

// Function for testing if CBox object is > a constant
bool operator>(const CBox& aBox, const double& value)
{
  return value < aBox;
}

// Function for testing if CBox object is < a constant
bool operator<(const CBox& aBox, const double& value)
{
  return value > aBox;
}

// Function for testing if a constant is >= a CBox object
bool operator>=(const double& value, const CBox& aBox)
{
  return value >= aBox.Volume();
}

// Function for testing if a constant is <= CBox object
bool operator<=(const double& value, const CBox& aBox)
{
  return value <= aBox.Volume();
}

// Function for testing if CBox object is >= a constant
bool operator>=(const CBox& aBox, const double& value)
{
  return value <= aBox;
}

// Function for testing if CBox object is <= a constant
bool operator<=(const CBox& aBox, const double& value)
{
  return value >= aBox;
}

// Function for testing if a constant is == CBox object
bool operator==(const double& value, const CBox& aBox)
{
  return value == aBox.Volume();
}

// Function for testing if CBox object is == a constant
bool operator==(const CBox& aBox, const double& value)
{
  return value == aBox;
}

// CBox multiply operator n*aBox
CBox operator*(int n, const CBox& aBox)
{
  return aBox * n;
}

// Operator to return the free volume in a packed CBox
double operator~(const CBox& aBox, const CBox& bBox)
{
  return aBox.Volume() - ( aBox / bBox ) * bBox.Volume();
}
```

你有一个针对 Box.h 的 #include 指令，因为这些函数引用了 CBox 类。保存文件。完成此操作后，可以选择“类视图”选项卡。“类视图”选项卡现在包含一个“全局函数和变量”文件夹，其中将包含你刚刚添加的所有函数。

本章前面你已经见过所有这些函数的定义，因此我不会再次讨论它们的实现。当你想要在另一个 .cpp 文件中使用这些函数中的任何一个时，需要确保声明了所使用的所有函数，以便编译器能够识别它们。你可以通过将一组声明放入头文件来实现这一点。再次切换回“解决方案资源管理器”窗格，右键单击“头文件”文件夹名称。从上下文菜单中选择“添加 ➤ 新建项...”以显示对话框，但这次，将类别选择为“代码”，模板选择为“头文件(.h)”，并将名称输入为 BoxOperators.h。单击“添加”按钮后，一个空头文件将被添加到项目中，你可以在编辑器窗口中添加以下代码：

```cpp
// BoxOperators.h - Declarations for global box operators
#pragma once
#include "Box.h"

bool operator<(const double& value, const CBox& aBox);
bool operator<(const CBox& aBox, const double& value);
bool operator>(const double& value, const CBox& aBox);
bool operator>(const CBox& aBox, const double& value);
bool operator==(const double& value, const CBox& aBox);
bool operator==(const CBox& aBox, const double& value);
CBox operator*(int n, const CBox& aBox);
double operator~(const CBox& aBox, const CBox& bBox);
```

#pragma once 指令可确保文件内容在生成过程中不会被包含多次。将此指令放在所有自定义头文件中非常重要，因为很容易无意中尝试多次包含同一个头文件。如果头文件被多次包含到同一个源文件中，则源文件中会出现同一内容的多个定义，导致代码无法编译。你只需要在使用这些函数的任何源文件中添加针对 BoxOperators.h 的 #include 指令即可。

现在你已准备好将这些函数与 CBox 类一起应用于盒子世界中的特定问题。

## 使用 CBox 类

假设你正在包装糖果。这些糖果个头不小，是真正的硬心糖，占据的空间为长 1.5 英寸、宽 1 英寸、高 1 英寸。你有一个标准糖果盒，尺寸为 4.5 英寸 × 7 英寸 × 2 英寸，你想知道能装多少颗糖果，以便定价。你还有一个标准纸箱，长 2 英尺 6 英寸，宽 18 英寸，深 18 英寸，你想知道它能装多少盒糖果，以及装满后浪费了多少空间。

如果标准糖果盒不是一个好的解决方案，你还想知道哪种定制糖果盒合适。你知道，长度在 3 英寸到 7 英寸之间、宽度在 3 英寸到 5 英寸之间、高度在 1 英寸到 2.5 英寸之间的盒子可以获得好价格，且每个维度可以以半英寸为步长变化。你还知道，一个盒子里至少需要有 30 颗糖果，因为这是你最大客户一次消费的最小数量。此外，糖果盒不应该有空隙，因为那些觉得自己被欺骗的客户的投诉会增加。此外，理想情况下，你希望完全装满标准纸箱，这样糖果就不会在里面晃动。你不想对此要求太严格；否则，包装可能会变得困难，因此我们可以说，如果装满的纸箱中剩余空间小于单个糖果盒的体积，则视为没有浪费空间。

借助 CBox 类，这个问题几乎变得微不足道；解决方案由以下 main() 函数表示。向项目中添加一个新的 C++ 源文件 Ex8_11.cpp，方法与之前相同：在“解决方案资源管理器”窗格中右键单击“源文件”，从上下文菜单中进行添加。然后你可以输入此处显示的代码：

![](img/285328c3dc38864544b261ce1963585c_546_0.png)

```cpp
// Ex8_11.cpp
// A sample packaging problem
#include <iostream>
#include "Box.h"
#include "BoxOperators.h"
using std::cout;
using std::endl;

int main()
{
   CBox candy(1.5, 1.0, 1.0);      // Candy definition
   CBox candyBox(7.0, 4.5, 2.0);   // Candy box definition
   CBox carton(30.0, 18.0, 18.0);  // Carton definition

   // Calculate candies per candy box
   int numCandies = candyBox/candy;

   // Calculate candy boxes per carton
   int numBoxes = carton/candyBox;

   // Calculate wasted carton space
   double space = carton%candyBox;

   cout << endl << "There are " << numCandies << " candies per candy box" << endl
        << "For the standard boxes there are " << numBoxes
        << " candy boxes per carton " << endl << "with "
        << space << " cubic inches wasted.";

   cout << endl << endl << "CUSTOM CANDY BOX ANALYSIS (No Waste)";

   // Try the whole range of custom candy boxes
   for(double length = 3.0 ; length <= 7.5 ; length += 0.5)
   {
       for(double width = 3.0 ; width <= 5.0 ; width += 0.5)
       {
           for(double height = 1.0 ; height <= 2.5 ; height += 0.5)
           {
               // Create new box each cycle
               CBox tryBox(length, width, height);

               if(carton ~ tryBox < tryBox.Volume() &&
                  tryBox % candy == 0.0 && tryBox/candy >= 30)
               cout << endl << endl
                    << "Trial Box L = " << tryBox.GetLength()
                    << " W = " << tryBox.GetWidth()
                    << " H = " << tryBox.GetHeight()
                    << endl
                    << "Trial Box contains " << tryBox / candy << " candies"
                    << " and a carton contains " << carton / tryBox
                    << " candy boxes.";
           }
       }
   }

   cout << endl;
   return 0;
}
```

### 代码片段 Ex8_11.cpp

让我们先看看程序的结构。你将其分成了多个文件，在编写 C++ 程序时这很常见。如果你查看“解决方案资源管理器”选项卡，就能看到它们，它看起来将如图 8-13 所示。

文件 Ex8_11.cpp 包含 main() 函数以及针对 BoxOperators.h 文件的 #include 指令，后者包含 BoxOperators.cpp 中函数（非类成员）的原型。它还包含针对 Box.h 中 CBox 类定义的 #include 指令。C++ 控制台程序通常分为多个文件，每个文件都属于以下三个基本类别之一：

- 1. .h 文件，包含库 #include 命令、全局常量和变量、类定义以及函数原型——换句话说，除了可执行代码之外的所有内容。它们还包含内联函数定义。当程序有多个类定义时，它们通常放在单独的 .h 文件中。

![](img/285328c3dc38864544b261ce1963585c_547_0.png)

### 图 8-13

