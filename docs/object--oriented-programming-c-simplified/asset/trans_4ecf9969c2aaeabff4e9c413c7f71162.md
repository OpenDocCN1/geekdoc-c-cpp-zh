

输出：
Burfi has mawa as one of its main ingredient
Kajukatli does not have mawa as one of its main ingredient
Jalebee does not have mawa as one of its main ingredient
Rasgulla does not have mawa as one of its main ingredient

解释：类 Sweet 声明了一个纯虚函数 mawastatus。任何继承此类的类都必须重定义此函数，并说明它们是否将 mawa 作为主要成分之一。此类 Sweet 被 4 个不同的类继承，即 Burfi、Kajukatli、Jalebee 和 Rasgulla。每个类都提供了函数 mawastatus 的实现。在 main 中，我们创建了一个类 Sweet 类型的指针数组 ptr。我们还创建了 4 个派生类的对象。在指针数组 ptr 中，我们分配这些对象的地址。

```cpp
Burfi B;
Kajukatli k;
Jalebee J;
Rasgulla R;
Sweet *ptr[4]={&B,&k,&J,&R};
```

在 for 循环中，当我们使用指针数组 ptr 调用函数 mawastatus 时，将调用每个类各自的 mawastatus 函数。

## 10.8 对象切片

对象切片是指当将派生类对象赋值给基类对象时，移除对象中派生部分的过程。仅将基类数据复制到派生类对象。请考虑以下两个类：

```cpp
class A
{
public :
int Ax, Ay;
};
class B :public A
{
public :
int Bx;
};
```

通过继承，类 A 的公共数据成员 Ax 和 Ay 被复制到类 B。当在 main 中我们这样写时：

```cpp
B b1; A a1;
a1=b1;
```

仅将对象 b1 中从类 A 继承的数据成员赋值给对象 a1。对象 b1 的数据成员 Bx 未被复制。也就是说，我们说对象 b1 被切片了。

```cpp
/*PROG 10.26 DEMO OF OBJECT SLICING VER 1*/
#include <iostream.h>
#include <conio.h>
class demo
{
public :
void show_demo( )
{
cout << "Hello from show of demo" << endl;
}
};
class der_demo :public demo
{
public :
void show_der( )
{
cout << "Hello from show of der_demo" << endl;
}
};
void main( )
{
clrscr( );
demo d1;
der_demo d2;
d1=d2;
d1.show_der( );
getch( );
}
```

输出：
错误消息
'show_der' is not a member of 'demo'

解释：在 main 函数中，当将派生类 der_demo 的对象 d2 赋值给基类 demo 的对象 d1 时，仅将基类的继承部分赋值给 d1。虽然函数通常不是对象的一部分，但一个类的函数可以从该类的对象或派生类的对象中调用。在这里，从 d1 我们无法调用派生类的函数 show_der。

```cpp
/*PROG 10.27 DEMO OF OBJECT SLICING VER 2*/
#include <iostream.h>
#include <conio.h>
class demo
{
public :
    int bx,by;
    demo(int x,int y)
    {
        bx=x;
        by=y;
    }
    demo() {}
};
class der_demo :public demo
{
public :
    int dx;
    der_demo(int x,int y,int z) :demo(x,y),dx(z)
    {
    }
};
void main( )
{
    clrscr( );
    der_demo d2(10,20,30);
    demo d1;
    d1=d2;
    cout << "d1.bx = " << d1.bx << "d1.by = " << d1.dx;
    getch( );
}
```

输出：
错误消息
error: 'dx' is not a member of demo

解释：类 demo 包含两个数据成员 bx 和 by，而 der_demo 只有一个数据成员 dx。当在 main 中我们写 d1=d2 时，仅将继承的数据成员 bx 和 by 赋值给对象 d1。来自 d2 的数据成员 dx 未被赋值给 d1。实际上，对象 d2 被切片了。因此，你无法从 demo 类的对象中调用 dx。

## 10.9 关于虚函数的一些事实

```cpp
/*PROG 10.28 CALLING VIRTUAL FUNCTION EXPLICITLY */
#include <iostream.h>
#include <conio.h>
class first
{
public :
virtual void show( )
{
cout << "In show of first" << endl;
}
};
class second :public first
{
public :
void show( )
{
cout << "In show of second" << endl;
}
};
void main( )
{
clrscr( );
first f;
f.show( );
second s;
s.show( );
getch( );
}
```

输出：
In show of first
In show of second

