

## /*PROG 10.21 纯虚函数演示 版本 4*/

```cpp
#include <iostream.h>
#include <conio.h>
class first
{
public :
void virtual show( )=0;
};
class second :public first
{
public :
void show( )
{
cout << "Show of second" << endl;
}
};
class third :public first
{
public :
void show( )
{
cout << "Show of third" << endl;
}
};
void main( )
{
clrscr( );
second s;
third t;
int i;
first & fre1 = s;
first & fre2 = t;
fre1.show( );
fre2.show( );
getch( );
}
```

### 输出:
Show of second
Show of third

### 说明:
该程序与前一个程序类似，不同之处在于，我们没有使用指针，而是创建了两个 first 类类型的引用变量，并在其中分别赋值为 second 类和 third 类的引用对象，如下所示：
first & fre1 = s;
first & fre2 = t;
因此，当执行 fre1.show( ) 时，会调用 second 类的 show 函数；当执行 fre2.show( ) 时，会调用 third 类的 show 函数。

## /*PROG 10.22 纯虚函数演示 版本 5 */

```cpp
#include <iostream.h>
#include <conio.h>
class first
{
public :
void virtual show( )=0;
void disp( )
{
cout << "Display of first" << endl;
}
virtual void silly( )
{
cout << "Silly of first" << endl;
}
};
class second : public first
{
public :
void show( )
{
cout << "Show of second" << endl;
}
void disp( )
{
cout << "Display of second" << endl;
}
};
class third : public first
{
public :
void show( )
{
    cout << "Show of third" << endl;
}
void silly( )
{
    cout << "silly of third" << endl;
}
};
void main( )
{
    clrscr( );
    second s;
    third t;
    int i;
    first *ptr[] = { &s, &t };
    for(i = 0; i < 2; i++ )
    {
        ptr[i]->show( );
        ptr[i]->silly( );
        ptr[i]->disp( );
    }
    getch( );
}
```

### 输出:
Show of second
Silly of first
Display of first
Show of third
silly of third
Display of first

### 说明:
该程序表明，除了创建纯虚函数将类设为抽象类之外，在抽象类中也可以编写普通函数。在 first 类中有三个函数：

- (a) show( ) 是纯虚函数，
- (b) disp( ) 是普通函数
- (c) silly( ) 是虚函数。

second 类提供了 show 函数的实现，并重写了 disp 函数。

third 类也提供了 show 函数的实现，并重写了 first 类中的 silly 函数。

在 main 函数中，我们将 second 类和 third 类对象的地址赋给 first 类指针数组，如下所示：

```cpp
first * ptr [] = { &s, &t};
```

在 for 循环中，当 i=0 时，ptr[0] 指向 second 类类型的对象，此时对以下函数的调用：

```cpp
ptr[0]->show ();
ptr[0]->silly ();
ptr[0]->disp ();
```

将调用 second 类的 show 函数，这从代码中很明显。silly 在 first 类中是虚函数，但在 second 类中未被重写，因此将调用 first 类的 silly 函数。disp 在 second 类中未被重写，且 disp 在 first 类中不是虚函数，因此将调用 first 类的 disp 函数。

现在当 i = 1 时，ptr[1] 指向 third 类类型的对象。对于以下函数调用：

```cpp
ptr[1]->show ();
ptr[1]->silly ();
ptr[1]->disp ();
```

将调用 third 类的 show 函数，这从代码中很明显。silly 在 first 类中是虚函数，并在 third 类中被重写，因此将调用 third 类的 silly 函数。disp 在 third 类中未被重写，且 disp 在 first 类中不是虚函数，因此将调用 first 类的 disp 函数。

## /*PROG 10.23 查找各种昆虫的飞行状态 */

```cpp
#include <iostream.h>
#include <conio.h>

class Insect
{
public :
    virtual void flystatus( )=0;
};
class Cockroach :public Insect
{
public :
    void flystatus( )
    {
        cout << "Cockroach can fly" << endl;
    }
};
class Termite :public Insect
{
public :
void flystatus( )
{
cout << "Termite cannot fly" << endl;
}
};
class Grasshopper :public Insect
{
public :
void flystatus( )
{
cout << "Grasshopper can fly" << endl;
}
};
class Ant : public Insect
{
public :
void flystatus( )
{
cout << "Ant cannot fly" << endl;
}
};
void main( )
{
clrscr( );
Insect *ptr[4];
ptr[0]=new Cockroach;
ptr[1]=new Termite;
ptr[2]=new Grasshopper;
ptr[3]=new Ant;
for(int i = 0; i < 4; i++ )
ptr[i]->flystatus( );
getch( );
}
```

