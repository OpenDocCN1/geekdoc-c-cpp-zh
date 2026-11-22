

## PROG 9.3 单层继承演示 版本 3

```cpp
#include <iostream.h>
#include <conio.h>
class super
{
 int sup_a;
 public :
 void sup_input(int x)
 {
 sup_a=x;
 }
 void sup_show( )
 {
 cout<<"sup_a="<<sup_a<<endl;
 }
};
class sub :public super
{
};
void main( )
{
 int i ;
 clrscr( );
 sub o1;
 cout<<"Enter a data member for class super :=";
 cin>>i;
 o1.sup_input(i);
 o1.sup_show( );
 getch( );
}
```

### 输出

Enter a data member for class super := 1345
sup_a=1345

### 解释

类 super 包含一个私有数据成员 sup_a 和两个公共成员函数 sup_input 和 sup_show，分别用于输入并赋值给 sup_a 以及显示 sup_a 的值。当类 sub 以公有方式继承时，只有公有数据成员会被复制，并且在派生类中也变为公有，如前所述。但请记住，私有数据成员永远不会被继承，因此 sup_a 不会被复制到类 sub 中。在 main 函数中，我们通过类 sub 的对象调用 sup_input 和 sup_show 两个函数。

## PROG 9.4 单层继承演示 版本 4

```cpp
#include <iostream.h>
#include <conio.h>
class super
{
    int sup_a;
public :
    void sup_input(int x)
    {
        sup_a = x;
    }
    void sup_show()
    {
        cout<<"sup_a="<<sup_a<<endl;
    }
};
class sub :public super
{
    int sub_a;
public :
    void sub_input(int x)
    {
        sub_a=x;
    }
    void sub_show()
    {
        cout<<"sub_a="<<sub_a<<endl;
    }
};
void main()
{
    int i,j;
    clrscr();
    sub o1;
    cout<<"Enter the data member of super class i :=";
    cin>>i;
    cout<<"Enter the data member of sub class j :=";
    cin>>j;
    o1.sup_input(i);
    o1.sub_input(j);
    o1.sup_show();
    o1.sub_show();
    getch();
}
```

### 输出

Enter the data member of super class i := 123
Enter the data member of sub class j := 134
sup_a=123
sub_a=134

### 解释

在之前的所有程序中，类 sub 都是空的。但在这里，我们有一个公有数据成员 sub_a 和两个用于输入和显示的函数。在类 sub 中继承类 super 后，类 sub 总共有 4 个公有成员函数：

- 两个是它自己的。
- 两个继承自类 super。

类 sub 还有一个私有数据成员 sub_a。在 main 函数中，所有 4 个函数都由子类的对象调用。

## PROG 9.5 单层继承演示 版本 5

```cpp
#include <iostream.h>
#include <conio.h>
class super
{
int sup_a;
public :
void sup_input(int x)
{
sup_a=x;
}
void sup_show()
{
cout<<"sup_a="<<sup_a<<endl;
}
};
class sub:public super
{
int sub_a;
public :
void sub_input(int x)
{
 sup_input(x*2);
 sub_a=x;
}
void sub_show()
{
 sup_show();
 cout<<" sub_a="<<sub_a<<endl;
}
void main()
{
 int i;
 clrscr();
 sub o1;
 cout<<"Enter the data member :=";
 cin>>i;
 o1.sub_input(i);
 o1.sub_show();
 getch();
}
```

### 输出

Enter the data member := 145
sup_a=290
sub_a=145

### 解释

在 main 函数中，我们只调用了子类的函数。函数 sup_input 是从 sub_input 中以 x*2 作为参数调用的。同样，sup_show 也是从类 sub 中被调用的。因此，当 sub_input 从 main 中以 int 类型的值 'i' 被调用时，它被收集在变量 x 中，基类函数 sup_input 被以值 2*145（290）调用，并将其赋给超类的 sup_a。当控制权返回 sup_input 函数时，值 x 被赋给 sub_a。当 sup_show 被调用时，它在其函数体中首先调用 sup_show。当函数 sub_show 在显示 sup_a 的值后返回时，函数 sup_show 显示 sub_a 的值。

## PROG 9.6 单层继承演示 版本 6

```cpp
#include <iostream.h>
#include <conio.h>
class super
{
int sup_a;
public :
void sup_input()
{
cout << "ENTER THE VALUE FOR SUP_A" << endl;
cin >> sup_a;
}
void sup_show()
{
cout << "Sup_a=" << sup_a << endl;
}
};
class sub : public super
{
int sub_a;
public :
void sub_input()
{
sup_input();
cout << "Enter the value for sub_a" << endl;
cin >> sub_a;
}
void sub_show()
{
sup_show();
cout << "Sub_a=" << sub_a << endl;
}
};
void main()
{
clrscr();
sub obj;
obj.sub_input();
obj.sub_show();
getch();
}
```

### 输出

