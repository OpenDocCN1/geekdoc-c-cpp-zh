
输出：
Hello from inline show

解释：函数 show 是内联函数，因此当它在 main 中被调用时，会直接在 main 中展开。也就是说，函数 show 中编写的所有语句都会出现在函数调用的位置。这里只有一个 cout 语句，因此看起来就像是在 main 本身中编写了 cout 语句，类似于宏。

```cpp
/*PROG 5.18 DEMO OF INLINE FUNCTION VER 2*/
#include <iostream.h>
#include <conio.h>
inline void show();
void main()
{
    show();
}
inline void show()
{
    cout << "Hello from inline show\n";
}
```
输出：
Hello from inline show

解释：内联函数必须在使用前定义。但上述程序在 Visual Studio C++ 编译器中运行正常。然而，在 Turbo C 3.0 中执行该程序会导致系统停止。Turbo C 3.0 中没有编译错误。

```cpp
/*PROG 5.19 SQUARE OF A NUMBER USING INLINE FUNCTION VER 1*/
#include <iostream.h>
#include <conio.h>
inline int square(int x)
{
    return x*x;
}
void main()
{
    int num, snum;
    clrscr();
    cout << "Enter a number \n";
    cin >> num;
    cout << "Square of " << num << " is " << square(num) << endl;
    getch();
}
```

输出：
Enter a number
8
Square of 8 is 64

解释：当以 square(num) 的形式调用函数时，函数调用会内联展开为 num*num。其余部分易于理解。

```cpp
/*PROG 5.20 SQUARE OF A NUMBER USING INLINE FUNCTION VER 2*/
#include <iostream.h>
#include <conio.h>
inline int square(int x)
{
    return x*x;
}

void main()
{
    int s1 = square(2 + 3);
    int s2 = square(3*4 + 5/6/2);
    int s3 = square(++s1);

    clrscr();

    cout << "s1 = " << s1 << endl;
    cout << "s2 = " << s2 << endl;
    cout << "s3 = " << s3 << endl;
    getch();
}
```

输出：
s1 = 26
s2 = 100
s3 = 676

解释：在遇到函数调用并展开函数之前，编译器首先会计算作为参数编写的表达式并生成一个单一参数。因此 square(2+3) 首先变为 square(5) 然后展开，同样 square(3*4+5+6/2) 变为 square(10)，最后 square(++s1) 变为 square(26)。

```cpp
/*PROG 5.21 SQR OF A NUMBER USING MACRO*/
#include<iostream.h>
#define SQR(x) (x*x)
#include <conio.h>
void main()
{
    int s1 = SQR(2+3);
    int s2 = SQR(3*4+5+6/2);
    int s3 = SQR(++s1);
    clrscr();
    cout << "s1 = " << s1 << endl;
    cout << "s2 = " << s2 << endl;
    cout << "s3 = " << s3 << endl;
    getch();
}
```

输出：
s1 = 13
s2 = 41
s3 = 156

解释：上述程序中可以看到宏的副作用。当宏 SQR 展开时，三条语句分别变为：int s1 = 2+3*2+3;
int s2 = 3*4-5*6/2*3*4-5+6/2;
int s3 = ++s1 * ++s1；
现在，
s1 = 2+6+3 = 11；
s2 = 12-5*3*3*4-5+3；
s2 = 12+36+3-10；
s2 = 41

由于预递增了两次且表达式中使用了相同的值，所以 s3 = 13 * 13 = 169。

```cpp
/*PROG 5.22 FINDING CUBE OF A NUMBER USING INLINE FUNCTION*/
#include <iostream.h>
#include <conio.h>

inline int cube(int x)
{
    return x*x*x;
}

void main()
{
    int num;
    clrscr();

    cout << "Enter a number \n";
    cin >> num;
    cout << "Cube of " << num << " is " << cube(num) << endl;

    getch();
}
```

输出：
Enter a number
12
Cube of 12 is 1728

解释：程序不言自明。

```cpp
/*PROG 5.23 MAXIMUM OF TWO NUMBERS USING INLINE FUNCTION */
#include <iostream.h>
#include <conio.h>
inline int max(int x, int y)
{
    return x > y ? x : y;
}
void main()
{
    int n1, n2;
    clrscr();
    cout << "Enter two numbers \n";
    cin >> n1 >> n2;
    int m = max(n1, n2);
    cout << "Max = " << m << endl;
    getch();
}
```

输出：
Enter two numbers
12
45
Max = 45

解释：在函数调用 max(n1, n2) 的位置，函数展开为 return x > y ? x : y，n1 和 n2 的值分别赋给 x 和 y。

## 5.9 函数重载

