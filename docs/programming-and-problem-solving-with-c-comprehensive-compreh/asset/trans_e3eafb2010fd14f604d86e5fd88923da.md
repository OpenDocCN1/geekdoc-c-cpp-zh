

在不披露其工作原理的情况下。但是，如前面的类声明所示，有一个实现细节对用户可见：我们的ADT的具体数据表示列在私有部分。尽管如此，数据表示仍被视为隐藏信息，因为编译器禁止客户端代码直接访问数据。

这里是一个操作TimeOfDay类两个对象的客户端程序。该程序在不知道类如何实现的情况下编写。

```
//*************************************************
// A program to create two time objects
// and manipulate them.
//*************************************************
#include <iostream>
#include "TimeOfDay.h"       // For TimeOfDay class
using namespace std;
```

```
int main()
{
    TimeOfDay time1(5, 30, 0); // Instantiate two TimeOfDay objects
    TimeOfDay time2;
    int loopCount;

    cout << "time1: "; // Print them and compare them
    time1.Write();
    cout << " time2: ";
    time2.Write();
    cout << endl;
    if (time1.Equal(time2))
        cout << "Times are equal" << endl;
    else
        cout << "Times are NOT equal" << endl;

    time2 = time1; // Set them equal
    cout << "time1: "; // Print them and compare them
    time1.Write();
    cout << " time2: ";
    time2.Write();
    cout << endl;
    if (time1.Equal(time2))
        cout << "Times are equal" << endl;
    else
        cout << "Times are NOT equal" << endl;

    time2.Increment(); // Increment one, print and compare
    cout << "New time2: ";
    time2.Write();
    cout << endl;
    if (time1.LessThan(time2))
        cout << "time1 is less than time2" << endl;
    else
        cout << "time1 is NOT less than time2" << endl;

    if (time2.LessThan(time1))
        cout << "time2 is less than time1" << endl;
    else
        cout << "time2 is NOT less than time1" << endl;

    TimeOfDay time4(23, 59, 55); // Instantiate one near the maximum
    cout << "Incrementing time1 from 23:59:55" << endl;
    for (loopCount = 1; loopCount <= 10; loopCount++)
    {
        time4.Write();
        cout << ' ';
        time4.Increment(); // Check that it overflows properly
    }
    cout << endl;
    return 0;
}
```

输出：

![](img/bd41361c8cd4e736eeb035c1237fbe0f_826_0.png)

## 实现文件

TimeOfDay类的规范（.h）文件仅包含类声明。实现文件必须为所有类成员函数提供函数定义。在下面的实现文件开头注释中，我们将文件名记录为**TimeOfDay.cpp**。您的系统可能为源代码文件使用不同的文件名后缀——也许是**.c**、**.C**或**.cxx**。

这里是之前显示的代码。我们不重复规范文件中函数原型的文档。我们确实为必须维护代码的程序员添加文档，以防需要澄清。紧接着程序代码之后，我们解释新功能。

```
// IMPLEMENTATION FILE (TimeOfDay.cpp)
// This file implements the TimeOfDay member functions
///////////////////////////////////////////////////////////
#include "TimeOfDay.h"
#include <iostream>

using namespace std;

TimeOfDay::TimeOfDay()
{
    hours = 0;
    minutes = 0;
    seconds = 0;
}

///////////////////////////////////////////////////////////

TimeOfDay::TimeOfDay(int initHours, int initMinutes, int initSeconds)
{
    hours = initHours;
    minutes = initMinutes;
    seconds = initSeconds;
}
```

```
////////////////////////
TimeOfDay TimeOfDay::Increment() const
{
    // Create a duplicate of instance and increment duplicate
    TimeOfDay result(hours, minutes, seconds);
    result.seconds = result.seconds++; // Increment seconds
    if (result.seconds > 59) // Adjust if seconds carry
    {
        result.seconds = 0;
        result.minutes = result.minutes++; // Adjust if minutes carry
        if (result.minutes > 59)
        {
            result.minutes = 0;
            result.hours = result.hours++; // Adjust if hours carry
            if (result.hours > 23)
                result.hours = 0;
        }
    }
    return result;
}
```