ENTER THE VALUE FOR SUP_A
34
Enter the value for sub_a
45
Sup_a=34
Sub_a=45

### 图 9.4. 程序 9.6 的输出屏幕

![](img/c847567204fa5bd1eb37c1263c328704_425_0.png)

### 解释

该程序与前一个程序类似，唯一的改变是，在两个类的输入函数中，我们通过键盘从用户处获取输入，而不是向数据成员赋固定值。

## PROG 9.7 单层继承演示 版本 7

```cpp
#include <iostream.h>
#include <conio.h>

class super
{
 int sup_a;
public :
 void sup_input(int x)
 {
 sup_a=x;
 }
 void sup_show()
 {
 cout<<"sup_a="<<sup_a<<endl;
 }
};
class sub :public super
{
 int sub_a;
public :
 void sub_input(int x, int y)
 {
 sup_input(y);
 sub_a=x;
 }
 void sub_show()
 {
    sup_show();
    cout << " sub_a = " << sub_a << endl;
 }
};
void main()
{
    clrscr();
    sub obj;
    obj.sub_input(20,50);
    obj.sub_show();
    getch();
}
```

### 输出

sup_a=50
sub_a = 20

### 解释

在之前的程序中，我们操作了 x 的值并将其传递给类 super 的输入函数。但在这里，在 sub_input 函数中，我们获取了两个输入：一个用于超类，一个用于自身。任一值都可以以任一方式使用。在这里，当 sub_input 函数以 20 和 50 被调用时，它们分别被收集在 x 和 y 中。在 sub_input 函数中，y 的值被传递给 sup_input 函数，x 的值被赋给 sub_a。随后，我们使用 sub_show 函数显示这些值。

## PROG 9.8 单层继承演示 版本 8

```cpp
#include <iostream.h>
#include <conio.h>
class super
{
    int sup_a;
public:
    void input(int x)
    {
        sup_a=x;
    }
    void show()
    {
        cout<<"sup_a="<<sup_a<<endl;
    }
};
class sub:public super
{
int sub_a;
public :
void input(int x)
{
sub_a=x;
}
void show( )
{
cout<<"sub_a="<<sub_a<<endl;
}
};
void main( )
{
clrscr( );
sub obj;
obj.input(40);
obj.show( );
getch( );
}
```

### 输出

sub_a=40

### 解释

在这里，两个类具有相同的函数签名，因此优先权给予派生类。所以将调用派生类的 input 和 show。

## PROG 9.9 单层继承演示 版本 9

```cpp
#include <iostream.h>
#include <conio.h>
class super
{
protected :
void show( )
{
cout<<"Hello from super"<<endl;
}
};
class sub:public super
{
};
void main( )
{
    clrscr( );
    sub obj;
    obj.show( );
    getch( );
}
```

### 输出

ERROR :'show' cannot access protected member declared in class 'super'

### 图 9.5. 显示错误消息

![](img/c847567204fa5bd1eb37c1263c328704_428_0.png)

### 解释

在公有继承中，基类的受保护成员在派生类中被继承并保持受保护状态。受保护成员不能在类外部使用，类似于私有成员。因此会出现此错误。

## PROG 9.10 单层私有继承演示 版本 1

```cpp
#include <iostream.h>
#include <conio.h>
class super
{
public :
    void sup_show()
    {
        cout<< "Hello from super"<< endl;
    }
};
class sub:private super
{
};
void main()
{
    clrscr();
    sub obj;
    obj.sup_show();
    getch();
}
```

### 输出

ERROR :'sup_show' cannot access public member declared in class 'super'.

### 解释

在私有继承中，所有公有成员（数据和函数）对派生类来说都变为私有。由于类 super 的 sup_show 在子类中变为私有，因此无法在类外部访问。

## PROG 9.11 单层私有继承演示 版本 2

```cpp
#include <iostream.h>
#include <conio.h>
class super
{
public :
    void sup_show()
    {
        cout<< "Hello from super"<< endl;
    }
};
class sub:private super
{
public :
    void sub_show()
    {
        sup_show ();
        cout << "Hello from sub" << endl;
    }
};

void main ()
{
clrscr ();
sub obj;
obj.sub_show ();
getch ();
}
```

### 输出

Hello from super
Hello from sub

### 解释

继承的函数 sup_show 在类 sub 中变为私有。类 sub 定义了其自己的函数 sub_show。由于 sup_show 在类 sub 中是私有的，它可以在类 sub 的任何成员函数内部被调用。在 main 函数中，当我们通过类 sub 的对象调用 sub_show 时，函数定义首先调用超类的 sup_show 函数，然后执行其自身的函数体。

## PROG 9.12 单层私有继承演示 版本 3

```cpp
#include <iostream.h>
#include <conio.h>

class super
{
int num;
};

class sub : super
{
public :
void sub_show ()
{
cout << "num=" << num << endl;
}
};
```

