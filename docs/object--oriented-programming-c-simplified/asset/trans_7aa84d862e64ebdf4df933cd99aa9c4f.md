

天佑之井深邃。我们带去打水的桶却很小
你输入了
天佑之井深邃。我们带去打水的桶却很小

### 说明

在之前的程序中，我们是逐个字符读取输入，但这里使用 getline() 函数/方法一次扫描整行。getline 会扫描一行，直到按下 \n（换行符）或扫描完前 49 个字符（第二个参数）为止。它也会扫描空白字符，如制表符、空格等。

### 程序 11.7 使用 getline 和 write 函数输入一行文本并原样显示

```cpp
#include <iostream.h>
#include <conio.h>
#include <string.h>
void main( )
{
 char str[100];
 clrscr( );
 cout << "---------------------------------------------------------------" << endl;
 cout << "Enter a line of text" << endl;
 cout << "---------------------------------------------------------------" << endl;
 cin.getline(str,100);
 cout << "---------------------------------------------------------------" << endl;
 cout << "You have entered" << endl;
 cout << "---------------------------------------------------------------" << endl;
 cout.write(str,strlen(str));
 cout << "---------------------------------------------------------------" << endl;
 getch( );
}
```

### 输出

请输入一行文本
---------------------------------------------------------------
人生就像一支冰淇淋，在它融化之前赶紧吃掉
---------------------------------------------------------------
你输入了
人生就像一支冰淇淋，在它融化之前赶紧吃掉

### 说明

write 方法将 str 显示在屏幕上。它接受两个参数：
(a) 第一个是字符串。
(b) 第二个是其长度。
根据长度，将显示相应数量的字符。

### 程序 11.8 使用 write 方法显示图案

```cpp
#include <iostream.h>
#include <conio.h>
#include <string.h>
void main( )
{
char str[20];
int i,len;
clrscr( );
cout << "-------------------------------------------" << endl;
cout << "Enter a string" << endl;
cout << "-------------------------------------------" << endl;
cin.getline(str,20);
len=strlen(str);
cout << "-------------------------------------------" << endl;
cout << "Pattern is" << endl;
for(i=1;i<=len;i++ )
{
cout.write(str,i);
cout << endl;
}
for(i=len;i>=1;i--)
{
cout.write(str,i);
cout << endl;
}
cout << endl;
cout << "-------------------------------------------" << endl;
getch( );
}
```

### 输出

----------------------------------------
请输入一个字符串
----------------------------------------
UNIVERSITY
----------------------------------------
图案为
U
UN
UNI
UNIV
UNIVE
UNIVER
UNIVERS
UNIVERSI
UNIVERSIT
UNIVERSITY
UNIVERSIT
UNIVERSI
UNIVERS
UNIVER
UNIVE
UNIV
UNI
UN
U
----------------------------------------

### 说明

第一个 for 循环

```cpp
for(i=1;i<=len;i++)
{
    cout.write(str,i);
    cout<<endl;
}
```

显示图案如下：

```cpp
U
UN
UNI
UNIV
UNIVE
UNIVER
UNIVERS
UNIVERSI
UNIVERSIT
UNIVERSITY
```

当 i 从 1 变化到字符串长度时，此 i 被用作 write 方法的第二个参数。第二个 for 循环

```cpp
for(i=len;i>=1;i--)
{
    cout.write(str,i);
    cout<<endl;
}
```

显示以下图案：

```cpp
UNIVERSITY
UNIVERSIT
UNIVERSI
UNIVERS
UNIVER
UNIVE
UNIV
UNI
UN
U
```

当 i 从 len 递减到 1 时，每次迭代递减。

### 程序 11.9 使用 write 方法显示全名

```cpp
#include <iostream.h>
#include <string.h>
#include <conio.h>
void main( )
{
    char fname[20],lname[20];
    cout << "Enter first name :- ";
    cin >> fname;
    cout << "Enter the last name :=";
    cin >> lname;

    cout << "Your full name :=";
    ostream & recout = cout.write(fname, strlen(fname));

    recout.write(" ", 1);
    recout.write(lname, strlen(lname));
    cout << endl;

    getch( );
}
```

### 输出

