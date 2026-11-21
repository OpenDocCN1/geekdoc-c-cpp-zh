

## DISPLAY 12.2 DigitalTime 实现文件（第 1 部分，共 3 部分）

```
//Implementation file dtime.cpp (Your system may require some
//suffix other than .cpp): This is the IMPLEMENTATION of the ADT DigitalTime.
//The interface for the class DigitalTime is in the header file dtime.h.
#include <iostream>
#include <cctype>
#include <cstdlib>
#include "dtime.h"
using namespace std;
//These FUNCTION DECLARATIONS are for use in the definition of
//the overloaded input operator >>:
void read_hour(istream& ins, int& the_hour);
//Precondition: Next input in the stream ins is a time in 24-hour notation,
//like 9:45 or 14:45.
//Postcondition: the_hour has been set to the hour part of the time.
//The colon has been discarded and the next input to be read is the minute.
void read_minute(istream& ins, int& the_minute);
//Reads the minute from the stream ins after read_hour has read the hour.
int digit_to_int(char c);
//Precondition: c is one of the digits '0' through '9'.
//Returns the integer for the digit; for example, digit_to_int('3') returns 3.
bool operator ==(const DigitalTime& time1, const DigitalTime& time2)
{
return (time1.hour == time2.hour && time1.minute == time2.minute);
}
//Uses iostream and cstdlib:
DigitalTime::DigitalTime(int the_hour, int the_minute)
{
if (the_hour < 0 || the_hour > 23 || the_minute < 0 || the_minute > 59)
{
cout << "Illegal argument to DigitalTime constructor.";
exit(1);
}
else
{
hour = the_hour;
minute = the_minute;
}
}
DigitalTime::DigitalTime() : hour(0), minute(0)
{
//Body intentionally empty.
}
}
```

## DISPLAY 12.2 DigitalTime 实现文件（第 2 部分，共 3 部分）

```
void DigitalTime::advance(int minutes_added)
{
    int gross_minutes = minute + minutes_added;
    minute = gross_minutes % 60;

    int hour_adjustment = gross_minutes / 60;
    hour = (hour + hour_adjustment) % 24;
}

void DigitalTime::advance(int hours_added, int minutes_added)
{
    hour = (hour + hours_added) % 24;
    advance(minutes_added);
}

//Uses iostream:
ostream& operator <<(ostream& outs, const DigitalTime& the_object)
{
    outs << the_object.hour << ':';
    if (the_object.minute < 10)
        outs << '0';
    outs << the_object.minute;
    return outs;
}

//Uses iostream:
istream& operator >>(istream& ins, DigitalTime& the_object)
{
    read_hour(ins, the_object.hour);
    read_minute(ins, the_object.minute);
    return ins;
}

int digit_to_int(char c)
{
    return (static_cast<int>(c) - static_cast<int>('0'));
}

//Uses iostream, cctype, and cstdlib:
void read_minute(istream& ins, int& the_minute)
{
    char c1, c2;
    ins >> c1 >> c2;
    if ((isdigit(c1) && isdigit(c2))
```

## DISPLAY 12.2 DigitalTime 实现文件（第 3 部分，共 3 部分）

```
90 {
91 cout << "Error illegal input to read_minute\n";
92 exit(1);
93 }
94
95 the_minute = (digit_to_int(c1) * 10) + digit_to_int(c2);
96
97 if (the_minute < 0 || the_minute > 59)
98 {
99 cout << "Error illegal input to read_minute\n";
100 exit(1);
101 }
102
103 }
104 //Uses iostream, cctype, and cstdlib:
105 void read_hour(istream& ins, int& the_hour)
106 {
107 char c1, c2;
108 ins >> c1 >> c2;
109 if ( (! isdigit(c1) && (isdigit(c2) || c2 == ':') ) )
110 {
111 cout << "Error illegal input to read_hour\n";
112 exit(1);
113 }
114
115 if (isdigit(c1) && c2 == ':')
116 {
117 the_hour = digit_to_int(c1);
118 }
119 else//(isdigit(c1) && isdigit(c2))
120 {
121 the_hour = (digit_to_int(c1) * 10) + digit_to_int(c2);
122 ins >> c2;//discard ':'
123 if (c2 != ':')
124 {
125 cout << "Error illegal input to read_hour\n";
126 exit(1);
127 }
128 }
129 if (the_hour < 0 || the_hour > 23)
130 {
131 cout << "Error illegal input to read_hour\n";
132 exit(1);
133 }
134 }
```

## DISPLAY 12.3 使用 DigitalTime 的应用文件

```
//Application file timedemo.cpp (your system may require some suffix
//other than .cpp): This program demonstrates use of the class DigitalTime.
#include <iostream>
#include "dtime.h"
using namespace std;

int main( )
{
    DigitalTime clock, old_clock;

    cout << "Enter the time in 24-hour notation: ";
    cin >> clock;
    old_clock = clock;
    clock.advance(15);
    if (clock == old_clock)
        cout << "Something is wrong.";
    cout << "You entered " << old_clock << endl;
    cout << "15 minutes later the time will be "
         << clock << endl;
    clock.advance(2, 15);
    cout << "2 hours and 15 minutes after that\n"
         << "the time will be "
         << clock << endl;

    return 0;
}
```

