

```cpp
public :
emp(int s)
{
    sal = s;
}
void operator>(emp temp)
{
    if(sal > temp.sal)
        cout << "First employee's salary is higher" << endl;
    else
        cout << "Second employee's salary is higher" << endl;
}
void show( )
{
    cout << "Salary is " << sal << endl;
}
};
void main( )
{
    clrscr( );
    emp e1 = emp(12545);
    emp e2 = emp(13458);
    e1.show( );
    e2.show( );
    e1 > e2;
    getch( );
}
OUTPUT :
Salary is 12545
Salary is 13458
Second employee's salary is higher
```

说明：在本程序中，我们重载了大于运算符 >，用于比较员工的薪水。语句 e1>e2 在内部被解释为 e1.operator > (e2)，即 e1 调用运算符函数 > 并将 e2 作为参数传递。在运算符函数中，比较两个对象 e1 和 e2 的薪水，并相应地显示结果。

## 8.3 重载赋值运算符 (=)

如果我们希望在简单地将一个对象的数据成员复制到另一个对象之外做一些额外工作，可以重载赋值运算符。两个对象的简单复制可以通过 d2=d1 完成。我们也可以为此使用拷贝构造函数，在本节中我们也在重载 = 运算符。那么这三者之间有什么区别呢？理解这个概念很重要，因此我们专门用了本章的一部分来讲解。请参考下面的程序：

```cpp
/*PROG 8.8 OVERLOADING = OPERATOR*/
#include <iostream.h>
#include <conio.h>
class demo
{
    int num;
public :
    demo(int n)
    {
        num = n;
    }
    demo() {}
    void operator -(demo temp)
    {
        num = temp.num;
        cout << "hello from -" << endl;
    }
    void show( )
    {
        cout << "num=" << num << endl;
    }
};
void main( )
{
    clrscr( );
    demo d1(20);
    demo d2 = d1;
    d1.show( );
    d2.show( );
    getch( );
}
OUTPUT :
num = 20
num = 20
```

说明：我们已经学习过，语句 demo d2=d1 会调用拷贝构造函数。但在本程序中没有拷贝构造函数。编译器为上述运算 demo d2=d1 提供了默认的拷贝构造函数。你也可以查看程序的输出，重载的赋值运算符函数并未被调用。

现在在程序中添加一个拷贝构造函数，如下所示：

```cpp
demo (demo d1)
{
    num = d1.num;
    cout << "hello" << endl;
}
```

再次运行程序，这次会调用我们自己的构造函数。输出将如下：

```cpp
hello
num= 20
num= 20
```

现在将 `demo d2=d1;` 改为 `demo d2; d2=d1;`，这次 `d2=d1` 将以 `d1.operator = (d2)` 的形式调用重载的运算符函数。现在如果你移除了重载的 operator = 函数，执行 `d1=d1` 时，编译器会直接将 `d1` 的成员逐个复制到 `d2`，而不会调用拷贝构造函数。

## 8.4 重载一元运算符

与重载二元运算符类似，我们可以重载一元运算符 -、前置和后置 ++、前置和后置 – 以及一元运算符 +。在使用类的成员函数重载二元运算符时，左操作数负责调用运算符函数，右操作数作为参数传递。对于一元运算符，只有一个操作数，该操作数本身调用重载的运算符函数。没有任何内容作为参数传递给函数。其一般语法如下（在类中定义）。

```cpp
return_type operator op ()
{
    // function code;
}
```

例如，重载一元运算符 – 时，我们将编写：

```cpp
demo operator - ()
{
    demo temp;
    temp.num = -num;
    return temp;
}
```

其用法如下：

```cpp
d1 = -d; // equivalent to d1 = d.operator - ( );
```

请参阅以下几个示例程序：

```cpp
/*PROG 8.9 OVERLOADING ++ VER 1*/

#include <iostream.h>
#include <conio.h>
class demo
{
    int num;
public :
    demo() {}
    demo(int x)
    {
        num = x;
    }
    demo operator ++()
    {
        demo temp;
        temp.num = num;
        num++;
        return temp;
    }
    void show(char *s)
    {
        cout << "num of object" << s << "=" << num << endl;
    }
};
void main()
{
    clrscr();
    demo d1(20), d2;
    d2 = d1++;
    d1.show("d1");
    d2.show("d2");
    getch();
}
```

OUTPUT :
num of object d1 = 21
num of object d2 = 20

说明：运算符函数

```cpp
demo operator ++ ()
{
    demo temp;
    temp.num = num;
    num++;
    return temp;
}
```

