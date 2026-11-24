

但是，如果你正在设计一个可能在其他场景中使用的类，那么最好将其设计得更通用一些。

请记住，尽管 C++ 的类构造提供了支持封装的机制，但程序员需要以能够实现实际封装的方式使用这一功能。没有关键字或构造可以将类标记为封装。相反，程序员必须以一种将其他代码挡在类之外的方式来划定类的边界。

我们可以划定两种类型的边界：物理边界和视觉边界。我们可以通过将类成员声明为 private 来从物理上阻止用户访问类中的成员，并可以通过适当使用头文件和实现文件，使类的实现对用户不可见。

## 可变性

不可变对象在实例化后不能被更改；可变对象至少具有一个函数（方法），允许客户端更改对象中数据成员的值。虽然许多对象可以是不可变的，但其他对象则需要客户端在实例化后更改对象内部内容的能力。可变性是对象接口的一个关键区分特征。虽然不可变对象天然是封装的，因为它们不受更改影响，但我们必须特别注意，确保可变对象保持封装。

> 可变性 客户端在对象创建后更改对象状态（数据成员）值的能力。

我们的 TimeOfDay 类是不可变的，因为我们没有定义允许客户端更改其任何值的函数。如果 Increment 函数实际更改了它作用的实例，那么该类本应是可变的。

让我们来看一个可变对象的示例。假设我们正在为医院创建一个出生记录数据库。出生记录是一个包含以下信息的对象：

## 出生记录

- 出生日期
- 出生时间
- 母亲姓名
- 父亲姓名
- 婴儿姓名
- 婴儿体重
- 婴儿身长
- 婴儿性别

护士在婴儿出生后不久将所有这些信息输入数据库。在某些情况下，父母可能还没有为婴儿选定名字。为了不让护士等待父母做出决定，数据库允许输入所有其他信息，并为婴儿姓名创建一个空字符串的 Birth Record 对象。之后，当名字选定时，护士会在数据库中更改姓名。

更改此数据库记录有两种方法。一种是调用直接更改婴儿姓名字段值的方法。例如，我们可以这样编写函数：

```
void SetBabyName (Name newName)
{
    babiesName = newName;
}
```

给定一个名为 newBaby 的 BirthRecord 类实例，我们可以用以下语句调用此方法：

```
newBaby.SetBabyName(someName); // Changes the baby name field
```

这样的方法称为转换器（transformer）或变换器（mutator）。转换器是动作责任的一个示例。拥有转换器使 BirthRecord 成为一个可变类。请注意，没有特殊的 C++ 语法来表示 SetBabyName 是一个转换器。相反，一个方法仅仅因为其所做的事情而成为转换器：它更改现有对象中存储的信息。我们只能通过在方法标题中使用 const 来确保一个方法 _不是_ 转换器。

直接将 babiesName 字段设为 public 并直接赋予新值，而不调用方法，难道不是更简单吗？是的，但这会破坏 BirthRecord 类的封装性。通过转换器进行更改可以保持封装性，因为它允许我们使用数据抽象和控制抽象。例如，我们以后可以增强此转换器，以检查新姓名是否仅包含字母字符。

更改姓名的第二种方法假设 BirthRecord 是一个不可变类。我们创建一个新记录，将旧记录中除姓名外的所有信息复制到其中，并在此处插入新姓名。例如，以下是一个以另一个 BirthRecord 对象作为参数并自动执行复制的构造函数：

```
BirthRecord (BirthRecord oldRecord, // Constructor
    Name newName)
{
    dateOfBirth = oldRecord.dateOfBirth;
    timeOfBirth = oldRecord.timeOfBirth;
    mothersName = oldRecord.mothersName;
    fathersName = oldRecord.fathersName;
    babiesName = newName; // Change name to new name
    babiesWeight = oldRecord.babiesWeight;
    babiesLength = oldRecord.babiesLength;
    babiesGender = oldRecord.babiesGender;
}
```

