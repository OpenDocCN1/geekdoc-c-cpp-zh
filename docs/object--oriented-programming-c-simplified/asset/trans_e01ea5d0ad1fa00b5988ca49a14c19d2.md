

```cpp
/*PROG 5.6 FACTORIAL OF A NUMBER USING RECURSION*/
#include <iostream.h>
void main()
{
int fact(int);
int ans;
int num;
cout<<"Enter an integer number \n";
cin>>num;
ans=fact(num);
cout<<"Factorial is "<<ans;
}
int fact(int n)
{
return (n<1 ? 1:n*fact(n-1));
}
OUTPUT :
Enter an integer number
5
Factorial is 120
```

### EXPLANATION : 假设 n 为 4，此时递归的工作过程如下：

| N | 函数返回 |
|---|---|
| 4 | 4 * fact (3) |
| 3 | 4 * ( 3 * fact (2)) |
| 2 | 4 * ( 3 * ( 2 * fact (1))) |
| 1 | 4 * ( 3 * ( 2 * 1)) |

递归开始时，每次对函数 fact 的调用都会创建一组新变量（此处仅有一个）。每当递归开始时，递归函数调用不会立即执行（实际上是将函数地址入栈）。它们连同变量的值一起保存在栈中（栈是一种数据结构，从 max_limit 向上增长到 1。每个新项被“压入”栈中，占据先前输入项之上的位置。这些项以与输入顺序相反的顺序“弹出”栈。这就是它们被称为 LIFO（后进先出）的原因。

在递归上下文中，此过程称为缠绕（winding）。在上述程序中，当 n 变为 1 且函数返回值 1 时，递归停止，栈中保存的所有函数调用都会以相反的顺序从栈中弹出并执行，即 fact (1) 返回到 fact (2)，fact (2) 返回到 fact (3)，最后 fact (3) 返回到 fact (4)，最终返回到 main。此过程称为展开（unwinding）。

## 5.5 按引用传递

在前一章中，我们学习了如何向函数传递值（称为按值传递机制）以及如何向函数传递变量（称为按地址传递机制）。C++ 也支持按引用传递机制，其中将变量的引用作为参数传递。由于变量是按引用传递的，因此会为所传递的变量生成一个新名称，我们在函数内部所做的任何更改实际上都是对实际参数进行的。

例如：

```cpp
void show (int &);    //declaration of function show takes one
                      //argument of int by reference
int x= 10;
show(x);    // function call
void show(int & y)    // equivalent to int & y=x when
                      // function call is made
{
    y=y+10;
}
```

下面我们举例说明几个利用 C++ 这一新特性的程序：

```cpp
/*PROG 5.7 REFERENCE VARIABLE AS FUNCTION ARGUMENT VER 1*/
#include <iostream.h>
#include <conio.h>
void main( )
{
    void change (int &);
    int x= 20;
    cout << "Before calling change\n";
    cout << "x=" << x << endl;
    change(x);
    cout<<"After calling change \n";
    cout<<"x="<<x<<endl;
}
void change(int &y)
{
y++;
}
```

输出：
调用 change 之前
x=20
调用 change 之后
x=21

### EXPLANATION : 声明 void change (int &); 告诉编译器，change 是一个接受 int 类型按引用传递的参数且不返回任何值的函数。在 main 中，我们以 change (x) 的形式调用该函数，并按引用传递 x。请注意，在函数调用中，我们无法得知传递的是 x 的值还是 x 的引用。这一点仅在遇到函数定义时才会确定。在函数定义中，语句表现为 int &y = x，即将 x 的引用赋给 y。现在，x 和 y 成为指向同一内存位置的同一个名称。因此，对 x 或 y 中任何一个所做的更改都会作用于该位置的数据。在函数 change 中，我们将 y 的值加 1。此更改也会反映到 x 中。因此，在 main 中显示 x 的值时，将显示 21。

```cpp
/*PROG 5.8 REFERENCE VARIABLE AS FUNCTION ARGUMENT SWAPPING TWO VALUES VER 1*/
#include <iostream.h>
#include <conio.h>
void main()
{
void swap(int &, int &);
int x,y;
cout<<"Enter the two numbers\n";
cin>>x>>y;
cout<<"Before calling swap\n";
cout<<"x="<<x<<" y="<<y<<"\n";
swap(x,y);
cout<<"After calling swap\n";
cout << "x=" << x << " y=" << y << endl;
}
void swap(int &rx, int &ry)
{
int t;
t=rx;
rx=ry;
ry=t;
}
```

输出：
输入两个数字
23
45
调用 swap 之前
x=23 y=45
调用 swap 之后
x=45 y=23

### EXPLANATION : 当以 swap (x, y) 的形式调用函数 swap 时，对编译器而言，它表现为：int & rx = x 和 int & ry = y。现在，对 rx 和 ry 所做的任何更改都会反映回 x 和 y。在函数中，我们借助第三个变量 t 交换 x 和 y 的值。在 main 中，函数调用后将显示交换后的 x 和 y 的值。

