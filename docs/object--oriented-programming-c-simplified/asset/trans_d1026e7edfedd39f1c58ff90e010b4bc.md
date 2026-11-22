

getch();
}

输出：
Num of object d1 = 100
Num of object d2 = -100

说明：该程序与之前的程序类似，区别在于重载的运算符函数——该函数返回一个 demo 类类型的对象。在 main 中，当执行 d2 = -d1 时，它在内部变为 d2 = d1.operator-() ；在函数中创建一个临时对象，并将 num 的符号反转后赋值给 temp 的 num。这个临时对象被返回给 d2，因为 d1 的 num 是 100，所以 d2 中的 num 为 -100。

```cpp
/* PROG 8.14 OVERLOADING UNARY + OPERATOR VER 1 */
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
void operator +( )
{
num = num > 0 ? num : -num;
}
void show( )
{
cout << " num = " << num << endl;
}
};

void main( )
{
clrscr( );
demo d1(100);
cout << "Before" << endl;
d1.show( );
+d1;
```

```cpp
cout << "After" << endl;
d1.show();
getch();
}
```

输出：
Before
num = -100
After
num = 100

说明：实际上，一元 + 没有任何实际用途，即编写 +x 不会影响 x 的值。但在本程序中，我们重载了一元运算符来使数字变为正数，即充当一个查找数字绝对值的函数。在 main 中，+d1 等同于 d1.operator + ()，它调用 operator + 函数并检查 num 的值。如果是正数，则不更改；如果是负数，则将其变为正数。

```cpp
/* PROG 8.15 OVERLOADING UNARY + OPERATOR VER 2 */

#include <iostream.h>
#include <conio.h>

class demo
{
int dx, dy;
public :
demo(int x, int y)
{
dx = x;
dy = y;
}
void operator + ()
{
dx = dx > 0 ? dx : -dx;
dy = dy > 0 ? dy : -dy;
}
void show( )
{
cout << "dx=" << dx << endl;
cout << "dy=" << dy << endl;
}
};
```

```cpp
void main( )
{
 clrscr( );
 demo d1(10,20);
 cout << "Before" << endl;
 d1.show( );
 +d1;
 cout << "After" << endl;
 d1.show( );
 getch( );
}
```

输出：
Before
dx=-10
dy=20
After
dx=10
dy=20

说明：该程序与前一个程序相同，但我们使用了两个数据成员而不是一个。

```cpp
/* PROG 8.16 OVERLOADING INDIRECTION OPERATOR '**' */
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
 int operator*()
 {
```

```cpp
return num;
}
};

void main( )
{
clrscr( );

demo d1(100);
cout << "Value of Object d1 = " << *d1 << endl;
getch( );
}
```

输出：
Value of Object d1 = 100

说明：

作为二元运算符的 '*' 被称为乘法运算符，但在指针方面它被称为间接运算符。重载间接运算符可以使对象看起来像指针。在 main 中，d1 是一个对象，但 * d1 使其看起来像指针。实际上，它作为 d.operator *() 调用 operator *，该函数返回 num 的值。

## 8.5 使用友元函数进行重载

在迄今为止看到的程序中，我们通过编写重载函数来重载多个运算符。所有函数都是类的一部分，但我们也可以使用友元函数重载除少数运算符（稍后讨论）之外的所有运算符。例如，要重载二元 +，我们将函数声明为类成员函数，如下所示：

```cpp
demo operator + (demo A)
```

在 main 中，我们编写 d1+d2。由于运算符函数是类的成员函数，左侧操作数必须是类的对象。这是必须的，因为在内部 d1+d2 被视为 d1.operator + (d2)。

要使用友元编写相同的函数

```cpp
friend demo operator + (demo A, demo B);
```

友元函数不是类的成员函数，因此不能使用类的对象来调用它。因此，在使用友元重载二元 + 的情况下，d1+d2 被解释为 operator + (d1, d2)。也就是说，没有对象或操作数调用该函数，两个操作数都作为参数传递。

**注意：** 在使用类重载二元运算符时传递一个参数，而使用友元重载时传递两个参数。

现在考虑使用类重载一元 ++ 运算符的情况。

```cpp
demo operator ++ ();
```

在 main 中，当我们编写 d2=d1++ 时，它在内部等同于 d2=d1.operator ++ () ；

