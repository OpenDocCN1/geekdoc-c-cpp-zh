

讨论：在没有继承的语言中，做法是获取 TimeOfDay.cpp 实现文件中的源代码，详细分析类的实现方式，然后修改并重新编译源代码。此过程有几个缺点。如果 TimeOfDay 是系统上的现成类，其实现的源代码可能不可用。即使可用，修改此代码也可能将错误引入先前经过调试的解决方案。访问源代码也违反了抽象的一项主要优点：抽象的用户不需要知道其实现方式。

为 TimeOfDay 类添加时区功能的更好方法是使用继承。让我们从 TimeOfDay 类派生一个新类，然后对其进行专门化。新的扩展时间类——称其为 ExtTime——继承其基类 TimeOfDay 的成员。我们需要修改类构造函数以容纳时区值。Increment 函数（返回加一秒后的时间）不需要更改，但比较函数确实需要更改，因为涉及时区。

以下是 ExtTime 的规范：

```
enum ZoneType {PST, MST, CST, EST};
class ExtTime : public TimeOfDay
{
public:
    // Constructors
    ExtTime(int newHours, int newMinutes, int newSeconds,
            ZoneType newZone);
    ExtTime();     // setting time to 0:0:0 EST

    // Knowledge responsibilities
    ZoneType GetZone() const;
    // Returns the time zone
    RelationType ComparedTo(ExtTime otherTime) const;
    // Post: Returns
    // BEFORE if instance is earlier than otherTime;
    // SAME if they are identical;
    // AFTER if instance is later than otherTime

private:
    ZoneType zone;
};
```

注意此规范中包含的函数和数据成员很少。必须提供两个新构造函数，因为新类的名称与其基类的名称不同。ExtTime 的私有部分声明了一个新的私有成员：zone。因此，ExtTime 的私有成员为 hours、minutes、seconds（均继承自基类 TimeOfDay）和 zone。

TimeOfDay 的所有 getter 均已继承，但我们必须为 zone 成员添加一个新的 getter 函数。ExtTime 还继承了 Increment 操作。因为考虑时区的比较与原始比较具有不同的语义含义，我们提供一个新的 ComparedTo 函数来覆盖基类中的版本。图 15.6 展示了 ExtTime 和 TimeOfDay 类之间的关系。

实现 ExtTime 的构造函数很容易，因为 TimeOfDay 的构造函数处理了大部分工作。我们只需初始化 zone 成员。zone 的 getter 也很简单：它仅返回变量的值。

实现中唯一棘手的地方是 ExtTime 的 ComparedTo 函数。如果两个时区相同，则可以像以前一样比较时间。但是，如果时区不同，则必须调整其中一个时间以便与另一个可比较。是调整实例还是参数并不重要。不重要。让我们调整实例的副本到与参数相同的时区，并使用 TimeOfDay 的 ComparedTo 函数来比较调整后的副本和参数。

我们可以利用时区的数值来简单计算两个时区之间的小时差，然后将此值添加到实例的小时中。取模运算符提供了一种高效的方法，以确保当新的小时值为 24 或更大时，它会被重新调整到 0 到 23 的适当范围内。

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1044_0.png)

## 图 15.6 ExtTime 类的类接口图

**ComparedTo (输入: otherTime)**
函数值：RelationType

```
Set difference to otherTime.zone minus zone
Set newHours to (GetHours() + difference) modulo 24
Create copy, a normalized TimeOfDay object initialized using
newHours
RETURN copy.ComparedTo(otherTime)
```

将此算法转换为 C++，我们得到以下实现文件：

```
// ************************************************************************
// IMPLEMENTATION FILE for ExtTime, a derived
// class from TimeOfDay with a time zone.
// ************************************************************************
#include "ExtTime.h"
#include <RelationType.h>
#include <iostream>
using namespace std;

ExtTime::ExtTime(int newHours, int newMinutes, int newSeconds,
                 ZoneType newZone)
  : TimeOfDay(newHours, newMinutes, newSeconds)
{
  zone = newZone;
}

// ************************************************************************

ExtTime::ExtTime()
{ zone = PST; }

// ************************************************************************

ZoneType ExtTime::GetZone() const
{ return zone; }

// ************************************************************************

RelationType ExtTime::ComparedTo(ExtTime otherTime) const
{
  // A copy of the instance is converted to the same
  // zone as otherTime; TimeOfDay's ComparedTo is
  // then used to compare the copy and the parameter

  int difference = int(otherTime.zone) - int(zone);
  int newHours = (GetHours() + difference) % 24;
  TimeOfDay copy(newHours, GetMinutes(), GetSeconds());
  return copy.ComparedTo(otherTime);
}
```

## 测试：以下是测试驱动程序和输出：

```
// Test driver for class ExtTime that inherits from TimeOfDay.
//
#include <iostream>
#include "ExtTime.h"       // For ExtTime class
#include "RelationType.h"

using namespace std;
string TZString(ExtTime time);
// Returns a string representing the time zone
void Compare(ExtTime time1, ExtTime time2);
// Prints the result of comparison of time1 and time2

int main()
{
    ExtTime time1(5, 30, 0, EST); // Parameterized constructor used
    ExtTime time2; // Create a time of 0:00:00 PST

    Compare(time1, time2);
    time2 = time1;
    Compare(time1, time2);
    ExtTime time3(5, 15, 0, CST);
    Compare(time3, time1);
    Compare(time3, time1);
    ExtTime time4(3, 5, 0, MST);
    Compare(time1, time4);
    Compare(time4, time1);
    ExtTime time5(3, 30, 0, PST);
    Compare(time5, time1);
    Compare(time5, time1);
}

string TZString(ExtTime time)
{
    switch (time.GetZone())
    {
    case PST : return "PST";
    case MST : return "MST";
    case CST : return "CST";
    case EST : return "EST";
    }
}

void Compare(ExtTime time1, ExtTime time2)
{
    cout << "Time1: " << time1.GetHours() << ":" << time1.GetMinutes() << ":" << TZString(time1) << endl;
    cout << "Time2: " << time2.GetHours() << ":" << time2.GetMinutes() << ":" << TZString(time2) << endl;
    switch (time1.ComparedTo(time2))
    {
    case BEFORE : cout << "Time1 comes before time2"
                     << endl; break;
    case SAME   : cout << "Time1 is the same as time2"
                     << endl; break;
    case AFTER  : cout << "Time1 comes after time2"
                     << endl; break;
    }
}
```

输出：

```
Time1: 5:30 EST
Time2: 0:0 PST
Time1 comes after time2
Time1: 5:30 EST
Time2: 5:30 EST
Time1 is the same as time2
Time1: 5:30 EST
Time2: 5:15 CST
Time1 comes after time2
Time1: 5:15 CST
Time2: 5:30 EST
Time1 comes before time2
Time1: 5:30 EST
Time2: 3:5 MST
Time1 comes after time2
Time1: 3:5 MST
Time2: 5:30 EST
Time1 comes before time2
Time1: 5:30 EST
Time2: 5:30 PST
Time1 comes after time2
Time1: 3:30 PST
Time2: 5:30 EST
Time1 comes before time2
```

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1048_0.png)

## 快速检查

- 15.2.1 假设你有一个名为 **Phone** 的类，并希望扩展它以支持国家代码，将新类命名为 **InternationalPhone**。你会如何为新子类编写类标题？（第 777 页）

- 15.2.2 假设在问题 15.2.1 中，你希望将 **InternationalPhone** 创建为一个包含 **Phone** 实例的独立类，而不是将其作为 **Phone** 的子类。描述你将如何完成此任务。（第 774 页）