```cpp
/*PROG 5.9 REFERENCE VARIABLE AS FUNCTION ARGUMENT SWAPPING TWO VALUES VER 2*/
#include <iostream.h>
#include <conio.h>
void main( )
{
void swap(int &, int &);
int x,y;
clrscr( );
cout << "Enter the two numbers \n";
cin>>x>>y;
cout << "Before calling swap\n";
cout << "x=" << x << " y=" << y << endl;
swap(x,y);

cout << "After calling swap\n";
cout << "x=" << x << " y=" << y << endl;
}

void swap(int &rx, int &ry)
{
rx = rx + ry;
ry = rx - ry;
rx = rx - ry;
}
```

### 输出：

输入两个数字

23 45

调用 swap 之前

x= 23 y= 45

调用 swap 之后

x= 45 y= 23

### 说明：

程序保持不变，但交换两个值的逻辑发生了变化。在不使用第三个变量的情况下，我们更改数值。请针对 x 和 y 的任何值验证该逻辑。以 x=10 和 y=5 为例：

```
x = x + y => x = 10 + 5 => x = 15
y = x - y => y = 15 - 5 => y = 10
x = x - y => x = 15 - 10 => x = 5
```

```cpp
/*PROG 5.10 REFERENCE VARIABLE AS FUNCTION ARGUMENT SWAPPING TWO VALUES VER 3*/

#include <iostream.h>
#include <conio.h>

void main()
{
void swap(int &x, int &y);
int x,y;
clrscr();
cout << "Enter the two numbers \n";
cin>>x>>y;
cout << "\nx=" << x << " y=" << y << endl;
getch();
}
void swap(int &rx, int &ry)
{
rx = rx^ry;
ry = rx^ry;
rx = rx^ry;
}
```

输出：
输入两个数字
23
45
x=23 y=45

### 说明：该程序使用借助按位异或运算符 ^ 的第三种交换两个变量的方法。为便于理解，请参考以下示例。

- 设 a = 5（二进制为 0101）
- b = 7（二进制为 0111）
- 1. a = a ^ b（a = 0101 ^ 0111 => a = 0010）
- 2. b = a ^ b（b = 0010 ^ 0111 => b = 0101）
- 3. a = a ^ b（a = 0010 ^ 0101 => a = 0111）

```cpp
/*PROG 5.11 REFERENCE VARIABLE AS FUNCTION ARGUMENT SWAPPING TWO STRING*/
#include <iostream.h>
#include <conio.h>
#include <string.h>

void main()
{
    void swap(char* &, char* &);
    char s1[10],s2[10];

    clrscr();
    cout << "Enter first name \n";
    cin>> s1;
    cout << "Enter second name \n";
    cin>> s2;

    cout << "Before calling swap\n";
    cout << "s1 = " << s1 << " s2 = " << s2 << endl;
    swap(s1,s2);

    cout << "After calling swap\n";
    cout << "s1 = " << s1 << " s2 = " << s2 << endl;

    getch();
}

void swap(char* & rx, char* & ry)
{
    char temp[10];
    strcpy(temp,rx);
    strcpy(rx,ry);
    strcpy(ry,temp);
}
```

输出：
输入第一个名字

HARI

输入第二个名字

MOHAN

调用 swap 之前

s1 = HARI s2 = MOHAN
调用 swap 之后
s1 = MOHAN s2 = HARI

### 说明：与交换两个数字类似，我们也可以交换两个字符串。但字符串必须通过内置的字符串复制函数 strcpy 进行复制。字符串引用之前已有说明。

```cpp
/**PROG 5.12 TAKING REFERENCE OF A VARIABLE VER 2*/
#include <iostream.h>
#include <conio.h>
void main( )
{
void show1(int &);
void show2(int &);
int x = 10;
clrscr( );
show1(x);
cout << "x = " << x << endl;
getch( );
}
void show2(int & z)
{
z ++;
}
void show1(int & y)
{
y ++;
show2(y);
}
```

输出：
x = 12

### 说明：main 中的 x、show1 中的 y 和 show2 中的 z 都引用同一内存位置，x 被递增了两次，一次在 show1 中，一次在 show2 中。因此输出如上。

```cpp
/*PROG 5.13 TAKING REFERENCE OF A REFERENCE VARIABLE VER 3 */
#include <iostream.h>
#include <conio.h>

void main()
{
    void show1(int);
    void show2(int &);

    int x = 10;
    clrscr();

    show1(x);

    cout << "x = " << x << endl;
    getch();
}

void show2(int &x)
{
    x++;
}

void show1(int x)
{
    x++;
    show2(x);
}
```

输出：
x=10

### 说明：在 show1() 函数中，x 是按值传递的，因此 show1 中的 x 是形参，show1 中的 ++x 不会影响 main 中的原始 x。在 show2() 中，参数是按引用传递的，但 show2 是从 show1 调用的，并将 show1 的局部 x 传递给了 show2。在 show2 中，将 x 加 1 会影响 show1 中的 x。