### 示例对话

```
Enter the time in 24-hour notation: 11:15
You entered 11:15
15 minutes later the time will be 11:30
2 hours and 15 minutes after that
the time will be 13:45
```

这只是概念上的复制。编译器的行为就好像将 dtime.h 的内容复制到了每个包含 include 指令的文件中。但是，如果你在编译后查看该文件，你只会找到 include 指令；你不会找到文件 dtime.h 的内容。

一旦实现文件和应用文件被编译，你仍然需要连接这些文件，使它们能够协同工作。这称为链接文件，由一个名为链接器的独立实用程序完成。如何调用链接器的细节取决于你使用的系统。文件链接后，你可以运行程序。（通常，链接作为运行程序过程的一部分自动完成。）

这个过程听起来很复杂，但许多系统都有设施可以自动或半自动地为你管理大部分这些细节。在任何系统上，这些细节很快就会变得常规。

显示 12.1、12.2 和 12.3 包含一个完整的程序，被分成若干部分并放置在三个不同的文件中。你也可以将这三个文件的内容合并到一个文件中，然后编译和运行这个单一文件，而无需为 include 指令和链接单独文件而费心。为什么要费心使用三个单独的文件？将程序分成单独的文件有几个好处。由于你将类 DigitalTime 的定义和实现放在与应用文件分开的文件中，你可以在许多不同的程序中使用这个类，而无需在每个程序中重写类的定义。此外，无论有多少个程序使用类 DigitalTime，你只需要编译一次实现文件。但好处不止这些。由于你将 DigitalTime ADT 类的接口与实现分离，你可以更改实现文件，而无需更改任何使用该 ADT 的程序。事实上，你甚至不需要重新编译程序。如果你更改实现文件，你只需要重新编译实现文件并重新链接文件。节省一点重新编译的时间很好，但最大的好处是不必重写代码。你可以在许多程序中使用 ADT 类，而无需将类代码写入每个程序。你可以更改 ADT 类的实现，而无需重写任何使用该类的程序的任何部分。

## 为什么要使用单独的文件？

## 在单独的文件中定义类：摘要

你可以定义一个类，并将类的定义及其成员函数的实现放在单独的文件中。然后，你可以将类与任何使用该类的程序分开编译，并且可以在任意数量的不同程序中使用同一个类。类和使用该类的程序按以下方式放置在三个文件中：

- 1. 将类的定义放在一个称为接口文件的头文件中。这个头文件的名称以 .h 结尾。接口文件还包含为类定义基本操作但未在类定义中列出的任何函数和重载运算符的声明。包括解释如何使用所有这些函数和运算符的注释。

（续）

- 2. 步骤 1 中提到的所有函数和重载运算符的定义（无论它们是成员、友元还是都不是）都放在另一个称为 **实现文件** 的文件中。这个文件必须包含一个 include 指令，用于命名上面描述的接口文件。这个 include 指令在文件名周围使用引号，如下例所示：

```
#include "dtime.h"
```

接口文件和实现文件传统上具有相同的名称，但以不同的后缀结尾。接口文件以 .h 结尾。实现文件以你用于包含完整 C++ 程序的文件相同的后缀结尾。实现文件在用于任何程序之前单独编译。

- 3. 当你想在程序中使用类时，将程序的主体部分（以及任何其他函数定义、常量声明等）放在另一个称为 **应用文件** 的文件中。这个文件也必须包含一个命名接口文件的 include 指令，如下例所示：

```
#include "dtime.h"
```

应用文件与实现文件分开编译。你可以编写任意数量的这些应用文件，用于与一对接口文件和实现文件配合使用。要运行整个程序，你必须首先链接编译应用文件所产生的目标代码和编译实现文件所产生的目标代码。（在某些系统上，链接可能会自动或半自动完成。）

## 实现细节

现在我们已经解释了 ADT 类和程序中各个文件的用法，让我们更详细地讨论我们的 ADT 类（显示 12.2）的实现。大多数实现细节都很简单，但有两点值得评论。请注意，成员函数名 advance 被重载，因此它有两个函数定义。还要注意，重载的提取（输入）运算符 >> 的定义使用了两个名为 read_hour 和 read_minute 的“辅助函数”，而这两个辅助函数本身又使用了第三个名为 digit_to_int 的辅助函数。让我们讨论这些要点。

类 DigitalTime（显示 12.1 和 12.2）有两个名为 advance 的成员函数。一个版本接受一个参数，即一个整数，表示要推进时间的分钟数。另一个版本接受两个参数，一个用于小时数，一个用于分钟数，并按该小时数加上该分钟数推进时间。请注意，advance 的两参数版本的定义包括对一参数版本的 advance 的调用。查看显示 12.2 中给出的两参数版本的定义。首先，时间是