使用友元重载的相同运算符 ++ 可以写成：

```cpp
friend demo operator ++ (demo d);
```

并且 d2 = d1++ 等同于 d2 = operator ++ (d1)。

注意：在使用类重载一元运算符时不传递参数，而使用友元重载时传递一个参数。

既然我们已经了解到友元函数可用于重载运算符，那么问题就出现了：当我们可以使用类成员函数形式的运算符函数来重载运算符时，为什么还需要它们？答案是，对于 d1 + d2、d1 + 20、d1 * 3 等表达式，类运算符函数可以工作，但对于 20 + d1、10 * d1 等表达式，类运算符函数将无法工作，因为左操作数必须是类的对象。在这种情况下，我们可以使用友元函数。

```cpp
/*PROG 8.17 OVERLOADING BINARY + OPERATOR USING FRIEND VER 1*/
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
friend demo operator +(demo, int);
void show(char *s)
{
cout << "\n num of object " << s << " = " << num << endl;
}
};
demo operator +(demo T, int x)
{
demo temp;
temp.num = T.num + x;
return temp;
}
```

```cpp
void main()
{
    clrscr();
    demo d1(100), d2;
    d2 = d1 + 50;
    d1.show("d1");
    d2.show("d2");
    getch();
}
```

输出：
num of object d1 = 100
num of object d2 = 150

说明：声明 friend demo operator + (demo, int); 告诉编译器，operator + 是类的友元函数，它接受两个参数：一个是 demo 类类型，第二个是 int。在 main 中，当执行 d2 = d1 + 50 时，它被解释为 d2 = operator + (d1, 50)。这会调用 operator + 并按值传递 d1 和 50。在函数内部创建一个临时对象，用于求 T.num 的和。该对象被返回到 main 并赋值给 d2。

重载的 + 函数也可以作为类的成员函数编写。

```cpp
/*PROG 8.18 OVERLOADING BINARY + OPERATOR USING FRIEND VER 2*/
#include <iostream.h>
#include <conio.h>
class demo
{
    int num;
public :
    demo( ){}
    demo(int x)
    {
        num = x;
    }
    friend demo operator *(int,demo);
    void show(char *s)
    {
        cout << "\n num of object " << s << " = " << num << endl;
    }
};
```

```cpp
demo operator *(int x, demo T)
{
    demo temp;
    temp.num = x * T.num;
    return temp;
}
void main( )
{
    clrscr( );
    demo d1(200), d2;
    d2 = 10 * d1;
    d1.show("of object d1");
    d2.show("of object d2");
    getch( );
}
```

输出：
num of object d1 = 200
num of object d2 = 200

说明：在 main 中，当执行 d2=10*d1 时，它被解释为 operator*( 10, d1)，编译器会搜索一个接受两个参数的重载 * 函数：一个是 int，另一个是 demo 类类型的对象。由于我们已重载 * 运算符函数，因此会调用该函数。在函数内部创建一个临时对象，temp.num 包含 10 和 d1.num 的乘积。该对象被返回并赋值给 d2。

```cpp
/* PROG 8.19 OVERLOADING UNARY OPERATOR - USING FRIEND VER 1 */
#include <iostream.h>
#include <conio.h>
class demo
{
    int num;
public :
    demo( ){}
    demo(int x)
    {
        num = x;
    }
    friend demo operator -(demo d)
    {
```

```cpp
demo temp;
temp.num = -d.num;
return temp;
}

void show(char *s)
{
    cout << "num of object " << s << " = " << num << endl;
}

};

void main( )
{
    clrscr( );
    demo d1(100), d2;
    d2 = -d1;
    d1.show("d1");
    d2.show("d2");
    getch( );
}
```

输出：
num of object d1 = 100
num of object d2 = -100

说明：该程序与我们之前创建的程序类似，但在这里我们使用友元函数重载了一元运算符 –。请将此程序与将 – 重载为类成员函数的其他程序进行比较。

```cpp
/*PROG 8.20 OVERLOADING UNARY - USING FRIEND AND BINARY + USING CLASS */
#include <iostream.h>
#include <conio.h>

class demo
{
    int num;
public :
    demo( ){}
    demo(int x)
    {
        num = x;
    }
```

