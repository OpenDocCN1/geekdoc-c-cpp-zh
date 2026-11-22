
找到 operator int()。因此它会为对象 d 隐式调用此转换函数，并将返回值赋给 num。

请查看下面给出的解释性示例：

```cpp
/*PROG 8.31 DEMO OF TYPE CONVERSION, CLASS TO INT */
#include <iostream.h>
#include <conio.h>
class demo
{
 int num;
 public :
 demo(int x)
 {
 num=x;
 }
 operator int()
 {
 return num*num;
 }
 };
 void main()
 {
 int k;
 clrscr();
 cout<<"Enter the number for k :-";
 cin>>k;
 demo d(k);
 int s=d;
 cout<<"Square = "<<s<<endl;
 getch();
 }
```

输出：
Enter the number for k :- 15
Square = 225

解释：在本程序中，我们将 demo 类类型的对象转换为整数类型。当语句 int s=d; 执行时，编译器会查找能够将 demo 类类型的对象转换为 int 类型的函数。由于我们编写了函数 operator int()，因此会调用并执行该函数，它将 num 的平方返回给 s。随后显示平方值。在 operator int() 内部，你可以随意处理类的数据成员，但最后必须返回一个 int 类型的值。

```cpp
/* PROG 8.32 DEMO OF TYPE CONVERSION, CLASS TO FLOAT */
#include <iostream.h>
#include <conio.h>
class circle
{
    float rad;
public :
    circle(float x)
    {
        rad = x;
    }
    operator double()
    {
        return 3.14 * rad * rad;
    }
};
void main()
{
    circle d(4.5);
    double area=d;
    clrscr();
    cout << "Area of circle - " << area << endl;
    getch();
}
```

输出：
Area of circle - 63.585

解释：本程序与前一个程序类似。在这里，我们编写了 operator double 函数，当我们尝试将 circle 类的对象赋给 double 类型的变量时，该函数会自动被调用。operator double() 使用 rad 数据成员并返回圆的面积，该面积被赋给 double 类型的变量 area。

```cpp
/* PROG 8.33 DEMO OF TYPE CONVERSION, CLASS TO CHAR */
#include <iostream.h>
#include <conio.h>
class Number
{
    int num;
public :
    Number(int x)
    {
        num = x;
    }
    operator char ()
    {
        if(num<0)
            return 'N';
        else if(num == 0)
            return 'Z';
        else return 'P';
    }
};

void main( )
{
    int n;

    clrscr( );

    cout << "Enter a number" << endl;
    cin >> n;

    Number d(n);

    char ch = d;
    switch(ch)
    {
        case 'P' :
            cout << "POSITIVE" << endl;
            break;

        case 'N' :
            cout << "NEGATIVE" << endl;
            break;

        case 'Z' :
            cout << "ZERO" << endl;
            break;
    }
    getch( );
}
```

### 输出

(First run)
Enter a number
23
POSITIVE
(Second run)
Enter a number
-23
NEGATIVE
(Third run)
Enter a number
0
ZERO

![](img/c847567204fa5bd1eb37c1263c328704_400_0.png)

图 8.2. 程序 8.33 第一次、第二次和第三次运行的输出屏幕

### 解释

在本程序中，我们将 Number 类类型的对象转换为 char。函数 operator char() 检查 num 是正数、负数还是零，并分别返回 'P'、'N' 和 'Z'。返回的字符存储在 main 中的变量 ch 中，并放入 switch 语句。根据 ch 的值显示相应的结果。

```cpp
/* PROG 8.34 DEMO OF TYPE CONVERSION, CLASS TO CHAR */
#include <iostream.h>
#include <conio.h>
#include <string.h>
class Rev
{
char str[25];
public :
Rev()
{
    cout<<"ENTER A STRING "<<endl;
    cin.getline(str,25);
}
operator char*();
};

Rev::operator char*()
{
static char s[25];
strcpy(s,strrev(str));
return s;
}

void main()
{
clrscr();
Rev R;
char *t = R;
cout<<"Reverse String is "<<t<<endl;
getch();
}
```

### 输出

ENTER A STRING
NMIMS UNIVERSITY
Reverse String is YTISREVINU SMIMN

![](img/c847567204fa5bd1eb37c1263c328704_401_0.png)

图 8.3. 程序 8.34 的输出屏幕

### 解释

