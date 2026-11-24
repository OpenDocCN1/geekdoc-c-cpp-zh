

```cpp
// *****************************************************
// DRIVER for class Entry
// This program tests the constructors and return functions
// *****************************************************

#include <iostream>
#include "Entry.h"
#include <string>
using namespace std;

int main ()
{
    Entry entry1("Sally", "Jane", "Smith", 12, 20, 0);
    Entry entry2("Mary", "Beth", "Jones", 10, 30, 0);

    cout << "Entry 1: " << entry1.GetNameStr() << " "
         << entry1.GetTimeStr() << endl;
    cout << "Entry 2: " << entry2.GetNameStr() << " "
         << entry2.GetTimeStr() << endl;

    return 0;
}
```

当我们尝试运行这个简单程序时，会出现以下错误：

# error: multiple definition of 'enum RelationType'

怎么会这样呢？RelationType.h 文件只有一份，但它同时被 TimeOfDay 和 Name 包含。因此，预处理器认为 RelationType 被定义了多次。这种情况经常发生，所以我们必须告诉预处理器仅在 RelationType.h 未被包含过时才包含它。解决这个问题的广泛使用的方法是编写

```
#ifndef RELATION
#define RELATION
enum RelationType {BEFORE, SAME, AFTER};
#endif
```

以 # 开头的行是预处理器指令。RELATION（或您希望使用的任何标识符）是预处理器标识符，而不是 C++ 程序标识符。实际上，这些指令的意思是：如果预处理器标识符 RELATION 尚未定义，那么

- 1. 将 RELATION 定义为预处理器已知的标识符，并且
- 2. 允许 enum RelationType 的声明传递给编译器。

如果随后遇到 #include "RelationType.h"，则测试 #ifndef RELATION 将失败。该声明不会第二次传递给编译器。

多重定义错误现已解决，但还有另一个错误：

```
Error : illegal operand
Entry.cpp line 33
return "" + time.GetHours() + ":" + time.GetMinutes();
```

这条语句可能有什么问题？我们只是用一个字符串、一个整数值、一个冒号和另一个整数值创建了一个字符串。自第 2 章以来，我们一直使用连接来构建字符串。数字会为输出转换为字符串。这条语句有什么不同？C++ 系统会自动将整数转换为字符串以供输出，但除了输出之外，没有任何地方将整数转换为字符串的类型转换。

要创建包含整数的字符串，我们可以将其写入文件，然后再作为字符串读回。这种方法可行，但极其耗时（磁盘访问比内存访问慢上百万倍）。幸运的是，C++ 语言的设计者意识到有时将整数转换为字符串很有用。因此，他们创建了一个名为 stringstream 的类，允许我们将值写入字符串，就像将它们写入文件一样。由于数据并未实际发送到文件，而是保留在内存中，因此转换速度很快。

我们声明一个 ostringstream 类的对象，并使用插入运算符 (<<) 将整数发送到该对象。要将它们作为字符串取回，我们使用 ostringstream 类的 str 成员函数。以下是使用 ostringstream 类对象的 GetTimeStr 的修正版本，随后是输出

```
#include <sstream> // ostrstream
string Entry::TimeStr() const
// This function makes use of class sstream to create and return
// a string containing numeric values
{
string outStr;
ostringstream tempOut; // Declare an ostrstream

if (time.GetHours() < 10)
tempOut << '0';
tempOut << time.GetHours() << ":";
if (time.GetMinutes() < 10)
tempOut << '0';
tempOut << time.GetMinutes() << ":";
if (time.GetSeconds() < 10)
tempOut << '0';
tempOut << time.GetSeconds();
outStr = tempOut.str();
return outStr;
}
```

一旦插入此函数，驱动程序将生成以下输出：

![](img/bd41361c8cd4e736eeb035c1237fbe0f_864_0.png)

## QUICK CHECK

![](img/bd41361c8cd4e736eeb035c1237fbe0f_865_0.png)

- 1. 12.7.1 什么是组合？（第 639 页）
- 2. 12.7.2 C++ 是否需要特殊的语言表示法来表示组合？（第 639 页）
- 3. 12.7.3 要构建在另一个类中声明且依赖于该类构造函数提供的信息的对象，我们必须使用什么？（第 641 页）
- 4. 12.7.4 使用哪些预处理器指令来避免多重包含？（第 642 页）

## 12.8 UML 图

仅通过查看书面文档，可能很难理解应用程序的运行方式。当许多类相互作用时，跟踪它们的关系需要构建一幅心理图像。不久之后，我们开始绘制图表以理清一切。也许我们使用方框来表示类，使用它们之间的线条来表示协作（类调用其他类中的方法）。在方框内，我们记下关于类的注释。然后我们开始使用实线和虚线来表示不同类型的协作。最终，我们得到一张捕获应用程序所有重要结构信息的图表。问题是，没有人知道我们的图表是什么意思！如果程序员使用一组通用的符号，那么他们就可以阅读彼此的图表。

统一建模语言（UML）正是这样一组符号的集合。它专门用于面向对象应用程序的图表绘制。尽管名称中包含“语言”一词，但 UML 不是编程语言；它只是一组图形符号。它之所以统一，是因为它由开发之前使用的三组不同符号的组合而成。这些早期的约定各有优势和劣势，因此创建 UML 是为了提供一套包含所有最佳特性的单一符号集。

UML 符号分为不同用途的子集。有用于记录编程几乎各个方面的 UML 图，从分析问题到将代码部署到客户计算机上。你可以参加一整门关于绘制 UML 图的课程！

我们先从最简单的图表形式开始：类图。

### 绘制类

在 UML 中，类由一个分为三个部分的方框表示。顶部保存类名，中间列出其属性（类的数据成员），底部列出职责（方法）。以下是 **TimeOfDay** 类的 UML 图：

![](img/bd41361c8cd4e736eeb035c1237fbe0f_866_0.png)

如您所见，图表在中间部分列出了属性及其类型。每个属性前的减号是 **private** 的简写。UML 使用 + 表示 **public**。您可以看到，**TimeOfDay** 的所有职责都列在底部部分，显示返回值方法的参数和返回类型。您还可以通过加号看到，**TimeOfDay** 的所有函数都是 **public**。

### 绘制类的组合

当一个类包含另一个类的实例时，例如 **Entry** 类中包含的 **Name** 类字段，我们在包含类旁边的线条末端绘制一个实心菱形。（我们只是将构造函数作为示例职责显示——在正确的 UML 图中，所有职责都将

![](img/bd41361c8cd4e736eeb035c1237fbe0f_867_0.png)

这就是 UML 记录组合的方式。带有实心菱形的类由（其中包括）箭头另一端的类的实例组成。请注意，实例的名称（**name**）在箭头旁边指示。

### QUICK CHECK

![](img/bd41361c8cd4e736eeb035c1237fbe0f_867_1.png)

- 12.8.1 UML 用于什么？（第 644 页）
- 12.8.2 在 UML 图中，使用哪些符号表示公共数据和私有数据？（第 644 页）

## 问题解决案例研究

### 创建 Name 对象数组

**问题**：作为预约簿的初步版本，您决定创建一个按关联小时组织的 24 小时姓名列表。您有一个需要转换为这种形式然后打印的条目数据文件。

**输入**：可用于创建 **Entry** 对象的值文件。

**输出**：按小时排序的一天中的小时和关联姓名。

**讨论**：我们可以读取条目对象的数据，获取与该对象关联的小时，并将其用作数组的索引。**图 12.11** 描述了这种结构。