然后我们可以按以下方式更新出生记录：

```
BirthRecord updatedBaby(newBaby, someName);
```

请注意，此语句不会更改旧对象，而是创建一个新对象，包含旧对象所需的信息以及新姓名。

如你所见，使用转换器更简单。对于计算机来说，调用一个为字段赋予新值的方法，比创建一个全新对象要快得多。

## 软件维护案例研究：比较两个 TimeOfDay 对象

维护任务：TimeOfDay 类有两个布尔函数：LessThan 和 Equal。要求你通过添加一个布尔函数来增强此类，该函数比较两个 TimeOfDay 对象，并返回一个枚举类型的值，用于描述实例与参数之间的关系。该函数的返回类型必须是 RelationType 的成员，RelationType 是一个具有三个值的枚举类型：

```
enum RelationType {BEFORE, SAME, AFTER};
```

如果作用该函数的对象位于参数对象之前，则函数返回 BEFORE。如果实例对象位于参数对象之后，则函数返回 AFTER。否则，函数返回 SAME。

你可能会好奇，为什么枚举类型没有 EARLIER、SAME 和 LATER 这些值，这些值在处理时间时更合理。但我们设计 RelationType 是为了使其在比较几乎任何事物（从金额到姓名再到日期）时都有意义——这是抽象再次发挥作用的另一个例子，尤其是在服务于复用方面。

这看起来很简单。以下算法应该可行：

```
ComparedTo(In: otherTime)
Return value: RelationType

IF (timeLessThan(otherTime))
    Return BEFORE
ELSE IF (otherTime.LessThan(time))
    Return AFTER
ELSE
    Return SAME
```

这当然可行，但 TimeOfDay 类似乎仍在开发中，那么为什么不删除 LessThan 和 Equal 函数，而只保留 ComparedTo 函数呢？你向提出增强请求的人确认后，她说这从一开始就是她的计划。

现在必须重写该算法，使其不依赖于 LessThan。首先，我们比较小时，看其是大于还是小于另一个时间中的小时。如果都不是，则说明相等，并继续对分钟重复比较。如果分钟相等，则测试秒。在每个阶段，我们要么返回 BEFORE 或 AFTER，要么进入下一阶段，直到比较到秒。然后，如果秒也相等，我们返回 SAME。

```
ComparedTo(In: otherTime)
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

如果 RelationType 将与其他类一起使用，则其声明应放入头文件中，并在 TimeOfDay 类中包含。以下是修订后的类以及一个创建和操作新版本的客户端类。

```
File RelationType.h:
enum RelationType {BEFORE, SAME, AFTER};
```

以下是修订后的 TimeOfDay.h 规范文件：

```
//********************************************************
// SPECIFICATION FILE (TimeOfDay.h)
// This file gives the specification of a TimeOfDay abstract data
// type as revised to show object-oriented features and a
// comparison function.
//********************************************************
#include "RelationType.h"
class TimeOfDay
{
   public:
   // Constructors
   TimeOfDay();
   // Post: hours, minutes, and seconds have been set to 0
   TimeOfDay(int initHours, int initMinutes, int initSeconds);
   // Pre:  0 <= hours < 23, 0 <= minutes < 59, 0 <= seconds <= 59
   // Post: Time is set according to the incoming parameters

   // Knowledge responsibilities
   TimeOfDay Increment() const;
   // Post: Returns a time that is the instance plus one.
   //       23:59:59 wrapping around to 0:0:0
   int GetHours() const;
   // Returns hours
   int GetMins() const;
   // Returns minutes
   int GetSeconds() const;
   // Returns seconds
   RelationType ComparedTo(TimeOfDay otherDay);
   // Post: Returns BEFORE if instance comes before otherDay;
   //       Returns SAME if instance and otherDay are the same;
   //       Returns AFTER if instance comes after otherDay
```

