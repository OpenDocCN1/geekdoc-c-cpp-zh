

这段经历说明，面向对象设计的一个重要方面是为类的重用提前做计划。如果我们在最初设计 Entry 时就考虑到更通用的概念，我们就会从一开始就包含这些 getter 函数。继承使得通过扩展类来重用类变得非常容易，因此我们几乎总是希望将设计泛化，以最大限度地发挥其未来重用的潜力。

现在我们可以为 ExpandedEntry 编写实现文件了。查看此文件时，请注意扩展基类以添加此新功能所需的额外代码非常少。这正是面向对象编程中使用继承的要点。

```
// ***********************************************************
// IMPLEMENTATION FILE (ExpandedEntry.cpp)
// This file gives the implementation for the ExpandedEntry ADT.
// ***********************************************************
#include "ExpandedEntry.h"
#include <string>
#include <iostream>
using namespace std;

// ***********************************************************
ExpandedEntry::ExpandedEntry()
{
}

// ***********************************************************
ExpandedEntry::ExpandedEntry(Name newName, TimeOfDay newTime) :
    Entry(newName.GetFirstName(), newName.GetMiddleName(),
        newName.GetLastName(), newTime.GetHours(),
        newTime.GetMinutes(), newTime.GetSeconds())
{
}

// ***********************************************************
RelationType ExpandedEntry::ComparedTo(ExpandedEntry otherEntry) const
{
    return (GetTime().ComparedTo(otherEntry.GetTime()));
}
```

我们将文件 ExpandedEntry.cpp 编译为目标代码文件——例如 ExpandedEntry.obj。接下来，我们编写测试驱动程序并将其编译为 test.obj。然后，开发环境通过将这两个文件与现有的 Entry.obj 文件链接来创建可执行文件。

我们终于准备好测试生成的程序了。以下是以前用于测试第 13 章中修订后的 Entry 类的同一测试驱动程序的输出：以下是测试驱动程序及其输出。

```
// DRIVER for class ExpandedEntry
// ****************************************************************
// This program tests the constructors and return functions
// ****************************************************************

#include <iostream>
#include "ExpandedEntry.h"
#include "RelationType.h"
#include <string>

using namespace std;

int main ()
{
   Name name1("Sally", "Jane", "Smith");
   TimeOfDay time1( 12, 20, 0);
   Name name2("Mary", "Beth", "Jones");
   TimeOfDay time2(10, 30, 0);
   ExpandedEntry entry1(name1, time1);
   ExpandedEntry entry2(name2, time2);
   cout << "Entry 1:  " << entry1.GetName().GetLastName() << endl
        << entry1.GetTime().GetHours()
        << ":" << entry1.GetTime().GetMinutes() << endl;
   cout << "Entry 2:  " << entry2.GetName().GetLastName() << endl
        << entry2.GetTime().GetHours()
        << ":" << entry2.GetTime().GetMinutes() << endl;

   switch(entry1.ComparedTo(entry2))
   {
      case BEFORE: cout << "entry1 comes before entry2" << endl; break;
      case SAME:   cout << "two entries are the same" << endl; break;
      case AFTER:  cout << "entry1 comes after entry2" << endl; break;
   }

   switch(entry2.ComparedTo(entry1))
   {
      case BEFORE: cout << "entry2 comes before entry1" << endl; break;
      case SAME:   cout << "two entries are the same" << endl; break;
      case AFTER:  cout << "entry2 comes after entry1" << endl; break;
   }

   switch(entry1.ComparedTo(entry1))
   {
      case BEFORE: cout << "entry1 comes before entry2" << endl; break;
      case SAME:   cout << "two entries are the same" << endl; break;
      case AFTER:  cout << "entry1 comes after entry2" << endl; break;
   }

   return 0;
}
```

## 输出：

![](img/072322c3be4443731901ac3fb2a79d1a_811_0.png)