```
////////////////////////
void TimeOfDay::Write() const
{
    // Insert extra 0 if there is only one digit in a place
    if (hours < 10)
        cout << '0';
    cout << hours << ':';
    if (minutes < 10)
        cout << '0';
    cout << minutes << ':';
    if (seconds < 10)
        cout << '0';
    cout << seconds;
}
```

```
////////////////////////
bool TimeOfDay::Equal(TimeOfDay otherTime) const
{
    return (hours == otherTime.hours
        && minutes == otherTime.minutes
        && seconds == otherTime.seconds);
}
```

```
////////////////////////
bool TimeOfDay::LessThan(TimeOfDay otherTime) const
{
    return (hours < otherTime.hours ||
        hours == otherTime.hours &&
        minutes < otherTime.minutes ||
        hours == otherTime.hours &&
        minutes == otherTime.minutes &&
        seconds < otherTime.seconds);
}
```

此实现文件演示了几个重要点。

- 1. 文件以预处理器指令开头

```
#include "TimeOfDay.h"
```

实现文件和客户端代码都必须#include规范文件。图12.6说明了对规范文件的这种共享访问，它保证与抽象相关的所有声明都是一致的。也就是说，client.cpp和TimeOfDay.cpp都必须引用位于TimeOfDay.h中的TimeOfDay类的同一声明。

- 2. 在每个函数定义的开头，成员函数名称前加上类名（TimeOfDay）和C++作用域解析运算符（::）。如前面讨论过的，几个不同的类可能都有同名的成员函数——比如说，Write。此外，可能有一个不属于任何类的全局Write函数。作用域解析运算符消除了关于正在定义哪个特定函数的任何不确定性。

- 3. 尽管类的客户端必须使用点运算符来引用类成员（例如，startTime.Write()），但类的成员彼此直接引用，不使用点表示法。查看Increment函数的函数体，您可以看到语句直接引用成员变量hours、minutes和seconds，而不使用点运算符。

此规则的一个例外发生在成员函数操作两个或多个类对象时。考虑Equal函数。假设客户端代码有两个类对象，startTime和endTime，并使用语句if (startTime.Equal(endTime))

在执行时，startTime对象是应用Equal函数的对象。在Equal函数的函数体中，关系表达式hours == otherTime.hours引用两个不同对象的成员。未修饰的标识符hours引用调用函数的对象（实例）的hours成员（即startTime）。表达式otherTime.hours引用作为函数参数传递给参数otherTime的对象的hours成员：endTime。

![](img/bd41361c8cd4e736eeb035c1237fbe0f_830_0.png)

图12.6 对规范文件的共享访问

- 4. Increment、Write、Equal和LessThan是观察函数；它们不修改私有数据。因为我们已将它们声明为const成员函数，编译器会阻止这些函数向私有数据分配新值。使用const既有助于类的用户（一个视觉信号，表明此函数不修改任何私有数据），也有助于类的实现者（一种防止意外修改数据的方法）。请注意，const一词必须同时出现在函数原型（在类声明中）和函数定义的开头中。

## 编译和链接多文件程序

既然我们为TimeOfDay类创建了规范文件和实现文件，我们（或任何其他程序员）如何在程序中使用这些文件呢？让我们从查看源代码文件单独编译的概念开始探讨这个问题。

在前面的章节中，我们提到过多文件程序的概念——一个分成多个包含源代码的文件的程序。在C++中，这些文件中的每一个都可以单独并在不同时间编译。在此过程中，编译器将每个源代码文件转换为目标代码文件。图12.7显示了一个由源代码文件myprog.cpp、file2.cpp和file3.cpp组成的多文件程序。我们可以独立编译这些文件中的每一个，生成目标代码文件myprog.obj、file2.obj和file3.obj。尽管每个.obj文件包含机器语言代码，但它尚未以可执行形式存在。系统的链接程序将目标代码合并在一起以形成可执行程序文件。（在图12.7中，我们使用文件名后缀.cpp，

