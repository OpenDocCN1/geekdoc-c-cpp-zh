

```
private:
   int hours;
   int minutes;
   int seconds;
};
```

这里是修订后的 TimeOfDay.cpp 实现文件：

```
// IMPLEMENTATION FILE (TimeOfDay.cpp)
// This file implements the TimeOfDay member functions as revised.
//*******************************************************************
#include "TimeOfDay.h"
#include <iostream>

using namespace std;

TimeOfDay::TimeOfDay()
{
   hours = 0;
   minutes = 0;
   seconds = 0;
}

//*******************************************************************
TimeOfDay::TimeOfDay( int initHours, int initMinutes,
                      int initSeconds )
{
   hours = initHours;
   minutes = initMinutes;
   seconds = initSeconds;
}

//*******************************************************************
TimeOfDay TimeOfDay::Increment() const
{
   // Create a duplicate of instance and increment duplicate
   TimeOfDay result( hours, minutes, seconds );
   result.seconds = result.seconds++; // Increment seconds
   if ( result.seconds > 59 )
      // Adjust if seconds carry
   {
      result.seconds = 0;
      result.minutes = result.minutes++; // Adjust if minutes carry
      if ( result.minutes > 59 )
      {
         result.minutes = 0;
         result.hours = result.hours++;
      }
   }
```

## 软件维护案例研究：比较两个 TimeOfDay 对象

```
   if (result.hours > 23) // Adjust if hours carry
      result.hours = 0;
   }
   return result;
}
////////////////////////////////////////
int TimeOfDay::GetHours() const
{ return hours; }
////////////////////////////////////////
int TimeOfDay::GetMinutes() const
{ return minutes; }
////////////////////////////////////////
int TimeOfDay::GetSeconds() const
{ return seconds; }
////////////////////////////////////////
RelationType TimeOfDay::ComparedTo(TimeOfDay otherTime)
{
    if (hours < otherTime.hours)
        return BEFORE;
    else if (hours > otherTime.hours)
        return AFTER;
    else if (minutes < otherTime.minutes)
        return BEFORE;
    else if (minutes > otherTime.minutes)
        return AFTER;
    else if (seconds < otherTime.seconds)
        return BEFORE;
    else if (seconds > otherTime.seconds)
        return AFTER;
    else
        return SAME;
}
```

这里是一个驱动程序，用于演示新 TimeOfDay 类的使用：

```
// This program creates two time objects and manipulates them using
// get functions and a comparison function.
////////////////////////////////////////
#include <iostream>
#include "TimeOfDay.h" // For TimeOfDay class
```

## 软件维护案例研究：比较两个 TimeOfDay 对象

```
using namespace std;

int main()
{
   TimeOfDay time1( 5, 30, 0 );
   TimeOfDay time2;

   cout << "time1: " << time1.GetHours() << ":"
      << time1.GetMinutes() << ":"
      << time1.GetSeconds() << endl;

   cout << "time2: " << time2.GetHours() << ":"
      << time2.GetMinutes() << ":"
      << time2.GetSeconds() << endl;

   switch ( time1.ComparedTo( time2 ) )
   {
      case BEFORE : cout << "first time comes before second time"
         << endl;
      break;

      case SAME : cout << "times are the same" << endl;
      break;

      case AFTER : cout << "second time comes before first time"
         << endl;
      break;
   }

   switch ( time2.ComparedTo( time1 ) )
   {
      case BEFORE : cout << "first time comes before second time"
         << endl;
      break;

      case SAME : cout << "times are the same" << endl;
      break;

      case AFTER : cout << "second time comes before first time"
         << endl;
      break;
   }

   switch ( time1.ComparedTo( time1 ) )
   {
      case BEFORE : cout << "first time comes before second time"
         << endl;
      break;

      case SAME : cout << "times are the same" << endl;
      break;

      case AFTER : cout << "second time comes before first time"
         << endl;
      break;
   }

   return 0;
}
```

