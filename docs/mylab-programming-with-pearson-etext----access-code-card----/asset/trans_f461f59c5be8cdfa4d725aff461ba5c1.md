

```
// Fig. 9.8: CreateAndDestroy.cpp
// CreateAndDestroy class member-function definitions.

#include <iostream>
#include "CreateAndDestroy.h" // include CreateAndDestroy class definition
using namespace std;

// constructor sets object's ID number and descriptive message
CreateAndDestroy::CreateAndDestroy( int ID, string messageString )
   : objectID( ID ), message( messageString )
{
   cout << "Object " << objectID << "   constructor runs   "
      << message << endl;
} // end CreateAndDestroy constructor

// destructor
CreateAndDestroy::~CreateAndDestroy()
{
   // output newline for certain objects; helps readability
   cout << ( objectID == 1 || objectID == 6 ? "\n" : "" );

   cout << "Object " << objectID << "   destructor runs   "
      << message << endl;
} // end ~CreateAndDestroy destructor
```

图 9.8 | CreateAndDestroy 类成员函数定义。

图 9.9 在全局作用域中首先定义对象 first（第 10 行）。其构造函数实际上在 main 中的任何语句执行之前被调用，其析构函数在程序终止时被调用，此时所有具有自动存储期的对象的析构函数都已运行。

```
// Fig. 9.9: fig09_09.cpp
// Order in which constructors and
// destructors are called.

#include <iostream>
#include "CreateAndDestroy.h" // include CreateAndDestroy class definition
using namespace std;

void create( void ); // prototype

CreateAndDestroy first( 1, "(global before main)" ); // global object

int main()
{
   cout << "\n\nMAIN FUNCTION: EXECUTION BEGINS" << endl;
   CreateAndDestroy second( 2, "(local automatic in main)" );
   static CreateAndDestroy third( 3, "(local static in main)" );

   create(); // call function to create objects

   cout << "\n\nMAIN FUNCTION: EXECUTION RESUMES" << endl;
   CreateAndDestroy fourth( 4, "(local automatic in main)" );
   cout << "\nMAIN FUNCTION: EXECUTION ENDS" << endl;
} // end main

// function to create objects
void create( void )
{
   cout << "\nCREATE FUNCTION: EXECUTION BEGINS" << endl;

   CreateAndDestroy fifth( 5, "(local automatic in create)" );
   static CreateAndDestroy sixth( 6, "(local static in create)" );
   CreateAndDestroy seventh( 7, "(local automatic in create)" );

   cout << "\nCREATE FUNCTION: EXECUTION ENDS" << endl;
} // end function create
```

对象 1 构造函数运行（main 之前的全局）

主函数：执行开始
对象 2 构造函数运行（main 中的局部自动）
对象 3 构造函数运行（main 中的局部静态）

create 函数：执行开始
对象 5 构造函数运行（create 中的局部自动）
对象 6 构造函数运行（create 中的局部静态）
对象 7 构造函数运行（create 中的局部自动）

create 函数：执行结束
对象 7 析构函数运行（create 中的局部自动）
对象 5 析构函数运行（create 中的局部自动）

主函数：执行恢复
对象 4 构造函数运行（main 中的局部自动）

主函数：执行结束
对象 4 析构函数运行（main 中的局部自动）
对象 2 析构函数运行（main 中的局部自动）

对象 6 析构函数运行（create 中的局部静态）
对象 3 析构函数运行（main 中的局部静态）

对象 1 析构函数运行（main 之前的全局）

图 9.9 | 构造函数和析构函数被调用的顺序。（第 2 部分，共 2 部分。）

主函数（第 12–23 行）声明了三个对象。对象 second（第 15 行）和 fourth（第 21 行）是局部对象，对象 third（第 16 行）是静态局部对象。每个对象的构造函数在执行到声明该对象的位置时被调用。对象 fourth 然后 second 的析构函数被调用——与它们的构造函数被调用的顺序相反——当执行到达 main 的末尾时。因为对象 third 是静态的，它存在直到程序终止。对象 third 的析构函数在全局对象 first 的析构函数之前被调用，但在所有其他对象被销毁之后。

create 函数（第 26–33 行）声明了三个对象——fifth（第 29 行）和 seventh（第 31 行）作为局部自动对象，sixth（第 30 行）作为静态局部对象。对象 seventh 然后 fifth 的析构函数被调用——与它们的构造函数被调用的顺序相反——当 create 终止时。因为 sixth 是静态的，它存在直到程序终止。sixth 的析构函数在 third 和 first 的析构函数之前被调用，但在所有其他对象被销毁之后。

## 9.8 Time 类案例研究：一个微妙的陷阱——返回指向私有数据成员的引用或指针