重载是指用同一事物实现不同目的。函数重载是指创建多个同名函数，这些函数执行不同的任务。函数重载也称为函数多态。函数重载使我们无需记住众多函数名称及其所接受的参数类型。在函数重载中，我们可以创建多个同名函数，但参数个数或参数类型必须不同。我们提供几个示例：

- 1. int sum(int);
- float sum(float);
- double sum(double);

这里，我们声明了三个同名函数 sum。每个函数只接受一个参数，但类型都不同。也就是说，所有重载函数 sum 的参数个数相同，但参数类型不同。

- 2. void show(int, int);
- void show(int);
- void show(int, int, int);

在 show 函数中，参数个数不相同，但类型相同。

- 3. void show(int, char);
- void show(char, float);
- void show(int);
- int show(int, int);
- float show(char, char, char);

这里有一组混合的重载 show 函数。有些参数个数相同但类型不同，有些参数类型相同但个数不同。

当程序中有多个重载函数时，调用哪个函数是通过检查参数类型或参数个数来确定的。请注意，返回类型在函数重载中不起任何作用，因为调用哪个函数是通过检查函数接受的参数类型和个数来确定的。当控制权转移到函数且函数即将执行完毕返回时，返回类型才会发挥作用。

在函数重载中，编译器首先尝试查找精确匹配。如果找不到精确匹配，则使用整型提升/转换。如果类对象要转换为任何内置类型或反之，也可以使用用户定义的转换方法。

```cpp
/*PROG 5.24 DEMO OF FUNCTION OVERLOADING VER 1*/
#include <iostream.h>
#include <conio.h>
void main()
{
    void show(int);
    void show(float);
    void show(char);
    void show(char*);

    int x = 10;
    float y = 23.45;
    char ch = 'p';
    char *s = "overload";

    clrscr();
    show(x);
    show(y);
    show(ch);
    show(s);
    getch();
}

void show(int x)
{
    cout << " int show x = " << x << endl;
}

void show(float y)
{
    cout << "float show y =" << y << endl;
}

void show(char ch)
{
    cout << "char show ch =" << ch << endl;
}

void show(char *s)
{
    cout << "char *s show s =" << s << endl;
}
```

输出：
int show x   - 10
float show y - 23.45
char show ch - p
char *s show s - overload

解释：在该程序中，函数 show 被重载了 4 次。该函数接受一个参数，但每个函数的参数类型都不同，如程序所示。在 main 中生成了 4 个 int、char、float 和 char * 类型的变量，并用这些参数调用 show。每个参数都传递给 show，show 被调用 4 次。编译器根据传递给函数 show 的参数类型调用相应版本的 show 函数，例如，对于 show(x)，将调用 int 版本的 show 函数，以此类推。

```cpp
/*PROG 5.25 DEMO OF FUNCTION OVERLOADING VER 2*/
#include <iostream.h>
#include <conio.h>

void main()
{
    void show(int);
    void show(double);

    clrscr();

    show(23);
    show('p');
    show(2.5f);
    show(3.45);
    getch();
}

void show(int x)
{
    cout << "int show x=" << x << endl;
}

void show(double s)
{
    cout << "double show s=" << s << endl;
}
```

输出：
int show x=23
int show x=112
int show x=2.5
int show x=3.45

解释：在该程序中，我们只重载了接受 int 和 double 类型单个参数的函数 show。在函数调用 show(23) 中，调用 int 版本的 show，因为 23 是整数。在函数调用 show('p') 中，为什么调用 int 版本的 show？编译器查找接受 char 类型参数的重载 show 函数，但失败了，因为我们没有编写这样的重载函数。因此，它执行从 char 到 int 的整型提升，并调用 int 版本的 show 函数，显示 'p' 的 ASCII 值。同样，在函数调用 show(2.5f) 中，编译器查找接受 float 类型参数的重载函数 show。查找失败，因此调用接受 double 类型值的重载函数 show。

```cpp
/*PROG 5.26 DEMO OF FUNCTION OVERLOADING VER 3*/
#include <iostream.h>
#include <conio.h>

void main()
{
    void show(float);
    void show(double);

    clrscr();

    show(23);
    show(2.5f);
    show(3.45);

    getch();
}

void show(float x)
{
    cout << "float show x=" << x << endl;
}

void show(double s)
{
    cout << "double show s=" << s << endl;
}
```

输出：
ERROR
'show': ambiguous call to overloaded function

解释：函数调用 show(23) 是歧义的，因为没有接受 int 类型值的重载函数 show。现在编译器犹豫不决，是调用重载的 float 版本 show 还是重载的 double 版本 show，因为 int 可以转换为 float 也可以转换为 double。
