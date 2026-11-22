

输出：
num = 15
num = 20
num = 45
num = 30

说明：请注意我们如何初始化对象数组。

```
demo d[] = {
           demo(15),
           demo(20),
           demo(45),
           demo(30),
         };
```

每次调用 demo(x)（x 可以是任意 int 值）都会通过调用默认构造函数在数组中创建一个对象。sizeof(d) 返回数组的总大小，sizeof(demo) 返回一个对象的大小。用前者除以后者即可得到数组中对象的数量。随后我们使用 show( ) 函数显示所有对象的 num 值。

```
/* PROG 7.12 INITIALIZING ARRAY OF OBJECTS VER 2 */
#include <iostream.h>
#include <conio.h>
#include <string.h>

class demo
{
    char name[20];

public :
    demo(char s[20])
    {
        strcpy(name, s);
    }

    void show( )
    {
        cout<<name<<endl;
    }
};
```

```
void main( )
{
    demo d[ ]={
        demo("Prof.RR Sedamkar"),
        demo("Mr.Hari Mohan"),
        demo("Mr.Deshmuhk"),
        demo("Mr.Bharat"),
        demo("Mr.Joshi"),
    };

    clrscr( );
    const int x= sizeof(d)/sizeof(demo);
    for(int i=0;i<x;i++ )
        d[i].show( );
    getch( );
}
```

说明：该程序与前一个程序类似，区别在于我们使用了字符串而非整型数据。

## 7.4 拷贝构造函数

拷贝构造函数用于从另一个对象声明并初始化一个对象。每当出现类似 demo d2 = d1 的语句时（假设 demo 是类名，d1 是 demo 类的已声明对象），就会调用类中定义的拷贝构造函数。当有两个对象（假设为 d1 和 d2），如果我们写 d2 = d1，则会将 d1 的所有成员复制到 d2，但不会调用拷贝构造函数。这只是同一类型对象之间的简单赋值，但当你希望做的不仅仅是将一个对象复制到另一个对象时，可以使用拷贝构造函数。对于类 demo，拷贝构造函数的写法如下：

```
demo (demo &d)
{
    // copy constructor
}
```

为了便于理解，这里提供几个示例程序。

```
/*PROG 7.13 DEMO OF COPY CONSTRUCTOR VER 1*/
#include <iostream.h>
#include <conio.h>
class demo
{
int data;
public :
demo( )
{
data = 200;
cout << "Default constructor is called\n";
}
demo(int x)
{
data = x;
}
demo (demo &d)
{
data = d.data;
cout << "copy constructor is called\n";
}
void show( )
{
cout << "data = " << data << endl;
}
};
void main( )
{
clrscr( );
demo d1(300);
demo d2 = d1;
demo d3;
d3 = d2;
demo d4 = demo (d3);
d1.show( );
d2.show( );
d3.show( );
d4.show( );
getch( );
}
```

输出：
拷贝构造函数被调用
默认构造函数被调用
拷贝构造函数被调用
data=300
data=300
data=300
data=300

说明：声明和定义

```
demo (demo & d)
{
    data = d.data;
    cout << "copy constructor is called \n";
}
```

这是一个拷贝构造函数。当我们在 main 函数中写 demo d2 = d1; 时，会调用拷贝构造函数，如上所述，用于声明对象 d2 并将其初始化为 d1。这里它将对象 d1 的 data 值复制到对象 d2 的 data 值。对象是按引用传递而非按值传递，也就是说，如果你按如下方式编写拷贝构造函数：

```
demo (demo d)
{
    data = - d.data;
    cout << "copy constructor is called \n";
}
```

编译器会显示错误消息“非法拷贝构造函数”。对象始终按引用而非按值作为参数传递给拷贝构造函数的原因如下（假设拷贝构造函数中未写 &）：当我们写 demo d2=d1 时，它会调用拷贝构造函数并将 d1 作为参数传递给它。当拷贝构造函数将 d1 作为参数接收时，它看起来像 demo d=d1，这意味着从 d1 声明并初始化对象 d，这将再次调用拷贝构造函数。因此会发生递归调用，所有系统内存都将在对象创建中被耗尽。编译器不会允许这种情况。当我们像这样按引用接收参数时，不会创建对象的副本，只会传递一个引用，从而避免了对象的创建。