对对象的引用是对象名称的别名，因此可以用于赋值语句的左侧。在此上下文中，引用是一个完全可接受的左值，可以接收一个值。使用此功能的一种方法是让类的公共成员函数返回指向该类私有数据成员的引用。如果函数返回的引用被声明为 const，则该引用是不可修改的左值，不能用于修改数据。

图 9.10–9.12 的程序使用一个简化的 Time 类（图 9.10 和图 9.11）来演示通过成员函数 badSetHour（在图 9.10 的第 15 行声明，在图 9.11 的第 37–45 行定义）返回指向私有数据成员的引用。这样的引用实际上使对成员函数 badSetHour 的调用成为私有数据成员 hour 的别名！该函数调用可以以私有数据成员可用的任何方式使用，包括作为赋值语句中的左值，从而使类的客户端随意篡改类的私有数据。如果函数返回指向私有数据的指针，也会出现类似问题。

```
// Fig. 9.10: Time.h
// Time class declaration.
// Member functions defined in Time.cpp

#ifndef TIME_H
#define TIME_H

class Time
{
public:
   explicit Time( int = 0, int = 0, int = 0 );
   void setTime( int, int, int );
   unsigned int getHour() const;
   unsigned int &badSetHour( int ); // dangerous reference return
private:
   unsigned int hour;
   unsigned int minute;
   unsigned int second;
}; // end class Time

#endif
```

图 9.10 | Time 类声明。

```
// Fig. 9.11: Time.cpp
// Time class member-function definitions.
#include <stdexcept>
#include "Time.h" // include definition of class Time
using namespace std;

// constructor function to initialize private data; calls member function
// setTime to set variables; default values are 0 (see class definition)
Time::Time( int hr, int min, int sec )
{
   setTime( hr, min, sec ); // validate hour, minute and second
} // end Time constructor

// set values of hour, minute and second
void Time::setTime( int h, int m, int s )
{
   // validate hour, minute and second
   if ( ( h >= 0 && h < 24 ) && ( m >= 0 && m < 60 ) &&
      ( s >= 0 && s < 60 ) )
   {
      hour = h;
      minute = m;
      second = s;
   } // end if
   else
      throw invalid_argument(
         "hour, minute and/or second was out of range" );
} // end function setTime

// return hour value
unsigned int Time::getHour()
{
   return hour;
} // end function getHour

// poor practice: returning a reference to a private data member.
unsigned int &Time::badSetHour( int hh )
{
   if ( hh >= 0 && hh < 24 )
      hour = hh;
   else
      throw invalid_argument( "hour must be 0-23" );
   return hour; // dangerous reference return
} // end function badSetHour
```

图 9.11 | Time 类成员函数定义。

图 9.12 声明 Time 对象 t（第 10 行）和引用 hourRef（第 13 行），该引用由调用 t.badSetHour(20) 返回的引用初始化。第 15 行显示别名 hourRef 的值。这显示了 hourRef 如何打破类的封装——main 中的语句不应该访问类的私有数据。接下来，第 16 行使用别名将 hour 的值设置为 30（一个无效值），第 17 行显示函数 getHour 返回的值，以表明将值赋给 hourRef 实际上修改了 Time 对象 t 中的私有数据。最后，第 21 行将 badSetHour 函数调用本身用作左值，并将（另一个无效值）赋给函数返回的引用。第 26 行再次显示函数 getHour 返回的值，以表明将值赋给第 21 行的函数调用结果修改了 Time 对象 t 中的私有数据。

### 软件工程观察 9.7

返回指向私有数据成员的引用或指针打破了类的封装，并使客户端代码依赖于类的数据表示。在某些情况下，这样做是合适的——我们将在第 10.10 节构建自定义 Array 类时展示一个这样的示例。

```
// Fig. 9.12: fig09_12.cpp
// Demonstrating a public member function that
// returns a reference to a private data member.
#include <iostream>
#include "Time.h" // include definition of class Time
using namespace std;

int main()
{
   Time t; // create Time object

   // initialize hourRef with the reference returned by badSetHour
   int &hourRef = t.badSetHour( 20 ); // 20 is a valid hour

   cout << "Valid hour before modification: " << hourRef;
   hourRef = 30; // use hourRef to set invalid value in Time object t
   cout << "\nInvalid hour after modification: " << t.getHour();

   // Dangerous: Function call that returns
   // a reference can be used as an lvalue!
   t.badSetHour( 12 ) = 74; // assign another invalid value to hour

   cout << "\n\n" << "POOR PROGRAMMING PRACTICE!!!!!!!" << "\n"
      << "t.badSetHour( 12 ) as an lvalue, invalid hour: "
      << t.getHour()
      << "\n" << "\n";
} // end main
```

修改前的有效小时：20
修改后的无效小时：30
****************************************
糟糕的编程实践!!!!!!!
t.badSetHour( 12 ) 作为左值，无效小时：74
****************************************

图 9.12 | 返回指向私有数据成员的引用的公共成员函数。