请输入名：- HARI
请输入姓：= PANDEY
你的全名：= HARI PANDEY

### 说明

如下语句：

```cpp
ostream & recout = cout.write(fname, strlen(fname));
```

首先在屏幕上显示 fname，然后返回存储在 recout 中的 ostream 类型引用。在下一条语句中，我们使用此 recout 通过 write 方法显示 lname。所有 write 语句可以缩写为：
cout.write(fname, strlen (fname))
cout.write("", 1).write (lname,strlen(lname));

## 11.4 格式化输入/输出操作

在 C++ 中，格式化输入和输出有三种方法：

- 1. 使用 ios 类定义的函数和标志。
- 2. 使用操纵符（内置）
- 3. 用户定义的操纵符。

### 1. 使用 ios 类定义的函数和标志

### A. ios 函数和标志

ios 类提供了多个用于输入和输出的格式化函数。最常用的如下所示：

### (a) width() 函数

该函数用于设置宽度，即显示数值或字符串类型数据的字段大小。其语法如下：

```cpp
int width (int);
```

可与 cout 对象一起使用，如下所示：

```cpp
cout.width (5);
cout << 123;
```

![](img/c847567204fa5bd1eb37c1263c328704_544_0.png)

图 11.2. width 函数的实现

对于要打印的每个数据值，都必须单独使用 width 函数。即对于以下情况。

```cpp
cout.width(5);
cout << 123;
cout << 45;
```

仅对第一个 cout 语句设置了宽度，而未对第二个设置。若要以宽度 5 打印第二个 cout 语句，需要编写：

```cpp
cout.width(5);
cout << 123;
cout.width(5);
cout << 45;
```

### (b) precision 函数

该函数用于设置浮点数小数点后显示的位数。其语法是：

```cpp
int precision (int);
```

可按以下方式使用：

```cpp
cout.precision (3);
cout << 123.456789;
```

显示的输出如下：

![](img/c847567204fa5bd1eb37c1263c328704_544_1.png)

图 11.3. precision 函数的实现

即，输出变为 123.456

与 width 函数不同，**精度** 的设置会对随后的所有 cout 语句生效。要更改新的 **精度**，需在 precision 函数中提供新值。

### (c) fill 函数

fill 函数用于填充 width 函数设置的给定字段大小中的空格。其语法如下：

```cpp
char fill (char);
```

可按以下方式使用：

```cpp
cout.width (10);
cout.fill ('#');
cout<<23456;
```

上述代码片段的输出如下：

![](img/c847567204fa5bd1eb37c1263c328704_545_0.png)

图 11.4. fill 函数的实现

### (d) setf 函数

该函数用于设置各种标志以控制输出，例如左对齐或右对齐显示输出，以十进制、十六进制、八进制、科学计数法等显示数字等。该函数将在后文详细讨论。

### (e) unsetf 函数

该函数用于清除之前由 setf 函数设置的标志。

### 程序 11.10 width 函数演示 1 版

```cpp
#include <iostream.h>
#include <conio.h>
void main( )
{
int a = 1234, b = 645, c = 28, d = 8;
clrscr( );
cout << "----------------------------------------" << endl;
cout << "THE DEMO OF width IS GIVEN BELOW" << endl;
cout << "----------------------------------------" << endl;
cout.width(8);

cout << a << endl;
cout << b << endl;
cout << c << endl;
cout << d << endl;

cout << "----------------------------------------" << endl;
getch( );
}
```

### 输出

```
THE DEMO OF width IS GIVEN BELOW
----------------------------------------
1234
645
28
8
----------------------------------------
```

### 说明

上述程序的目的是演示 width 函数的基本功能。当编译器读取语句 `cout.width (8);` 时，它将创建一个 `8 个单元` 的块，并将值 `1234` 设置为右对齐。其他值将按常规设置。

### 程序 11.11 width 函数演示 2 版

```cpp
#include <iostream.h>
#include <conio.h>

void main( )
{
    int a= 12345, b= 1234, c= -123, d= 12, e= 1;
    clrscr( );
    cout << "----------------------------------------" << endl;
    cout << "\nTHE PATTERN IS GIVEN AS" << endl;
    cout << "----------------------------------------" << endl;
    cout.width(8);
```

