

/*PROG 5.27 函数重载演示 VER 4*/
```cpp
#include <iostream.h>
#include <conio.h>
void main( )
{
void show(int);
void show(float);
clrscr( );
show('p');
show(3.45);
getch( );
}
void show(float x)
{
cout << "float show x="<<x<<endl;
}
void show(int s)
{
cout << "int show s="<<s<<endl;
}
```

### 输出：

Error
'show' : ambiguous call to overloaded function

### 解释：

错误很明显，因为我们没有为 double 数据类型定义重载函数 show。当遇到函数调用 show ( 3.45 ) 时，编译器会查找接受单个 double 类型参数的重载函数 show。但错误并非我们所想的那样。函数调用 show ( 'p') 调用的是 show 的 int 版本。在函数调用 show ( 3.45 ) 中，由于未编写针对 double 数据类型的重载 show，可以调用 int 或 float 版本的 show。做出此决定会让编译器困惑，从而生成错误。还给出了一个降级示例。

/*PROG 5.28 函数重载演示 VER 5*/
```cpp
#include <iostream.h>
#include <conio.h>
void main ()
{
void show(int);
clrscr ();
show(5.47);
show(3.45);
getch ();
}

void show(int s)
{
cout << "int show s=" << s << endl;
}
```

### 输出：

int show s=5
int show s=3

### 解释：

在函数调用 show (5.47f) 中，发生从 float 到 int 的降级；在函数调用 show (3.45) 中，发生从 double 到 int 的降级。

/*PROG 5.29 函数重载演示 VER 6*/
```cpp
#include <iostream.h>
#include <conio.h>

void main ()
{
void show(float);
void show(char);

clrscr ();
show(4.76);
show(345);
getch ();
}

void show(char x)
{
cout << "Char show x=" << x << endl;
}
```

```cpp
void show(float s)
{
cout<<"int show s="<<s<<endl;
}
```

### 输出：

Error 'show' : ambiguous call to overloaded function.

### 解释：

由于不存在 show 的 int 重载版本，编译器犹豫不决：是将 int 降级为 char 并调用 char 版本的 show，还是将 int 提升为 float 并调用 float 版本的 show。

/*PROG 5.30 两个数的最大值 函数重载 */
```cpp
#include <iostream.h>
#include <conio.h>

void main()
{
int x,y,intmax;
float f1,f2,fmax;
char ch1,ch2,chmax;

int max2(int,int);
float max2(float,float);
char max2(char,char);

clrscr();
cout<<"Enter two integers \n";
cin>>x>>y;
cout<<"Enter two floats\n";
cin>>f1>>f2;
cout<<"Enter two chars \n";
cin>>ch1>>ch2;

intmax=max2(x,y);
fmax=max2(f1,f2);
chmax=max2(ch1,ch2);

cout << "Max of two int is " << intmax << endl;
cout << "Max of two float is " << fmax << endl;
cout << "Max of two char is " << chmax << endl;

getch( );
}
int max2(int x, int y)
{
return(x > y ? x : y);
}

float max2(float x, float y)
{
return(x > y ? x : y);
}

char max2(char x, char y)
{
return(x > y ? x : y);
}
```

### 输出：

Enter two integers
123 567
Enter two floats
12.34
56.78
Enter two chars
a g
Max of two int is 567
Max of two float is 56.78
Max of two char is g

### 解释：

程序中有三个重载函数 max2，它们分别接受两个 int、char 和 float 类型的参数，并返回两个数中的最大值。根据参数类型，会调用相应的 max2 函数版本。

## 5.10 带默认参数的函数

在 C++ 中，函数可以不指定所有参数。在声明函数时，可以为某些参数指定默认值。当调用带有默认参数的函数时，编译器会检查函数调用中参数的数量和类型，对于未指定的参数，将使用该参数的默认值。如果提供了新值，则默认参数会被覆盖。

例如：

```cpp
void show (int x, int y = 20);
```

函数 show 接受两个 int 类型参数，其中从左数第二个参数是默认参数。如果函数调用为 show (10)，则假定 y 的默认值，即 20。如果函数调用为 show (10,100)，则 y 的默认值（即 20）被覆盖。在函数声明时甚至可以不提供形式参数名，即我们可以将上述函数 show 声明为

```cpp
void show (int, int = 20);
```

在带有默认参数的函数中，如果一个参数是默认参数，那么之后的所有参数都必须是默认参数。不能在参数中间或左侧提供默认值。下面给出几个示例：