使用继承扩展基类的显著之处在于，无需修改基类，前提是它具有必要的 getter 操作。如果这些操作已经存在于 Entry 类中，那么即使没有 Entry 的源代码，我们也可以实现 ExpandedEntry。C++ 编译器可以从基类的规格说明文件中获取所需的所有信息，而无需重新编译其实现文件。然后，链接器将派生类的目标代码与现有的基类目标代码连接起来，以生成可执行文件。

Entry ADT 的进一步变体可以以创造者从未考虑过的方式创建。通过类和继承，OOP 语言促进了代码重用。像 Entry 这样的类可以在许多不同的上下文中不加修改地使用，也可以通过继承将其适应特定的上下文。继承允许我们创建可扩展的数据抽象——派生类通常通过包含额外的私有数据或公共操作或两者兼有来扩展基类。

## 构造函数执行顺序

在讨论了继承和组合之后，我们可以完整描述构造函数执行的顺序：

- 给定类 X，如果 X 派生自基类 Y：
  1. 基类 (Y) 构造函数首先执行。
  2. 然后执行 X 的成员对象（如果有）的构造函数。
  3. 最后执行 X 构造函数的函数体。

例如，当创建 ExpandedEntry 对象时，首先调用 Entry 类的构造函数。此操作会触发对其 Name 和 TimeOfDay 成员构造函数的调用。之后，执行 Entry 构造函数的函数体，该函数为空。然后执行 ExpandedEntry 构造函数的函数体，该函数也恰好为空。

## 软件维护案例研究：扩展 TimeOfDay 以支持时区

维护任务：你被赋予修改 TimeOfDay 类的任务，使其包含美国本土的时区。你应将时区表示为私有数据，使用一个枚举类型变量来指示时区——EST 代表东部标准时间，CST 代表中部标准时间，MST 代表山地标准时间，PST 代表太平洋标准时间。

现有代码：在着手解决此任务之前，我们应至少回顾我们准备扩展的类的公共接口。正如你将看到的，继承通常使我们能够在不查看接口之外内容的情况下，为现有类添加功能。

TimeOfDay 提供两个构造函数——分别用于小时、分钟和秒的独立 getter 函数；一个观察者，返回增加一秒后的新 TimeOfDay；以及另一个观察者，允许我们比较两个 TimeOfDay 对象。

```
// Constructors
TimeOfDay();
// Post: hours, minutes, and seconds have been set to 0
TimeOfDay( int initHours, int initMinutes, int initSeconds );
// Pre: 0 <= hours < 23, 0 <= minutes <= 59, 0 <= seconds <= 59
// Post: Time is set according to the incoming parameters
```

```
// Knowledge responsibilities
TimeOfDay Increment() const;
// Post: Returns a time that is the instance plus one,
//       with 23:59:59 wrapping around to 0:0:0
int GetHours() const;
// Returns hours
int GetMinutes() const;
// Returns minutes
int GetSeconds() const;
// Returns seconds
RelationType ComparedTo( TimeOfDay otherDay ) const;
// Post: Returns BEFORE if instance comes before otherDay;
//       Returns SAME if instance and otherDay are the same;
//       Returns AFTER if instance comes after otherDay
```

讨论：在没有继承的语言中，方法是获取 TimeOfDay.cpp 实现文件中的源代码，详细分析类的实现方式，然后修改并重新编译源代码。此过程有几个缺点。如果 TimeOfDay 是系统上的现成代码，则实现的源代码可能不可用。即使可用，修改此代码也可能将错误引入先前经过调试的解决方案中。访问源代码还违反了抽象的主要优点之一：抽象的用户不需要知道其实现方式。

为 TimeOfDay 类添加此时区功能的更好方法是使用继承。让我们从 TimeOfDay 类派生一个新类，然后对其进行专门化。这个新的扩展时间类——称其为 ExtTime——继承其基类 TimeOfDay 的成员。我们需要修改

