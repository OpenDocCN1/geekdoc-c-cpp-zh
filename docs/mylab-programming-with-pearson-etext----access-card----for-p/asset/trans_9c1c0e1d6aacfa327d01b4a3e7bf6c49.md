

## DISPLAY 12.7 将类放置在命名空间中——实现文件（第 1 部分，共 2 部分）

```
//Implementation file dtime.cpp (your system may require some
//suffix other than .cpp): This is the IMPLEMENTATION of the ADT DigitalTime.
//The interface for the class DigitalTime is in the header file dtime.h.
#include <iostream>
#include <cctype>
#include <cstdlib>
#include "dtime.h"
using namespace std;
namespace
{
    //These function declarations are for use in the definition of
    //the overloaded input operator >>:
    void read_hour(istream& ins, int& the_hour);
    //Precondition: Next input in the stream ins is a time in 24-hour notation,
    //like 9:45 or 14:45.
    //Postcondition: the hour has been set to the hour part of the time.
    //The colon has been discarded and the next input to be read is the minute.
    void read_minute(istream& ins, int& the_minute);
    //Reads the minute from the stream ins after read_hour has read the hour.
    int digit_to_int(char c);
    //Precondition: c is one of the digits '0' through '9'.
    //Returns the integer for the digit; for example, digit_to_int('3')
    //returns 3.
}//unnamed namespace

namespace dtimesavitch
{
    bool operator ==(const DigitalTime& time1, const DigitalTime& time2)
    //The rest of the definition of == is the same as in Display 12.2.
    DigitalTime::DigitalTime( )
    //The rest of the definition of this constructor is the same as in Display 12.2.
    DigitalTime::DigitalTime(int the_hour, int the_minute)
    //The rest of the definition of this constructor is the same as in Display 12.2.
    void DigitalTime::advance(int minutes_added)
    //The rest of the definition of this advance function is the same as in Display 12.2.
    void DigitalTime::advance(int hours_added, int minutes_added)
    //The rest of the definition of this advance function is the same as in Display 12.2.
```

未命名命名空间的一个分组

namespace

命名空间 dtimesavitch 的一个分组。

另一个分组在文件 dtime.h 中。

## DISPLAY 12.7 将类放置在命名空间中——实现文件（第 2 部分，共 2 部分）

```
ostream& operator <<(ostream& outs, const DigitalTime& the_object)
<The rest of the definition of << is the same as in Display 12.2.>
//Uses iostream and functions in the unnamed namespace:
istream& operator >>(istream& ins, DigitalTime& the_object)
{
read_hour(ins, the_object.hour);
read_minute(ins, the_object.minute);
return ins;
} //dtimesavitch

namespace
{
int digit_to_int(char c)
<The rest of the definition of digit_to_int is the same as in Display 12.2.>
void read_minute(istream& ins, int& the_minute)
<The rest of the definition of read_minute is the same as in Display 12.2.>

void read_hour(istream& ins, int& the_hour)
<The rest of the definition of read_hour is the same as in Display 12.2.>
} //unnamed namespace
```

在未命名命名空间中定义的函数局限于此编译单元（此文件及其包含的文件）。它们可以在该文件的任何位置使用，但在该编译单元之外没有意义。

未命名命名空间的另一个分组。

如果您再次查看显示 12.8 中的实现文件，您会发现辅助函数 digit_to_int、read_hour 和 read_minute 在未命名命名空间之外使用，且没有任何命名空间限定符。在未命名命名空间中定义的任何名称都可以在编译单元的任何位置不加限定地使用。（当然，这必须如此，因为未命名命名空间没有可用于限定其名称的名称。）

值得注意的是，未命名命名空间如何与 C++ 规则交互：您不能在同一命名空间中拥有同一名称的两个定义。每个编译单元中都有一个未命名命名空间。编译单元很容易重叠。例如，类的实现文件和使用该类的应用程序通常都会包含该类的头文件（接口文件）。因此，头文件位于两个编译单元中，并参与两个未命名命名空间。虽然这听起来很危险，但只要每个编译单元的命名空间单独考虑时有意义，通常不会产生问题。例如，如果一个名称在头文件的未命名命名空间中定义，则它不能在实现文件或应用程序文件的未命名命名空间中再次定义。因此，避免了名称冲突。