重载了一元后置 ++ 运算符。在 main 中，表达式 d2 = d1++ 等价于 d2 = d1.operator ++ ( )。在二元运算符中，运算符左侧的操作数负责调用运算符函数，右侧操作数作为参数传递给函数。但在一元运算符中，只有一个操作数，它调用运算符函数且不发送任何参数。在重载的 ++ 函数中，创建了一个临时对象 temp，该 temp 对象的 num 从调用函数的对象（此处为对象 d1）的 num 获取值。在下一条语句中，num 被递增，并返回 temp，该值被赋给 d1。我们只是遵循了后置 ++ 运算符的正常工作方式，即先赋值 d1 的值，然后递增，就像 d1 是一个整数一样。这一切都是通过重载 ++ 实现的。

```cpp
/* PROG 8.10 OVERLOADING ++ VER 2 */
#include <iostream.h>
#include <conio.h>
class demo
{
    int num;
public :
    demo( )
    {
    }
    demo(int x)
    {
        num = x;
    }
    demo operator ++ ( )
    {
        demo temp;
        num++;
        temp.num = num;
        return temp;
    }
    void show(char *s)
    {
        cout << "NUM OF OBJECT" << s << " :-" << num << endl;
    }
};
void main( )
{
    clrscr( );
    demo d1(30), d2;
    d2 = ++ d1;
    d1.show("d1");
    d2.show("d2");
    getch( );
}
OUTPUT :
NUM OF OBJECT d1 := 31
NUM OF OBJECT d2 := 31
```

说明：该程序与前一个程序几乎相同，只有细微差别。在本程序中，我们重载了前置 ++ 运算符。因此，在 operator ++ 函数中，先递增 num，然后将其赋给临时对象的 num。结果，d1 和 d2 的 num 都得到值 31。

请注意，在前一个程序中，如果你写 d2 = ++d1，则会再次调用同一个 operator ++ 函数。那么编译器如何区分重载的前置 ++ 和后置 ++ 运算符呢。

请参阅下一个示例程序：

```cpp
/* PROG 8.11 OVERLOADING PRE ++ AND POST ++ IN THE SAME PROGRAM */
#include <iostream.h>
#include <conio.h>
class demo
{
    int num;
    public :
    demo() {}
    demo (int x)
    {
        num = x;
    }
    demo operator ++ (int)
    {
        demo temp;
        temp.num = num;
        num ++;
        return temp;
    }
    demo operator ++ ()
    {
        demo temp;
        num ++;
        temp.num = num;
        return temp;
    }
    void show(char *s)
    {
        cout << "NUM OF OBJECT" << s << " = " << num << endl;
    }
};
void main ()
{
    clrscr ();
    demo d1(30), d2, d3;
    d2 = d1++;
    d3 = ++d1;
    d1.show("d1");
    d2.show("d2");
    d3.show("d3");
    getch();
}
OUTPUT :
NUM OF OBJECT d1 = 32
NUM OF OBJECT d2 = 30
NUM OF OBJECT d3 = 32
```

说明：为了区分重载的前置和后置 ++，一个 int 类型的参数会被传递给重载的后置 ++ 运算符函数。这个 int 参数除了帮助编译器在隐式调用该运算符函数时区分前置和后置 ++ 运算符函数外，没有其他用途。在 main 中，当执行 d2 = d1++ 时，会调用后置 ++ 运算符函数；而在 d3 = ++d1; 的情况下，会调用前置 ++ 运算符函数。

```cpp
/* PROG 8.12 OVERLOADING UNARY - OPERATOR VER 1 */
#include <iostream.h>
#include <conio.h>

class demo
{
    int num;
public :
    demo(int x)
    {
        num = x;
    }
    void operator -()
    {
        num = -num;
    }
    void show()
    {
        cout << "num = " << num << endl;
    }
};
void main()
{
    clrscr();
    demo d1(10);
    cout << "<Before> " << endl;
    d1.show();
    -d1;
    cout << "<After> " << endl;
    d1.show();
    getch();
}
```

OUTPUT :
Before
num = 10
After
num = -10

说明：在 main 中，语句 -d1 等价于 d1.operator - ( )。对象 d1 的 num 初始值为 10。当执行 -d1 时，会调用重载的 - 运算符函数，该函数会反转 num 的符号。这就是一元减运算符的工作方式。请注意，没有参数传递给函数。该函数仅由对象 d1 调用。

```cpp
/* PROG 8.13 OVERLOADING UNARY - OPERATOR VER 2 */

#include <iostream.h>
#include <conio.h>
class demo
{
    int num;
public :
    demo() { }
    demo(int x)
    {
        num = x;
    }
    demo operator - ()
    {
        demo temp;
        temp.num = -num;
        return temp;
    }
    void show(char *s)
    {
        cout << "\n Num of object" << s << " = " << num << endl;
    }
};
void main()
{
    demo d1(100), d2;
    d2 = -d1;
    d1.show("d1");
    d2.show("d2");
}
```