解释：该程序的基本目的是简单地展示，可以使用类的对象显式调用虚函数。虚函数机制仅在对象指针的情况下起作用。

```cpp
/*PROG 10.29 PURE VIRTUAL FUNCTION CAN HAVE BODY */
#include <iostream.h>
#include <conio.h>
class first
{
public :
virtual void show( ) = 0
{
cout<<"In show of first"<<endl;
}
};
class second :public first
{
public :
void show( )
{
cout<<"In show of second"<<endl;
}
};
void main( )
{
clrscr( );
first *ptr = new second;
ptr->show( );
getch( );
}
```

**输出：**
In show of second

**解释：** 该程序的唯一目的是展示，纯虚函数可以有函数体，但无论如何都无法使用这个函数体。

```cpp
/*PROG 10.30 CALLING VIRTUAL FUNCTION FROM CONSTRUCTION VER 1*/
#include <iostream.h>
#include <conio.h>
class first
{
public :
virtual void silly( )
{
    cout<<"Hello from silly of first"<<endl;
}
first()
{
    silly();
}
};
class second : public first
{
public :
void silly( )
{
    cout<<"Hello from silly of second"<<endl;
}
};
void main( )
{
    clrscr( );
    (new second);
    getch( );
}
```

输出：
Hello from silly of first

解释：在上述程序中，当创建 second 类的对象时，首先调用 first 类的构造函数，然后调用 second 类的构造函数。在 first 类中，我们正在调用函数 silly()，该函数已在派生类 second 中被重写。由于派生类 second 将在其构造函数被调用时构造，此时编译器对 second 类中存在的 silly 函数一无所知。因此，调用的是基类 first 版本的 silly。

```cpp
/*PROG 10.31 CALLING VIRTUAL FUNCTION FROM CONSTRUCTOR VER 2*/
#include <iostream.h>
#include <conio.h>

class first
{
public :
virtual void silly( )
{
    cout<<"Hello from of first"<< endl;
}
first()
{
    silly();
}
};
class second :public first
{
public :
    second()
    {
        silly();
    }
    void silly( )
    {
        cout<<"Hello from silly of second"<< endl;
    }
};
void main( )
{
    clrscr( );
    second s;
    getch( );
}
```

输出：
Hello from of first
Hello from silly of second

解释：从程序中可以清楚地看出，我们正在从两个类的构造函数中调用 silly 函数。first 类的 silly 从 first 类的构造函数中被调用。由于 silly 在 second 类中定义，并从其构造函数中调用，因此也会调用 second 类的 silly。我们只是遵循了继承中构造函数的正常调用顺序。

## 10.10 虚析构函数

在 C++ 中不存在虚构造函数的概念，但可以有虚析构函数。在构造函数和析构函数的正常调用序列中，它们遵循之前讨论过的基本规则，即，基类的构造函数首先被调用，派生类的析构函数首先被调用，即使基类中的析构函数是虚函数。请参阅下面的程序以便更好地理解。

```cpp
/*PROG 10.32 DEMO OF VIRTUAL DESTRUCTOR VER 1*/

#include <iostream.h>
#include <conio.h>

class first
{
public :
first()
{
cout << "First con called" << endl;
}
virtual ~first()
{
cout << "First des called" << endl;
}
};

class second : public first
{
char *ptr;
public :
second()
{
ptr=new char[10];
cout << "Second con called" << endl;
}
~second()
{
cout << "Second des called" << endl;
delete ptr;
}
};

void main()
{
clrscr();
second s;
getch();
}
```

```text
OUTPUT :
(First run)
First con called
Second con called
Press (Alt+F5) to see the function of virtual destructor which are given below :
First con called
Second con called
Second des called
First des called
```

**解释：** 输出很容易理解。请注意，析构函数是虚函数，但输出符合我们的预期。基类的构造函数首先被调用，派生类的析构函数首先被调用。

我们之前已经看到，虚函数机制仅在指针的情况下起作用。虚析构函数也是如此。但在告诉你虚析构函数的实际用途之前，我们按如下所示修改上面的程序（此处省略了构造函数）。

```cpp
/*PROG 10.33 DEMO OF VIRTUAL DESTRUCTOR VER 2*/
#include <iostream.h>
#include <conio.h>
class first
{
public :
~first( )
{
cout<<"first des called"<< endl;
}
};
class second : public first
{
char *ptr;
public :
~second( )
{
cout<<"Second des called"<< endl;
}
};
void main( )
{