## DISPLAY 12.8 将类放置在命名空间中——应用程序（第 1 部分，共 2 部分）

```
//This is the application file: timedemo.cpp. This program
//demonstrates hiding the helping functions in an unnamed namespace.

#include <iostream>
#include "dtime.h"

void read_hour(int& the_hour);

int main()
{
    using namespace std;

    using namespace dtimesavitch;

    int the_hour;
    read_hour(the_hour);
    DigitalTime clock(the_hour, 0), old_clock;

    old_clock = clock;
    clock.advance(15);
    if (clock == old_clock)
        cout << "Something is wrong.";
    cout << "You entered " << old_clock << endl;
    cout << "15 minutes later, the time will be "
         << clock << endl;

    clock.advance(2, 15);
    cout << "2 hours and 15 minutes after that\n"
         << "The time will be "
         << clock << endl;

    return 0;
}

void read_hour(int& the_hour)
{
    using namespace std;

    cout << "Let's play a time game.\n"
         << "Let's pretend the hour has just changed.\n"
         << "You may write midnight as either 0 or 24.\n"
         << "but I will always write it as 0.\n"
         << "Enter the hour as a number (0 to 24): ";
    cin >> the_hour;
    if (the_hour == 24)
        the_hour = 0;
}
```

如果您在此处放置 using 指令，则程序行为将相同。

这是一个与实现文件 dtime.cpp（显示 12.7 中所示）中的函数 read_hour 不同的函数。

## DISPLAY 12.8 将类放置在命名空间中——应用程序（第 2 部分，共 2 部分）

### 示例对话

```
Let's play a time game.
Let's pretend the hour has just changed.
You may write midnight as either 0 or 24,
but I will always write it as 0.
Enter the hour as a number (0 to 24): 11
You entered 11:00
15 minutes later the time will be 11:15
2 hours and 15 minutes after that
the time will be 13:30
```

### 编程提示 为命名空间命名

在命名空间名称中包含您的姓氏或其他唯一字符串是个好主意，以此来减少其他人使用与您相同的命名空间名称的可能性。当多个程序员为同一项目编写代码时，确保本应不同的命名空间确实具有不同的名称非常重要。否则，您很容易在同一作用域中拥有同一名称的多个定义。这就是为什么我们在显示 12.7 的命名空间 timesavitch 中包含了名称 savitch。

### 未命名命名空间

您可以使用未命名命名空间来使定义局限于编译单元（即文件及其包含的文件）。每个编译单元都有一个未命名命名空间。在未命名命名空间中定义的所有标识符都局限于编译单元。您可以通过将定义放置在没有命名空间名称的命名空间分组中，将其放入未命名命名空间，如下所示：

```
namespace
{
    Definition_1
    Definition_2
    .
    .
    Definition_Last
}
```

您可以在编译单元的任何位置不加限定地使用未命名命名空间中的任何名称。有关完整示例，请参见显示 12.6 和 12.7。

### 陷阱 混淆全局命名空间和未命名命名空间

不要将全局命名空间与未命名命名空间混淆。如果您不将名称定义放在命名空间分组中，则它位于全局命名空间。要将名称定义放在未命名命名空间中，您必须将其放在一个以下面方式开始且没有名称的命名空间分组中：

```
namespace
{

```

全局命名空间中的名称和未命名命名空间中的名称都可以不加限定地访问。但是，全局命名空间中的名称具有全局作用域（所有程序文件），而未命名命名空间中的名称局限于编译单元。

在编写代码时，全局命名空间与未命名命名空间之间的混淆并不常见，因为人们倾向于认为全局命名空间中的名称“不在任何命名空间中”，尽管这在技术上并不正确。但是，在讨论代码时，这种混淆很容易出现。

### 自测练习

- 12. 如果将显示 12.8 中的程序中的 using 指令 `using namespace dtimesavitch;` 替换为以下 using 声明，程序行为会有任何不同吗？`using dtimesavitch::DigitalTime;`

- 13. 以下程序产生的输出是什么？
```
#include <iostream>
using namespace std;
namespace sally
{
    void message();
}
namespace
{
    void message();
}
int main( )
{
    {
        message( );
```

