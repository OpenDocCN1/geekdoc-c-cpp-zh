

## 9.5 Time 类案例研究：带默认参数的构造函数

图 9.4–9.6 的程序增强了 Time 类，以演示如何将参数隐式传递给构造函数。图 9.2 中定义的构造函数将 hour、minute 和 second 初始化为 0（即世界时的午夜）。与其他函数一样，构造函数可以指定默认参数。图 9.4 的第 13 行声明 Time 构造函数包含默认参数，为传递给构造函数的每个参数指定默认值为零。构造函数被声明为 explicit，因为它可以用一个参数调用。我们将在 10.13 节详细讨论显式构造函数。

```cpp
// Fig. 9.4: Time.h
// Time class containing a constructor with default arguments.
// Member functions defined in Time.cpp.

// prevent multiple inclusions of header
#ifndef TIME_H
#define TIME_H

// Time class definition
class Time
{
public:
    explicit Time( int = 0, int = 0, int = 0 ); // default constructor

    // set functions
    void setTime( int, int, int ); // set hour, minute, second
    void setHour( int ); // set hour (after validation)
    void setMinute( int ); // set minute (after validation)
    void setSecond( int ); // set second (after validation)

    // get functions
    unsigned int getHour() const; // return hour
    unsigned int getMinute() const; // return minute
    unsigned int getSecond() const; // return second

    void printUniversal() const; // output time in universal-time format
    void printStandard() const; // output time in standard-time format

private:
    unsigned int hour; // 0 - 23 (24-hour clock format)
    unsigned int minute; // 0 - 59
    unsigned int second; // 0 - 59
}; // end class Time

#endif
```

图 9.4 | 包含带默认参数构造函数的 Time 类。

在图 9.5 中，第 10–13 行定义了 Time 构造函数的新版本，该构造函数接收参数 hour、minute 和 second 的值，这些值将分别用于初始化私有数据成员 hour、minute 和 second。构造函数的默认参数确保，即使在构造函数调用中未提供任何值，构造函数仍会初始化数据成员。将所有参数都默认化的构造函数也是默认构造函数——即可以不带参数调用的构造函数。每个类最多只能有一个默认构造函数。本示例中 Time 类的版本为每个数据成员提供了 set 和 get 函数。Time 构造函数现在调用 setTime，setTime 又调用 setHour、setMinute 和 setSecond 函数来验证并为数据成员赋值。

### 软件工程观察 9.5

对函数默认参数值的任何更改都需要重新编译客户端代码（以确保程序仍能正确运行）。

```cpp
// Fig. 9.5: Time.cpp
// Member-function definitions for class Time.
#include <iostream>
#include <iomanip>
#include <stdexcept>
#include "Time.h" // include definition of class Time from Time.h
using namespace std;

// Time constructor initializes each data member
Time::Time( int hour, int minute, int second )
{
   setTime( hour, minute, second ); // validate and set time
} // end Time constructor

// set new Time value using universal time
void Time::setTime( int h, int m, int s )
{
   setHour( h ); // set private field hour
   setMinute( m ); // set private field minute
   setSecond( s ); // set private field second
} // end function setTime

// set hour value
void Time::setHour( int h )
{
   if ( h >= 0 && h < 24 )
      hour = h;
   else
      throw invalid_argument( "hour must be 0-23" );
} // end function setHour

// set minute value
void Time::setMinute( int m )
{
   if ( m >= 0 && m < 60 )
      minute = m;
   else
      throw invalid_argument( "minute must be 0-59" );
} // end function setMinute
```

图 9.5 | Time 类的成员函数定义。（第 1 部分，共 2 部分）。

```cpp
// set second value
void Time::setSecond( int s )
{
   if ( s >= 0 && s < 60 )
      second = s;
   else
      throw invalid_argument( "second must be 0-59" );
} // end function setSecond

// return hour value
unsigned int Time::getHour() const
{
   return hour;
} // end function getHour

// return minute value
unsigned int Time::getMinute() const
{
   return minute;
} // end function getMinute

// return second value
unsigned int Time::getSecond() const
{
   return second;
} // end function getSecond

// print Time in universal-time format (HH:MM:SS)
void Time::printUniversal() const
{
   cout << setfill( '0' ) << setw( 2 ) << getHour() << ":"
        << setw( 2 ) << getMinute() << ":" << setw( 2 ) << getSecond();
} // end function printUniversal

// print Time in standard-time format (HH:MM:SS AM or PM)
void Time::printStandard() const
{
   cout << ( ( getHour() == 0 || getHour() == 12 ) ? 12 : getHour() % 12 )
        << ":" << setfill( '0' ) << setw( 2 ) << getMinute()
        << ":" << setw( 2 ) << getSecond() << ( hour < 12 ? " AM" : " PM" );
} // end function printStandard
```

图 9.5 | Time 类的成员函数定义。（第 2 部分，共 2 部分）。

