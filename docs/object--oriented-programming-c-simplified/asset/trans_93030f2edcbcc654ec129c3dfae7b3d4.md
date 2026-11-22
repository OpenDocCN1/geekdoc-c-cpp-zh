

```cpp
cout << a << endl;
cout.width(8);
cout << b << endl;
cout.width(8);
cout << c << endl;
cout.width(8);
cout << d << endl;
cout.width(8);
cout << e << endl;
cout << "----------------------------------------" << endl;
getch( );
}
```

输出：
----------------------------------------
给定的模式为
----------------------------------------
12345
1234
123
12
1
----------------------------------------

说明：width 函数首先设置 8 个字符的宽度，然后在宽度为 8 的范围内从右对齐、左填充显示随后的数据。对于每个要打印的数据，都必须先单独设置宽度。

![](img/c847567204fa5bd1eb37c1263c328704_547_0.png)

/*PROG 11.12 DEMO OF WIDTH FUNCTION VER 2*/
#include <iostream.h>
#define S 5
#include <conio.h>
void main( )
{
    int arr[S], i;
    clrscr( );
    cout << "Enter the " << S << " numbers" << endl;
    for(i=0;i<S;i++ )
    {
        cin >> arr[i];
    }
    cout.width(10);
    cout << "---------------------------------------" << endl;
    cout << "Number";
    cout << "Square";
    cout << endl;
    for(i=0;i<S;i++ )
    {
        cout.width(10);
        cout << arr[i];
        cout.width(10);
        cout << arr[i]*arr[i];
        cout << endl;
    }
    cout << "---------------------------------------" << endl;
    getch( );
}
```

输出：
Enter the 5numbers
47
78
98
99
156

| 数字 | 平方 |
| :--- | :--- |
| 47 | 2209 |
| 78 | 6084 |
| 98 | 9604 |
| 99 | 9801 |
| 156 | 24336 |

说明：在显示 Number 和 Square 作为标题时，我们设置宽度为 10。在用于显示数字及其平方的 for 循环中，再次设置相同的宽度。

/*PROG 11.13 DEMO OF WIDTH AND FILL FUNCTION TOGETHER */
#include <iostream.h>
#include <conio.h>
void main( )
{
int a = 12345, b = 1234, c = 123, d = 12, e = 1;
clrscr( );
cout << "**************************" << endl;
cout << "DEMO OF FILL AND width FUNCTION" << endl;
cout << "**************************" << endl << endl;
cout.fill('$');
cout.width(8);
cout << a << endl;
cout << a << endl;
cout.width(8);
cout << b << endl;
cout.width(8);
cout << c << endl;
cout.width(8);
cout << d << endl;
cout.width(8);
cout << e << endl;
cout << "**************************" << endl << endl;
getch( );
}
```

输出：
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
DEMO OF FILL AND width FUNCTION
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

$$$12345
$$$$1234
$$$$$123
$$$$$$12
$$$$$$$1
*********************************************************************

说明：如果为要打印的数据分配的整个宽度未被利用，则可以使用 cout.fill() 方法填充剩余的空格。fill 函数接受一个字符作为参数，该字符充当填充字符。一旦设置此选项，额外空格将由 fill 方法指定的参数字符填充。

上述程序的输出可以按如下图示展示：

```
cout. width(8); (creates size for 8 characters)
```

![](img/c847567204fa5bd1eb37c1263c328704_550_0.png)

```
cout . fill ('$'); (Fill a character at the extra spaces)
```

图 11.6. fill 和 width 函数共同使用的演示。

