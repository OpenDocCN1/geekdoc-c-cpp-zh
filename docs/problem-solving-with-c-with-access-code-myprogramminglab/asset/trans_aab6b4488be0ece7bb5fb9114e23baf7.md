
## 展示 12.2 DigitalTime 实现文件（第 1 部分，共 3 部分）

```cpp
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
```

## 展示 12.2 DigitalTime 实现文件（第 2 部分，共 3 部分）

```cpp
45 void DigitalTime::advance(int minutes_added)
46 {
47 int gross_minutes = minute + minutes_added;
48 minute = gross_minutes % 60;
49
50 int hour_adjustment = gross_minutes / 60;
51 hour = (hour + hour_adjustment) % 24;
52 }
53
54 void DigitalTime::advance(int hours_added, int minutes_added)
55 {
56 hour = (hour + hours_added) % 24;
57 advance(minutes_added);
58 }
59
60 //Uses iostream:
61 ostream& operator <<(ostream& outs, const DigitalTime& the_object)
62 {
63 outs << the_object.hour << ':';
64 if (the_object.minute < 10)
65 outs << '0';
66 outs << the_object.minute;
67 return outs;
68 }
69
70 //Uses iostream:
71 istream& operator >>(istream& ins, DigitalTime& the_object)
72 {
73 read_hour(ins, the_object.hour);
74 read_minute(ins, the_object.minute);
75 return ins;
76 }
77
78 int digit_to_int(char c)
79 {
80 return (static_cast<int>(c) - static_cast<int>('0'));
81 }
82
83 //Uses iostream, cctype, and cstdlib:
84 void read_minute(istream& ins, int& the_minute)
85 {
86 char c1, c2;
87 ins >> c1 >> c2;
88
89 if (isdigit(c1) && isdigit(c2))
```

## 展示 12.2 DigitalTime 实现文件（第 3 部分，共 3 部分）

```cpp
90 {
91     cout << "Error illegal input to read_minute\n";
92     exit(1);
93 }
94
95     the_minute = (digit_to_int(c1) * 10) + digit_to_int(c2);

96     if (the_minute < 0 || the_minute > 59)
97     {
98         cout << "Error illegal input to read_minute\n";
99         exit(1);
100     }
101 }
102

103 //Uses iostream, cctype, and cstdlib:
104 void read_hour(istream& ins, int& the_hour)
105 {
106     char c1, c2;
107     ins >> c1 >> c2;
108     if (!isdigit(c1) && (isdigit(c2) || c2 == ':'))
109     {
110         cout << "Error illegal input to read_hour\n";
111         exit(1);
112     }
113

114     if (isdigit(c1) && c2 == ':')
115     {
116         the_hour = digit_to_int(c1);
117     }
118     else//(isdigit(c1) && isdigit(c2))
119     {
120         the_hour = (digit_to_int(c1) * 10) + digit_to_int(c2);
121         ins >> c2;//discard ':'
122         if (c2 != ':')
123         {
124             cout << "Error illegal input to read_hour\n";
125             exit(1);
126         }
127     }
128     if (the_hour < 0 || the_hour > 23)
129     {
130         cout << "Error illegal input to read_hour\n";
131         exit(1);
132     }
133 }
```

## 展示 12.3 使用 DigitalTime 的应用文件

```cpp
//Application file timedemo.cpp (your system may require some suffix
//other than .cpp): This program demonstrates use of the class DigitalTime.
#include <iostream>
#include "dtime.h"
using namespace std;

int main()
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
    cout << " 2 hours and 15 minutes after that\n"
         << "the time will be "
         << clock << endl;

    return 0;
}
```

### 示例对话

请以 24 小时制输入时间：11:15
您输入了 11:15
15 分钟后时间将是 11:30
2 小时 15 分钟后
时间将是 13:45

这只是概念上的复制。编译器的行为就好像将 dtime.h 的内容复制到了每个包含 include 指令的文件中一样。但是，如果你在编译后查看该文件，只会找到 include 指令；你不会找到文件 dtime.h 的内容。一旦实现文件和应用文件被编译，你仍然需要连接这些文件，以便它们可以协同工作。这称为链接文件，由一个名为链接器的独立实用程序完成。你如何调用链接器的详细信息取决于你使用的系统。文件链接后，你可以运行程序。（通常链接作为运行程序过程的一部分自动完成。）

这个过程听起来很复杂，但许多系统都有设施可以自动或半自动地为你管理大部分这些细节。在任何系统上，这些细节很快就会变得例行公事。

展示 12.1、12.2 和 12.3 包含一个完整的程序，分成若干部分并放置在三个不同的文件中。你也可以将这三个文件的内容合并到一个文件中，然后编译和运行这个单一文件，而无需为 include 指令和链接单独文件费这么大周折。为什么要费心使用三个单独的文件呢？将程序分成单独的文件有几个好处。由于你将类 DigitalTime 的定义和实现放在与应用程序文件分开的文件中，你可以在许多不同的程序中使用这个类，而无需在每个程序中重写类的定义。此外，无论有多少个程序使用类 DigitalTime，你只需要编译一次实现文件。但好处不止于此。由于你将 DigitalTime ADT 类的接口与实现分开了，你可以更改实现文件，而无需更改任何使用该 ADT 的程序。事实上，你甚至不需要重新编译程序。如果你更改了实现文件，你只需要重新编译实现文件并重新链接文件。节省一点重新编译的时间固然不错，但最大的好处是不必重写代码。你可以在许多程序中使用 ADT 类，而无需将类代码写入每个程序。你可以更改 ADT 类的实现，而无需重写任何使用该类的程序的任何部分。

> 为什么使用单独的文件？

## 在单独的文件中定义类：总结

你可以定义一个类，并将类的定义及其成员函数的实现放在单独的文件中。然后，你可以将该类与任何使用它的程序分开编译，并且可以在任意数量的不同程序中使用这个同一个类。类和使用该类的程序按以下方式放置在三个文件中：

- 1. 将类的定义放在一个称为接口文件的头文件中。这个头文件的名称以 .h 结尾。接口文件还包含为类定义基本操作但未在类定义中列出的任何函数和重载运算符的声明。包括解释如何使用所有这些函数和运算符的注释。

（未完待续）
