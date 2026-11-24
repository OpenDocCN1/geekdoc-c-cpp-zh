

在单个场景中的卡片。这个特定场景是从在场景头脑风暴会议中开发的列表中选出的。以下是我们预约日历示例的初始场景列表：当用户

- 想要更改日期？
- 想要更改姓名？
- 想要更改地址？
- 决定不做任何更改？
- 想要更改多个字段？
- 想要更改字段的仅一部分（例如月份）？

我们逐一走查每个场景，根据需要向 CRC 卡片添加职责和协作，并在发现需要时（例如当我们识别出未预料的错误情况时）可能扩展场景列表，或者确定我们不会让用户执行该操作。当我们能设想的每个场景都似乎与现有的类、职责和协作可行时，设计就完成了。

**属性及其内部表示：** 因为我们的库中已经使用了类和子程序——Name、Time、Entry、ifstream 和 ofstream——只有 Date 类需要确定其内部表示。然而，在这样做之前，我们应该确定 ADT Date 的职责。

我们的问题陈述除了我们需要一个 Date 类之外，没有提供任何关于 Date 类的信息。我们的 ADT Date 需要执行哪些操作？当然，我们需要一个默认构造函数和一个带参数的构造函数，该构造函数以月、日和年作为参数。我们还应该具有观察者操作，让我们可以观察月、日和年的值。最后，我们应该有一个操作，让我们可以比较两个日期。

### 类型

### 日期

### 领域

每个 **Date** 值都是公元1582年之后的一个单一日期，形式为月、日和年。

### 操作

- 构造一个新的 **Date** 实例。
- 使用给定的月、日和年构造一个新的 **Date** 实例。
- 检查日期的月份。
- 检查日期的日。
- 检查日期的年份。
- 比较两个日期，判断是“早于”、“等于”还是“晚于”。

以下是表示 Date ADT 的 CRC 卡片：

| 类名：Date | 父类： | 子类： |
|---|---|---|
| 职责 | 协作 | |
| Create Date(Month, Day, Year) | | |
| Get Month returning Month | | |
| Get Day returning Day | | |
| Get Year returning Year | | |
| Compared To(Date) return Relation Type | | |
| | | |
| | | |
| | | |

我们的 ADT 的领域是公元1582年之后的所有日期的集合，形式为一个月、一日和一年。我们将年份限定在公元1582年之后，以简化 ADT 操作（在从儒略历切换到公历时，1582年跳过了10天）。

### 默认构造函数

对于此操作，我们使用一个 C++ 默认构造函数，将日期初始化为公元1583年1月1日。

### 带参数的构造函数

客户端必须为该操作提供三个参数：月、日和年。虽然我们尚未确定日期的具体数据表示，但必须决定客户端应为这些参数使用哪些数据类型。我们选择整数，其中月份必须在1到12的范围内，日期必须在1到该月最大天数的范围内，年份必须大于1582。请注意，这些范围限制将成为调用此操作的前置条件。

### 检查日期的月份、检查日期的日、和检查日期的年份

这三个操作都是知识职责。它们让客户端间接地访问私有数据。与以往一样，我们将知识职责表示为返回值的成员函数，原型如下：

```
int GetMonth();
int GetDay();
int GetYear();
```

比较两个日期：此操作比较两个日期，并确定第一个日期是在第二个日期之前、两者相同，还是第一个日期在第二个日期之后。为了指示比较结果，我们使用带有三个值的枚举类型 RelationType：

```
enum RelationType {BEFORE, SAME, AFTER};
```

然后，我们可以将比较操作编码为返回 RelationType 类型值的类成员函数。以下是函数原型：

```
RelationType ComparedTo(Date otherDate) const;
```

因为这是一个类成员函数，与 otherDate 进行比较的日期是调用该成员函数的类对象。例如，以下客户端代码测试 date1 是否在 date2 之前：

```
Date date1;
Date date2;
.
.
.
if (date1.ComparedTo(date2) == BEFORE)
    DoSomething();
```