/*PROG 11.14 DEMO OF PRECISION FUNCTION */
#include <iostream.h>
#include <conio.h>
void main( )
{
clrscr( );
cout<<"*********************************************************************"<<endl;
cout<<" DEMO OF PRECISION FUNCTION"<<endl;
cout<<"*********************************************************************"<<endl;
cout.precision(3);
cout<<"\n"<<123.12345<<endl;
cout.precision(4);
cout<<"\n"<<345.656767<<endl;
cout.precision(10);
cout << "\n" << 227.0 << endl;

cout << endl;
cout << "##########################" << endl;
getch();
}
```

输出：
##########################
DEMO OF PRECISION FUNCTION
##########################
123.123
345.6568
3.1428571429
##########################

说明：在程序中，我们在 3 个不同的位置设置了精度，且各不相同。通过查看程序的输出，可以最好地理解该程序。

/*PROG 11.15 DEMO of width AND precision FUNCTION TOGETHER IN A SINGLE PROGRAM
*/

#include <iostream.h>
#include <conio.h>
#include <math.h>

#define S 5
void main( )
{
float arr[S]={34.0, 79.0, 67.0, 33.0, 24.0};
int i;
clrscr( );
cout << "##########################" << endl;
cout << "DEMO OF WIDTH AND PRECISION FUNCTION TOGETHER" << endl;
cout << "##########################" << endl;
cout.precision(4);

cout<< endl << "**************************" << endl;
cout.width(8);
cout << "Number";
cout.width(15);
cout << "Square Root" << endl;
cout << "++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++" << endl;
for(i=0; i<5; i++ )
{
cout.width(5);
cout.width(12);
cout << sqrt(arr[i]);
cout << endl;
}
cout << "++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++" << endl;
getch();
}
```

输出：
########################################
DEMO OF WIDTH AND PRECISION FUNCTION TOGETHER
########################################
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
Number       Square Root
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
34           5.831
79           8.8882
67           8.1854
33           5.7446
24           4.899
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

说明：该程序不言自明。

## (f) 使用 setf 函数进行格式化

setf 函数是以多种方式打印输出的非常重要的函数。无论是数值数据还是字符串数据。该函数代表设置标志。setf 有两种不同的变体。

- (i) setf 的第一种语法如下：

```cpp
long setf (long Flags, long Mask);
```

第一个参数 Flags 是类 ios 中定义的标志数量。每个标志如果被设置，则相当于 1。要组合多个标志，可以使用 OR (|)。第二个参数 Mask 指定第一个参数所属的组。Mask 参数也称为位字段。下表显示了所有类型的格式标志及其对应的 Mask。

| 序号 | 标志 | 掩码 | 输出 |
|---|---|---|---|
| 1. | ios::left | ios::adjustfield | 左对齐 |
| 2. | ios::right | ios::adjustfield | 右对齐 |
| 3. | ios::internal | ios::adjustfield | 在任何前导符号或基数指示后添加填充字符 |
| 4. | ios::scientific | ios::floatfield | 科学计数法 |
| 5. | ios::fixed | ios::floatfield | 定点表示法 |
| 6. | ios::dec | ios::basefield | 十进制输出 |
| 7. | ios::hex | ios::basefield | 十六进制输出 |
| 8. | ios::oct | ios::basefield | 八进制输出 |

## (g) setf 的第二种语法是：

```cpp
long setf (long flags);
```

该函数仅打开由 flags 中的 1 指定的那些格式位。它返回一个 long，包含所有标志的先前值。这些是不使用 Mask 参数而独立使用的标志。下表列出了所有标志：

| 序号 | 标志 | 用途 |
|---|---|---|
| 1. | ios::showpoint | 对浮点值显示小数点和尾随零。 |
| 2. | ios::showbase | 以 C++ 编译器可读取的格式显示数值常量。 |
| 3. | ios::showpos | 对正值显示加号 (+)。 |
| 4. | ios::uppercase | 对十六进制值显示大写 A 到 F，对科学计数法值显示 E。 |
| 5. | ios::skipws | 输入时跳过空白字符 |
| 6. | ios::unitbuf | 每次插入后刷新流。 |
| 7. | ios::stdio | 每次插入后刷新 stdout 和 stderr。 |

/*PROG 11.16 DEMO OF FORMATTING FLAGS VER 1*/
#include <iostream.h>
#include <conio.h>
void main( )
{
   char s[ ]="Hello";
}