### 输出:
Cockroach can fly
Termite cannot fly
Grasshopper can fly
Ant cannot fly

### 说明:
Insect 类声明了一个纯虚函数 flystatus。任何继承该类的类都必须重新定义此函数，并说明其飞行状态，即能否飞行。Insect 类被 4 个不同的类继承，分别是 Cockroach、Termite、Grasshopper 和 Ant。每个类都应提供 flystatus 函数的实现。在 main 函数中，我们创建一个 Insect 类类型的指针数组 ptr。在数组的每个位置，我们分配各种派生类的动态创建对象，如下所示：
ptr[0] = new Cockroach;
ptr[1] = new Termite;
ptr[2] = new Grasshopper;
ptr[3] = new Ant;
在 for 循环中，当使用指针数组 ptr 调用 flystatus 函数时，将调用各个类相应的 flystatus 函数。

## /*PROG 10.24 查找蔬菜的颜色及其生长位置 */

```cpp
#include <iostream.h>
#include <conio.h>

class Vegetable
{
public :
virtual void color( ) = 0;
virtual void wh_grow( ) = 0;
};
class Spinach : public Vegetable
{
public :
void color( )
{
cout << "Color of spinach is green" << endl;
}
void wh_grow( )
{
cout << "Spinach grows above ground" << endl;
}
};
class Potato : public Vegetable
{
public :
void color( )
{
cout << " Color of Potato is white" << endl;
}
void wh_grow()
{
    cout << "Potato grows underground" << endl;
}
};
class Onion :public Vegetable
{
public :
    void color( )
    {
        cout << "Color of Onion is red " << endl;
    }
    void wh_grow( )
    {
        cout << "Onion grows underground" << endl;
    }
};
class Tomato :public Vegetable
{
public :
    void color( )
    {
        cout << "Color of Tomato is red" << endl;
    }
    void wh_grow( )
    {
        cout << "Tomato grows above ground" << endl;
    }
};
void main( )
{
    clrscr( );
    Vegetable *ptr[4];
    ptr[0]=new Spinach;
    ptr[1]=new Potato;
    ptr[2]=new Onion;
    ptr[3]=new Tomato;
    for(int i = 0; i < 4; i ++ )
    {
        ptr[i]->color( );
        ptr[i]->wh_grow( );
    }
    getch( );
}
```

### 输出:
Color of spinach is green
Spinach grows above ground
Color of Potato is white
Potato grows underground
Color of Onion is red
Onion grows underground
Color of Tomato is red
Tomato grows above ground

### 说明:
Vegetable 类声明了两个纯虚函数。color 函数用于查找蔬菜的颜色，wh_grow 用于查找蔬菜是在地下还是地面上生长。任何继承 Vegetable 类的类都必须重新定义这些函数，并说明蔬菜的颜色及其生长位置。Vegetable 类被 4 个不同的类继承，分别是 Spinach、Potato、Onion 和 Tomato。每个类都提供了这两个函数的实现。在 main 函数中，我们创建一个 Vegetable 类类型的指针数组 ptr。在数组的每个位置，我们分配各种派生类的动态创建对象，如下所示：

```cpp
ptr[0]=new Spinach;
ptr[1]=new Potato;
ptr[2]=new Onion;
ptr[3]=new Tomato;
```

## /*PROG 10.25 检查甜点是否以玛瓦作为主要成分 */

```cpp
#include <iostream.h>
#include <conio.h>

class Sweet
{
public :
virtual void mawastatus( ) =0;
};
class Burfi :public Sweet
{
public :
void mawastatus( )
{
cout << "Burfi has mawa as one of its main ingredient" << endl;
}
};
class Kajukatli : public Sweet
{
public :
void mawastatus( )
{
cout << "Kajukatli does not have mawa as one of its main ingredient" << endl;
}
};
class Jalebee : public Sweet
{
public :
void mawastatus( )
{
cout << "Jalebee does not have mawa as one of its main ingredient" << endl;
}
};
class Rasgulla : public Sweet
{
public :
void mawastatus ( )
{
cout << "Rasgulla does not have mawa as one of its main ingredient " << endl;
}
};
void main( )
{
clrscr( );
Burfi B;
Kajukatli k;
Jalebee J;
Rasgulla R;
Sweet *ptr[4]={&B,&k,&J,&R};
for(int i = 0; i < 4; i++)
{
ptr[i]->mawastatus( );
}
getch( );
}
```