Rev R 通过调用类的默认构造函数创建对象 R。默认构造函数提示用户输入字符串。假设字符串为 "NMIMS UNIVERSITY"。当 char *t=R 执行时，函数 operator char*() 会自动被调用。在函数内部，我们借助 string.h 提供的 strrev() 函数反转了字符串。请注意，在函数内部我们使用了静态数组，因为返回局部变量的地址会导致垃圾值。返回的反转字符串存储在 t 中并被显示。

## 3. 从一个类类型转换到另一个类类型

在编程中，当我们想要将一个类的对象转换为另一个类类型时，可以采用第一部分和第二部分中介绍的两种方法之一。

假设我们有类 first 和 second，并希望将 first 类类型的对象转换为 second 类型。在 main 中我们将这样写：

```
first f; second s;
s=f;
```

请注意，这里我们希望将类的对象 f 转换为 second 类型。在第一种方法中，我们可以在源类（假设源类为 first，目标类为 second，因为我们是从 first 转换到 second）中编写一个运算符函数，如下：

```
operator second ()
{
    function body;
}
```

该运算符函数必须返回 second 类类型的对象。在第二种方法中，对于相同的转换 s=f，我们可以在目标类 second 中编写一个带一个参数的构造函数，该参数接受 first 类的对象，如下：

```
second (first fobj)
{
    Constructor body;
}
```

当编译器看到 s = f 时，它会自动查找能够将 first 类型的对象转换为 second 类型的任何转换例程。由于上述构造函数是在类 second 中编写的，因此它会被调用。

```cpp
/*PROG 8.35 DEMO OF TYPE CONVERSION ONE CLASS TYPE TO ANOTHER CLASS TYPE */
#include <iostream.h>
#include <conio.h>
class second
{
    int sx;
    public :
    second (){}
    second(int x)
    {
    sx=x;
    }
    int & getsx ( )
    {
        return sx;
    }
    void shows ( )
    {
        cout << "sx=" << sx << endl;
    }
};
class first
{
    int fx;
public :
    first() {}
    first(int x)
    {
        fx = x;
    }
    operator second( )
    {
        second temp;
        temp.getsx( ) = fx*fx;
        return temp;
    }
    void showf( )
    {
        cout << "fx=" << fx << endl;
    }
};
void main( )
{
    clrscr ( );
    first f(20);
    second s(30);
    cout << "Before conversion" << endl;
    f.showf ( );
    s.shows ( );
    s=f;
    cout << "After conversion" << endl;
    f.showf ( );
    s.shows ( );
    getch( );
}
```

### 输出

```
Before conversion
fx=20
sx=30
After conversion
fx=20
sx=400
```

### 解释

我们希望将 first 类类型的对象转换为 second 类类型的对象。在这里，源类是 first，目标类是 second。因此，在源类 first 中我们需要编写函数 operator second()，它将返回 second 类类型的对象。我们已在类 first 中完成此操作。当语句 s=f 执行时，编译器会查找此转换函数。它找到了一个。在该函数中，我们计算了 fx 的平方并将其赋给 second 类的 sx。请注意，sx 是私有成员，因此不能在位于类 first 中的函数 operator second() 中直接访问。由于该函数在类中，可以毫无问题地访问。为了在 operator second() 函数中获取 sx，我们通过编写公共成员函数 getsx 返回了 sx 的引用，该函数返回 sx 的引用。这个引用获得了 fx*fx 的值。

```cpp
/* PROG 8.36 DEMO OF TYPE CONVERSION ONE CLASS TYPE TO ANOTHER CLASS TYPE VER 2 */
#include <iostream.h>
#include <conio.h>

class first
{
    int fx;
public :
    first() {}
    first (int x)
    {
        fx=x;
    }
    int getfx()
    {
        return fx;
    }
    void showf()
    {
        cout << "fx=" << fx << endl;
    }
};

class second
{
 int sx;
 public :
 second() {}
 second(int x)
 {
 sx = x;
 }
 second(first obj)
 {
 sx=obj.getfx( )*obj.getfx( );
 }
 void shows( )
 {
 cout << "sx=" << sx << endl;
 }
};

void main( )
{
 clrscr( );
 first f(100);
 second s(200);
 cout << "Before Conversion" << endl;
 f.showf( );
 s.shows( );
 s=f;
 cout << "After Conversion" << endl;
 f.showf( );
 s.shows( );
 getch( );
}
```

### 输出

Before Conversion
fx=100
sx = 200
After Conversion
fx=100
sx=10000
