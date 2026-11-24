
有两种方法可以更改此数据库记录。一种是调用直接更改婴儿姓名字段值的方法。例如，我们可以按如下方式编写函数：

```
void SetBabyName( Name newName )
{
    babyName = newName;
}
```

给定名为 newBaby 的 BirthRecord 类实例，我们可以使用以下语句调用此方法：

```
newBaby.SetBabyName( someName ); // Changes the baby name field
```

这种方法称为转换器或修改器。转换器是动作责任的一个示例。拥有转换器使 BirthRecord 成为可变类。请注意，没有特殊的 C++ 语法来表示 SetBabyName 是转换器。相反，方法仅凭其所做的事情就是转换器：它更改现有对象中存储的信息。我们只能通过在方法声明中使用 const 来确保方法不是转换器。

直接将 babyName 字段设为公共并直接赋予新值，而不调用方法，难道不是更简单吗？是的，但这将破坏 BirthRecord 类的封装性。通过转换器进行更改可以保持封装性，因为它允许我们使用数据抽象和控制抽象。例如，我们以后可以增强此转换器，以检查新名称是否仅包含字母字符。

更改名称的第二种方法假设 BirthRecord 是不可变类。我们创建一个新记录，将旧记录中除名称外的所有信息复制到其中，并在此处插入新名称。例如，以下是一个构造函数，它以另一个 BirthRecord 对象作为参数，并自动执行复制：

```
BirthRecord( BirthRecord oldRecord, // Constructor
               Name newName )
{
    dateOfBirth = oldRecord.dateOfBirth;
    timeOfBirth = oldRecord.timeOfBirth;
    mothersName = oldRecord.mothersName;
    fathersName = oldRecord.fathersName;
    babyName = newName; // Change name to new name
    babyWeight = oldRecord.babyWeight;
    babyLength = oldRecord.babyLength;
    babyGender = oldRecord.babyGender;
}
```

然后我们按如下方式更新出生记录：

```
BirthRecord updatedBaby( newBaby, someName );
```

请注意，此语句不会更改旧对象，而是创建一个新对象，该对象包含来自旧对象的所需信息以及新名称。

如您所见，使用转换器更简单。对于计算机来说，调用向字段赋予新值的方法也比创建整个新对象快得多。

## 软件维护案例研究：比较两个 TimeOfDay 对象

### 维护任务：TimeOfDay 类有两个布尔函数：LessThan 和 Equal。您被要求通过添加一个布尔函数来增强此类，该函数比较两个 TimeOfDay 对象，并返回描述实例与参数之间关系的枚举类型的值。此函数的返回类型必须是 RelationType 的成员，RelationType 是一个带有三个值的枚举类型：

```
enum RelationType {BEFORE, SAME, AFTER};
```

如果应用该函数的对象在参数对象之前，则函数返回 BEFORE。如果实例对象在参数对象之后，则函数返回 AFTER。否则，函数返回 SAME。

您可能会疑惑，为什么枚举类型没有 EARLIER、SAME 和 LATER 值，这些值在处理时间时更有意义。但我们设计 RelationType 是为了使其在比较几乎任何事物（从金额到名称再到日期）时都有意义——这是抽象再次发挥作用的另一个例子，尤其是在服务于复用性方面。

这看起来很简单。以下算法应该可行：

```
ComparedTo(in otherTime)
Return value: RelationType

IF (timeLessThan(otherTime))
   Return BEFORE
ELSE IF (otherTime.LessThan(time))
   Return AFTER
ELSE
   Return SAME
```

这当然可行，但 TimeOfDay 类似乎仍在开发中，那么为什么不删除 LessThan 和 Equal 函数，而只保留 ComparedTo 函数呢？您与提出增强请求的人确认后，她说这从一开始就是她的计划。

现在必须重写该算法，使其不依赖于 LessThan。首先，我们比较小时与另一个时间中的小时是大于还是小于。如果都不是，则说明相等，并继续对分钟重复比较。如果分钟相等，则测试秒。在每个阶段，我们要么返回 BEFORE 或 AFTER，要么进入下一阶段，直到比较到秒。然后，如果秒也相等，我们返回 SAME。

```
ComparedTo(in otherTime)
Return value: RelationType

IF (hours < otherTime.hours)
   Return BEFORE
ELSE IF (hours > otherTime.hours)
   Return AFTER
ELSE IF (minutes < otherTime.minutes)
   Return BEFORE
ELSE IF (minutes > otherTime.minutes)
    Return AFTER
ELSE IF (seconds < otherTime.seconds)
    Return BEFORE
ELSE IF (seconds > otherTime.seconds)
    Return AFTER
ELSE
    Return SAME
```