我们现在几乎准备好为 Date 类编写 C++ 规范文件了。日期的最简单表示是三个 int 值——分别对应月、日和年。因此，我们的内部结构与参数相同。以下是包含 Date 类声明的规范文件：

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1074_0.png)

以下是实现文件：

```
//********************************************************************
// IMPLEMENTATION File for a Date ADT
// Month, day, and year are kept as integers
//********************************************************************
#include <iostream>
#include "Date.h"
#include "RelationType.h"
using namespace std;
Date::Date()
{
    month = 1;
    day = 1;
    year = 1582;
}
//********************************************************************
```

```
Date::Date(int initMonth, int initDay, int initYear)
{
    month = initMonth;
    day = initDay;
    year = initYear;
}

//************************************************************

int Date::GetMonth() const
{ return month; }

//************************************************************

int Date::GetDay() const
{ return day; }

//************************************************************

int Date::GetYear() const
{ return year; }

//************************************************************

RelationType Date::ComparedTo(Date otherDate) const
{
    if (year < otherDate.year)
        return BEFORE;
    else if (year > otherDate.year)
        return AFTER;
    else if (month < otherDate.month)
        return BEFORE;
    else if (month > otherDate.month)
        return AFTER;
    else if (day < otherDate.day)
        return BEFORE;
    else if (day > otherDate.day)
        return AFTER;
    else return SAME;
}
```

### EntryWithDate 类

CRC 卡片可以直接翻译为此类的规范文件。

```
////////////////////////////////////////////////////////////////
// SPECIFICATION FILE for class EntryWithDate
// This class inherits from Entry
////////////////////////////////////////////////////////////////

#include "Date.h"
class EntryWithDate : public Entry
{
public:
    // Constructors
    EntryWithDate();
    EntryWithDate(Date initDate, TimeOfDay initTime, Name initName);
    // Knowledge responsibility
    Date GetDate();
    RelationType ComparedTo(EntryWithDate otherEntry) const;
    // Post: Returns BEFORE if instance comes before otherEntry;
    //       Returns SAME if instance and otherEntry are the same;
    //       Returns AFTER if instance comes after otherEntry
private:
    Date date;
};
```

**ComparedTo** 函数的算法有点复杂。我们需要返回一个 **RelationType** 项，但 **AppointmentCalendar** 只关心相等性。如果名称和日期不相等，我们应该返回什么：**BEFORE** 还是 **AFTER**？在这种情况下，让我们使用日期的比较来确定顺序。

```
//////////////////////////////////////////////
// IMPLEMENTATION FILE for class EntryWithDate
//////////////////////////////////////////////

#include "EntryWithDate.h"

EntryWithDate::EntryWithDate()
{
};

//////////////////////////////////////////////

EntryWithDate::EntryWithDate(Date initDate,
    TimeOfDay initTime, Name initName) :
    Entry(initName.GetFirstName(), initName.GetMiddleName(),
        initName.GetLastName(), initTime.GetHours(),
        initTime.GetMinutes(), initTime.GetSeconds())
{
    date = initDate;
}

//////////////////////////////////////////////

Date EntryWithDate::GetDate()
{ return date; }

//////////////////////////////////////////////

RelationType EntryWithDate::ComparedTo(EntryWithDate otherDate)
const
{
    if (GetDate().ComparedTo(otherDate.GetDate()) == SAME
        && GetName().ComparedTo(otherDate.GetName()) == SAME)
        return SAME;
    else if (GetDate().ComparedTo(otherDate.GetDate()) == BEFORE)
        return BEFORE;
    else return AFTER;
}
```

### AppointmentCalendar 类

我们应该使用哪种列表：有序还是无序？在这种情况下，这真的无关紧要。我们计划做的只是插入、搜索和删除条目。让我们使用基于数组的有序列表。然而，我们必须将比较操作更改为使用 **ComparedTo** 函数，而不是关系运算符。这些信息，连同 CRC 卡片，为我们提供了足够的信息来编写规范文件。