如果写出语句 demo d2 (d1)，也会调用拷贝构造函数并将对象 d2 初始化为 d1。通过拷贝构造函数进行初始化的过程称为拷贝初始化。请注意，在上述程序中，当我们简单地写 d2 = d1 时，它不会调用拷贝构造函数，而是在内部调用重载的赋值（=）运算符来复制 d1 和 d2 的成员（指针成员除外）。

## 将调用拷贝构造函数的情况

调用拷贝构造函数的情况主要有 4 种：

- 1. 当新对象初始化为同一类的对象时。
- 2. 当对象按值传递给函数时。
- 3. 当对象从函数按值返回时。
- 4. 当编译器生成临时对象时。

当对象按值传递给函数或从函数按值返回时，会调用拷贝构造函数。如果类中未显式创建拷贝构造函数，编译器总是会提供一个。为了证明这一点，我们修改上述程序并添加一个友元函数，该函数将一个对象的数据复制到另一个对象并返回该对象。

请参见下面的程序：

```
/*PROG 7.14 DEMO OF COPY CONSTRUCTOR VER 2 */
#include <iostream.h>
#include <conio.h>
class demo
{
int data;
public :
demo( )
{
data = 200;
cout << "Default constructor is called" << endl;
}
demo(int x)
{
data = x;
}
demo(demo & d)
{
data = d.data;
cout << "Copy constructor is called" << endl;
}
friend demo copy(demo d)
{
demo temp;
temp.data = d.data;
return temp;
}
}
```

```
void demo::show()
{
    cout << "data = " << data << endl;
}

void main()
{
    clrscr();
    demo d1(300);
    demo d2=d1;
    demo d3 = copy(d1);
    d1.show();
    d2.show();
    d3.show();
    getch();
}
```

输出：
拷贝构造函数被调用
拷贝构造函数被调用
默认构造函数被调用
拷贝构造函数被调用
data = 300
data = 300
data = 300

说明：在该程序中，我们编写了一个拷贝构造函数和一个名为 copy 的友元函数。函数 copy 以按值传递的对象作为参数，将数据复制到另一个对象并返回该对象。在 main 中，当 demo d1 (300); 执行时，它会调用单参数构造函数并将对象 d1 的 data 设置为 200。当 demo d2 = d1; 执行时，会调用拷贝构造函数，d2 的 data 等于 d1 的 data。现在需要理解的重要一点是。当 demo d3 = copy (d1); 执行时，由于我们写了 demo d3 = ，因此会调用拷贝构造函数。由于我们在函数 copy 中按值传递 d1，因此会调用拷贝构造函数。在函数 copy 内部，创建了临时对象（temp），这会调用默认构造函数，最后我们按值写出对象 temp，因此会再次调用拷贝构造函数。如果我做一个小改动，不写 demo d3 = copy (d1); 而改为写：

```
demo d3;
d3 = copy(d1);
```

构造函数调用顺序如下：

- 1. 对于 demo d3，将调用默认构造函数。
- 2. 我们按值发送 d1，将调用拷贝构造函数。
- 3. 在函数中 demo temp; 会导致调用默认构造函数。
- 4. return temp 会导致调用拷贝构造函数。

## 7.5 对象的动态初始化

对象的动态初始化简单来说，就是在程序运行时通过从用户处获取值，动态地为类的数据成员赋值。我们在一些程序中见过此类示例，但当时不熟悉这个实际术语。

现在，下面给出几个详细说明此概念的程序。

```
/*PROG 7.15 DYNAMIC INITIALIZATION OF OBJECT VER 1*/
#include <iostream.h>
#include <conio.h>
class Ipod
{
 int price;
 int capacity;
 public :
 Ipod( )
 {
 cout<<"Enter the price of Ipod"<<endl;
 cin>>price;
 cout<<"Enter the memory capacity in MB"<<endl;
 cin>>capacity;
 }
 void display( )
 {
 cout<<"Price="<<price<<endl;
 cout<<"Capacity="<<capacity<<"MB"<<endl;
 }
};
void main( )
{
 clrscr( );
 Ipod ip1;
 ip1.display( );