最后，输出如下：
time1: 5:30:0
time2: 5:00:0
second time comes before first time
first time comes before second time
times are the same

- 12.5.1 什么是设计规格说明？（第 645 页）
- 12.5.2 改变对象状态的方法称为什么？（第 652 页）
- 12.5.3 如何判断一个类是否不可变？（第 651–652 页）

## 12.6 名称 ADT

我们已介绍 ADT TimeOfDay 并将其实现为 C++ 类。它位于一个文件中，可供任何需要 TimeOfDay 对象的程序使用。现在让我们看看另一个未来将有用的 ADT：名称 ADT。

在第 4 章中，我们以不同格式显示了姓名。在第 9 章中，健康档案程序使用了姓名。将姓名添加到 BMI 和抵押贷款程序中也是合理的。姓名通常是必需的信息。让我们停止这种重复劳动，一劳永逸地完成工作——让我们编写代码，将姓名作为抽象数据类型来支持。

我们需要使域和操作足够通用，以便可用于任何跟踪姓名的程序。ADT 的非正式规格说明如下：

- 类型
- 名称
- 域
- 每个 Name 都是以名、中间名和姓形式的姓名。
- 操作
- 构造 Name 实例
- 检查名
- 检查中间名
- 检查姓
- 检查中间名首字母
- 比较两个名称，判断“在前”、“相同”和“在后”

请注意，没有以特定格式输出姓名的操作。因为我们允许用户检查姓名的各个部分，用户可以根据自己的目的组合这些部分。

我们分两阶段创建 Name ADT：首先是规格说明，然后是实现。第一阶段的结果是一个包含 Name 类声明的 C++ 规格说明（.h）文件。该文件还必须为用户描述每个 ADT 操作的精确语义。第二阶段——实现——要求我们（1）为名称选择具体的数据表示，以及（2）将每个操作实现为 C++ 函数定义。结果是一个 C++ 实现文件。

### ADT 的规格说明

我们 ADT 的域是由名、中间名和姓组成的所有姓名的集合。要将 Name ADT 表示为程序代码，我们使用一个名为 Name 的 C++ 类。ADT 操作成为类的公共成员函数。现在让我们更仔细地指定这些操作。

### 构造 Name 实例

我们使用 C++ 默认构造函数来创建 Name ADT 的实例。TimeOfDay 的默认构造函数将小时、秒和分钟设置为零。对于 Name 类，空白将是其逻辑等价物。

参数化构造函数必须为此操作提供三个参数：名、中间名和姓。虽然我们尚未确定名称的具体数据表示，但必须决定客户端应为这些参数使用哪种数据类型。合理的选择是让每个值由字符串表示。但是，如果我们想在构造后更改名称怎么办？让我们不允许用户这样做；也就是说，让我们将 Name 设为不可变类。

### 检查名称的名、中间名和姓

这三个操作都是观察者操作。它们（尽管是间接地）让客户端访问私有数据。在 Name 类中，我们将这些操作表示为带有以下原型的值返回成员函数：

```
string GetFirstName();
string GetMiddleName();
string GetLastName();
```

### 检查中间名首字母

此操作要求提取并返回中间名的首字母。在第 4 章中，我们将中间名首字母作为单字符字符串访问。这里应该将其作为字符串返回，还是作为 char 变量返回？只要我们在代码和文档中保持一致，这真的无关紧要。让我们将此函数设为 char 函数，仅为了求个变化。

### 比较两个名称

此操作比较两个名称，并确定第一个名称是排在第二个之前、两个名称相同，还是第一个名称排在第二个之后。为了指示比较结果，我们使用 TimeOfDay 类中使用的枚举类型：

```
enum RelationType {BEFORE, SAME, AFTER};
```

然后我们可以将比较操作编码为返回 RelationType 类型值的类成员函数。以下是函数原型：

```
RelationType ComparedTo(Name otherName) const;
```