如果 RelationType 将与其他类一起使用，则其声明应放入头文件中并包含在 TimeOfDay 类中。以下是修订后的类以及创建和操作新版本的客户端类。

```
File RelationType.h
enum RelationType { BEFORE, SAME, AFTER};
```

以下是修订后的 TimeOfDay.h 规范文件：

```
//////////////////////////////////////////////////////////
// SPECIFICATION FILE (TimeOfDay.h)                     //
// This file gives the specification of a TimeOfDay abstract data
// type as revised to show object-oriented features and a
// comparison function.                                   //
//////////////////////////////////////////////////////////
#include "RelationType.h"
class TimeOfDay
{
public:
// Constructors
TimeOfDay();
// Post: hours, minutes, and seconds have been set to 0
TimeOfDay(int initHours, int initMinutes, int initSeconds);
// Pre: 0 <= hours < 23, 0 <= minutes <= 59, 0 <= seconds <= 59
// Post: Time is set according to the incoming parameters
// Knowledge responsibilities
TimeOfDay Increment() const;
// Post: Returns a time that is the instance plus one.
// 23:59:59 wrapping around to 0:0:0
int GetHours() const;
// Returns hours
int GetMinutes() const;
// Returns minutes
int GetSeconds() const;
// Returns seconds
// Relation responsibilities
RelationType ComparedTo(TimeOfDay otherDay);
// Post: Returns BEFORE if instance comes before otherDay;
// Returns SAME if instance and otherDay are the same;
// Returns AFTER if instance comes after otherDay
private:
    int hours;
    int minutes;
    int seconds;
};
```

以下是修订后的 TimeOfDay.cpp 实现文件：

```
///////////////////////////////////////////////////////////////////////
// IMPLEMENTATION FILE (TimeOfDay.cpp)
// This file implements the TimeOfDay member functions as revised.
///////////////////////////////////////////////////////////////////////
#include "TimeOfDay.h"
#include <iostream>

using namespace std;

TimeOfDay::TimeOfDay()
{
    hours = 0;
    minutes = 0;
    seconds = 0;
}

///////////////////////////////////////////////////////////////////////

TimeOfDay::TimeOfDay( int initHours, int initMinutes,
    int initSeconds)
{
    hours = initHours;
    minutes = initMinutes;
    seconds = initSeconds;
}

///////////////////////////////////////////////////////////////////////

TimeOfDay TimeOfDay::Increment() const
{
    // Create a duplicate of instance and increment duplicate
    TimeOfDay result(hours, minutes, seconds);
    result.seconds = result.seconds++; // Increment seconds
    if ( result.seconds > 59 ) // Adjust if seconds carry
    {
        result.seconds = 0;
        result.minutes = result.minutes++; // Adjust if minutes carry
        if ( result.minutes > 59 )
        {
            result.minutes = 0;
            result.hours = result.hours++;
        }
    }
    if ( result.hours > 23 ) // Adjust if hours carry
       result.hours = 0;
    }
    return result;
}
////////////////////////////////////////////////////////////////
int TimeOfDay::GetHours() const
{ // return hours; }
////////////////////////////////////////////////////////////////
int TimeOfDay::GetMinutes() const
{ // return minutes; }
////////////////////////////////////////////////////////////////
int TimeOfDay::GetSeconds() const
{ // return seconds; }
////////////////////////////////////////////////////////////////
RelationType TimeOfDay::ComparedTo( TimeOfDay otherTime )
{
   if ( hours < otherTime.hours )
      return BEFORE;
   else if ( hours > otherTime.hours )
      return AFTER;
   else if ( minutes < otherTime.minutes )
      return BEFORE;
   else if ( minutes > otherTime.minutes )
      return AFTER;
   else if ( seconds < otherTime.seconds )
      return BEFORE;
   else if ( seconds > otherTime.seconds )
      return AFTER;
   else
      return SAME;
}
```

以下是一个驱动程序，用于演示新 TimeOfDay 类的用法：

```
////////////////////////////////////////////////////////////////
// This program creates two time objects and manipulates them using
// get functions and a comparison function.
////////////////////////////////////////////////////////////////
#include <iostream>
#include "TimeOfDay.h" // For TimeOfDay class
```