- 1. void fun(int x, int y = 20, int z=35);
- 2. void fun(int x, int y = 30, int z);
- 3. void fun(int x = 45, int y);

在给出的三个示例中，只有 1 是有效的，2 和 3 无效。在示例 2 中，中间参数是默认参数，而下一个参数 z 不是默认参数。在示例 3 中，第一个参数是默认参数，而下一个参数不是默认参数。

/*PROG 5.31 带默认参数的函数演示 VER 1*/
```cpp
#include <iostream.h>
#include <conio.h>
void main ( )
{
void show(int x =10);

clrscr ( );

cout << "Called show with argument 20\n";
show(20);

cout << "Called show without argument \n";
show ( );

getch( );
}
void show(int y)
{
cout << "Argument to show was" << y << endl;
}
```

### 输出：

Called show with argument 20
Argument to show was20
Called show without argument
Argument to show was10

### 解释：

函数 show 只接受一个 int 类型参数，该参数是默认参数。请注意，默认参数必须在函数声明中指定。在函数定义中编写它是可选的。在函数调用 show ( 20 ) 中，默认参数被覆盖，y 取值 20。在函数调用 show ( ) 中，由于未指定任何参数，编译器假定 y 的默认值为 10。请注意，声明和定义中的参数名可以不同，也可以相同。请注意，函数声明也可以采用以下方式编写：

```cpp
void show (int=10) ;
```

/*PROG 5.32 带默认参数的函数演示 VER 2*/
```cpp
#include <iostream.h>
#include <conio.h>
void main()
{
void show(char *s="Good Morning");
clrscr();
show();
show("Good Evening");
getch();
}
void show(char *s)
{
cout << "Argument to show was" << s << endl;
}
```

### 输出：

Argument to show was Good Morning
Argument to show was Good Evening

### 解释：

该程序与前一个程序类似，区别在于我们采用了 char* 类型的默认参数。

/*PROG 5.33 带默认参数的函数演示 VER 3*/
```cpp
#include <iostream.h>
#include <conio.h>
void main()
{
void show(int, int = 30);
clrscr();
show(20);
show(23,34);
getch();
}
void show(int q,int r)
{
cout << "Argument to show was\n";
cout << "q = " << q << " r = " << r << "\n";
}
```

### 输出：

Argument to show was
q = 20 r = 30
Argument to show was
q = 23 r = 34

### 解释：

在函数调用 show (20) 中，20 传递给 q，r 取默认值 30。在函数调用 show (23, 34) 中，q 取值 23，默认参数被覆盖，因此 r 取值 34。

/*PROG 5.34 带默认参数的函数演示 VER 4*/
```cpp
#include <iostream.h>
#include <conio.h>
void main()
{
void show(int =20,int =30,int =40);
clrscr();
show(1,2,3);
show(1,2);
show(1);
show();
getch();
}

void show(int p,int q,int r)
{
cout << "p=" << p << " q=" << q << " r=" << r << endl;
}
```

### 输出：

Argument to show was
p=1 p=2 r=3

Argument to show was
p=1 p=2 r=40

Argument to show was
p=1 p=30 r=40

Argument to show was
p=20 p=30 r=40

### 解释：

在函数调用 show() 中，所有三个参数都是默认值。在函数调用 show (1, 2, 3) 中，三个默认参数均被覆盖，1、2、3 分别赋给 p、q、r。在函数调用 show (1, 2) 中，两个参数（从左起）被覆盖，r 取默认值。其余 show 语句也适用类似原理。

/*PROG 5.35 带默认参数的函数演示 VER 5*/
```cpp
#include <iostream.h>
#include <conio.h>
void main( )
{
void show(int p=20,int q,int r=40);
clrscr( );
show(1,2,3);
show(1,2);
show(1);
show( );
getch( );
}
void show(int p, int q, int r)
{
cout << "Argument to show was \n";
cout << "p = " << p << "\tq = " << q << "r = " << r << endl;
}
```

### 输出：

Error
Missing default parameter for parameter 2

### 解释：

在函数中，当一个参数是默认参数时，默认参数之后的所有参数都必须是默认参数。在函数调用 show (1) 中，1 赋给 p，默认值 20 被覆盖，但参数 2 不是默认参数，因此必须提供一个值。于是编译器生成错误。

/*PROG 5.36 带默认参数的函数演示，计算员工奖金*/
```cpp
#include <iostream.h>
#include <conio.h>
void main( )
{
void incr(float &sal, float bonus_pr=10);
float s;
```

