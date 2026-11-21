

## ADT

如果使用某类型的程序员无法访问值和操作实现的细节，则该数据类型称为抽象数据类型（简称 ADT）。你定义的所有类都应该是 ADT。ADT 类是遵循良好编程实践、将类的接口与实现分开的类定义。（类的任何非成员基本操作，例如重载运算符，都被视为 ADT 的一部分，即使它们可能不正式属于类定义。）

## 案例研究 DigitalTime——单独编译的类

显示 12.1 包含名为 DigitalTime 的 ADT 类的接口文件。DigitalTime 是一个值为一天中的时间的类，例如 9:30。只有类的公有成员属于接口。私有成员属于实现，即使它们位于接口文件中。private 标签提醒你，这些私有成员不属于公共接口。程序员使用 ADT DigitalTime 所需了解的一切内容，均在文件开头的注释和类定义公有部分的注释中说明。此接口告诉程序员如何使用名为 advance 的两个成员函数版本、构造函数以及重载运算符 +、>> 和 <<。名为 advance 的成员函数、重载运算符和赋值语句是程序员操作该类对象和值的唯一方式。如接口文件顶部的注释所述，此 ADT 类使用 24 小时表示法，因此例如 1:30 PM 的输入和输出为 13:30。有效使用 DigitalTime 类所需的此及其他详细信息，均包含在成员函数附带的注释中。

我们将接口放在名为 dtime.h 的文件中。后缀 .h 表示这是一个头文件。接口文件始终是头文件，因此始终以 .h 结尾。任何使用 DigitalTime 类的程序都必须包含如下的包含指令，用于指定此文件：

```cpp
#include "dtime.h"
```

编写包含指令时，必须指明头文件是为你提供的预定义头文件，还是你自己编写的头文件。如果头文件是预定义的，请使用尖括号写出头文件名，如 <iostream>。如果头文件是你自己编写的，则使用引号写出头文件名，如 "dtime.h"。这种区别告诉编译器在哪里查找头文件。如果头文件名是

## 显示 12.1 DigitalTime 的接口文件

```cpp
//Header file dtime.h: This is the INTERFACE for the class DigitalTime.
//Values of this type are times of day. The values are input and output in
//24-hour notation, as in 9:30 for 9:30 AM and 14:45 for 2:45 PM.
#include <iostream>
using namespace std;
class DigitalTime
{
public:
    friend bool operator ==(const DigitalTime& time1, const DigitalTime& time2);
    //Returns true if time1 and time2 represent the same time;
    //otherwise, returns false.
    DigitalTime(int the_hour, int the_minute);
    //Precondition: 0 <= the_hour <= 23 and 0 <= the_minute <= 59.
    //Initializes the time value to the_hour and the_minute.
    DigitalTime( );
    //Initializes the time value to 0:00 (which is midnight).
    void advance(int minutes_added);
    //Precondition: The object has a time value.
    //Postcondition: The time has been changed to added minutes later.
    void advance(int hours_added, int minutes_added);
    //Precondition: The object has a time value.
    //Postcondition: The time value has been advanced
    //hours_added hours plus minutes_added minutes.
    friend istream& operator >>(istream& ins, DigitalTime& the_object);
    //Overloads the >> operator for input values of type DigitalTime.
    //Precondition: If ins is a file input stream, then ins has already been
    //connected to a file.
    friend ostream& operator <<(ostream& outs, const DigitalTime& the_object);
    //Overloads the << operator for output values of type DigitalTime.
    //Precondition: If outs is a file output stream, then outs has already been
    //connected to a file.
private:
    int hour;
    int minute;
};
```

关于用作参数类型的 istream 和 ostream 类型的定义

这属于实现部分。
这不属于接口部分。
private 关键字表示
这不属于公共接口部分。

使用尖括号时，编译器会在你的 C++ 实现中保存预定义头文件的位置查找。如果头文件名在引号中，编译器会在当前目录或系统中保存程序员定义头文件的位置查找。

任何使用我们 DigitalTime 类的程序都必须包含指定头文件 dtime.h 的前面包含指令。这足以允许你编译程序，但不足以允许你运行程序。为了运行程序，你必须编写（并编译）成员函数和重载运算符的定义。我们将这些函数和运算符定义放在另一个文件中，该文件称为 **实现文件**。虽然大多数编译器不要求这样，但传统上会为接口文件和实现文件使用相同的名称。不过，这两个文件的后缀不同。我们将 ADT 类的接口放在名为 `dtime.h` 的文件中，将 ADT 类的实现放在名为 `dtime.cpp` 的文件中。实现文件使用的后缀取决于你的 C++ 版本。对实现文件使用的后缀，应与你通常用于包含 C++ 程序的文件的后缀相同。如果你的程序文件以 `.cx` 结尾，则应使用 `.cxx` 代替 `.cpp`。如果你的程序文件以 `.CPP` 结尾，则实现文件将以 `.CPP` 而非 `.cpp` 结尾。我们使用 `.cpp`，因为大多数编译器接受 `.cpp` 作为 C++ 源代码文件的后缀。我们 DigitalTime ADT 类的实现文件在显示 12.2 中给出。在解释我们 ADT 的各个文件如何相互交互之后，我们将回到显示 12.2 并讨论此实现文件中定义的详细信息。

为了在程序中使用 ADT 类 DigitalTime，程序必须包含包含指令

```cpp
#include "dtime.h"
```

请注意，实现文件和程序文件都必须包含指定接口文件的此包含指令。包含程序（即包含程序主体的文件）的文件通常称为 **应用程序文件** 或 **驱动程序文件**。显示 12.3 包含一个应用程序文件，其中有一个非常简单的程序，用于使用和演示 DigitalTime ADT 类。

### 编译和运行程序

运行此完整程序（包含在三个文件中）的具体细节取决于你使用的系统。不过，所有系统的基本细节相同。你必须编译实现文件，并必须编译包含程序主体的应用程序文件。你不需要编译接口文件，在本示例中，该文件是显示 12.1 中给出的 `dtime.h`。你不需要编译接口文件，因为编译器认为此接口文件的内容已经包含在其他两个文件中。请回顾，实现文件和应用程序文件都包含以下指令

```cpp
#include "dtime.h"
```

编译程序时会自动调用预处理器，预处理器读取此包含指令，并用文件 `dtime.h` 中的文本替换它。因此，编译器会看到 `dtime.h` 的内容，所以文件 `dtime.h` 不需要单独编译。（事实上，编译器会看到 `dtime.h` 的内容两次：一次在编译实现文件时，另一次在编译应用程序文件时。）对文件 `dtime.h` 的此复制是