在图 9.5 中，构造函数的第 12 行使用传递给构造函数的值（或默认值）调用成员函数 setTime。函数 setTime 调用 setHour 以确保 hour 提供的值在 0-23 范围内，然后调用 setMinute 和 setSecond 以确保 minute 和 second 的值均在 0-59 范围内。如果收到超出范围的参数，函数 setHour（第 24-30 行）、setMinute（第 33-39 行）和 setSecond（第 42-48 行）都会抛出异常。

图 9.6 中的函数 main 初始化了五个 Time 对象——一个在隐式构造函数调用中将所有三个参数都默认化（第 10 行），一个指定了一个参数（第 11 行），一个指定了两个参数（第 12 行），一个指定了三个参数（第 13 行），还有一个指定了三个无效参数（第 38 行）。程序以世界时和标准时格式显示每个对象。对于 Time 对象 t5（第 38 行），程序显示一条错误消息，因为构造函数参数超出范围。

```cpp
// Fig. 9.6: fig09_06.cpp
// Constructor with default arguments.
#include <iostream>
#include <stdexcept>
#include "Time.h" // include definition of class Time from Time.h
using namespace std;

int main()
{
   Time t1; // all arguments defaulted
   Time t2( 2 ); // hour specified; minute and second defaulted
   Time t3( 21, 34 ); // hour and minute specified; second defaulted
   Time t4( 12, 25, 42 ); // hour, minute and second specified

   cout << "Constructed with:\nt1: all arguments defaulted\n ";
   t1.printUniversal(); // 00:00:00
   cout << "\nt1: ";
   t1.printStandard(); // 12:00:00 AM

   cout << "\nt2: hour specified; minute and second defaulted\n ";
   t2.printUniversal(); // 02:00:00
   cout << "\nt2: ";
   t2.printStandard(); // 2:00:00 AM

   cout << "\nt3: hour and minute specified; second defaulted\n ";
   t3.printUniversal(); // 21:34:00
   cout << "\nt3: ";
   t3.printStandard(); // 9:34:00 PM

   cout << "\nt4: hour, minute and second specified\n ";
   t4.printUniversal(); // 12:25:42
   cout << "\nt4: ";
   t4.printStandard(); // 12:25:42 PM

   // attempt to initialize t6 with invalid values
   try
   {
      Time t5( 27, 74, 99 ); // all bad values specified
      // end try
   }
   catch ( invalid_argument &e )
   {
      cerr << "\nException while initializing t5: " << e.what() << endl;
   } // end catch
} // end main
```

图 9.6 | 带默认参数的构造函数。（第 1 部分，共 2 部分）。

```
Constructed with:
t1: all arguments defaulted
00:00:00
12:00:00 AM
t2: hour specified; minute and second defaulted
02:00:00
2:00:00 AM
t3: hour and minute specified; second defaulted
21:34:00
9:34:00 PM
t4: hour, minute and second specified
12:25:42
12:25:42 PM
Exception while initializing t5: hour must be 0-23
```

图 9.6 | 带默认参数的构造函数。（第 2 部分，共 2 部分）。

## 关于 Time 类的 Set 和 Get 函数及构造函数的说明

Time 类的 set 和 get 函数在整个类体中被调用。特别是，函数 setTime（图 9.5 的第 16–21 行）调用函数 setHour、setMinute 和 setSecond，而函数 printUniversal 和 printStandard 分别在第 71–72 行和第 78–80 行调用函数 getHour、getMinute 和 getSecond。在每种情况下，这些函数本可以直接访问类的私有数据。但是，考虑将时间的表示从三个 int 值（在四字节 int 的系统上需要 12 字节内存）更改为一个表示自午夜以来经过的总秒数的 int 值（只需要 4 字节内存）。如果我们做出这样的更改，只有直接访问私有数据的函数体才需要更改——特别是 hour、minute 和 second 的各个 set 和 get 函数。无需修改函数 setTime、printUniversal 或 printStandard 的函数体，因为它们不直接访问数据。以这种方式设计类可以降低在更改类的实现时出现编程错误的可能性。

同样，Time 构造函数可以编写为包含函数 setTime 中适当语句的副本。这样做可能稍微高效一些，因为消除了对 setTime 的额外调用。但是，在多个函数或构造函数中重复语句会使更改类的内部数据表示变得更加困难。让 Time 构造函数调用 setTime，并让 setTime 调用 setHour、setMinute 和 setSecond，使我们能够将验证 hour、minute 或 second 的代码更改限制在相应的 set 函数中。这降低了在更改类的实现时出现错误的可能性。

### 软件工程观察 9.6

如果类的某个成员函数已经提供了类的构造函数（或其他成员函数）所需的全部或部分功能，则从构造函数（或其他成员函数）调用该成员函数。这简化了代码的维护，并在修改代码实现时降低了出错的可能性。一般规则：避免重复代码。

