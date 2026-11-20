

### 程序 # 7

Write a program that blinks any name on the screen and continuously changes its color after one second.

### 程序

```
#include <conio.h>
#include<iostream.h>
#include<dos.h>
void main()
{
int i;
for(i = 0; i <= 15; i++)
{
clrscr();
textcolor(i + BLINK);
cprintf("Adalat Khan");
delay(1000);
}
}
```

### void textattr(int)

该函数用于在单次调用中同时设置文本的前景色和背景色。

### void _setcursortype(int cursor_type)

该函数用于更改或隐藏当前文本窗口中光标的外观。它有一个参数 cursor_type，用于指定光标的类型。该参数一次采用以下三个值之一：

| Value | Meaning |
|---|---|
| NOCURSOR | 此值用于隐藏光标。 |
| _SOLIDCURSOR | 此值用于在当前文本窗口上显示实心光标。 |
| _NORMALCURSOR | 此值用于在当前文本窗口上显示普通光标。 |

Following is the programming example of the _setcursortype() function:

### 程序 # 8

```
#include <conio.h>
#include<iostream.h>
void main()
{
cout<<"Press any key to hide the cursor\n";
getch();
_setcursortype(_NOCURSOR);
cout<<"Press any key to display normal cursor\n";
getch();
_setcursortype(_NORMALCURSOR);
cout<<"Press any key to display solid cursor\n";
getch();
_setcursortype(_SOLIDCURSOR);
}
```

### void delline(void)

该函数用于删除包含光标的一行文本，并将其余文本行向上移动一行。该函数在文本窗口内工作。如果我们想删除一行文本，则首先必须使用 gotoxy 函数将光标移动到该行，然后应用 delline() 函数来删除一行文本。Following is the programming example of the delline() function:

### 程序 # 9

```
#include <conio.h>
#include<iostream.h>
void main()
{
cout<<"This is first line press any key to delete it\n";
cout<<"This is second line press any key to delete it\n";
cout<<"This is third line press any key to delete it\n";
gotoxy(1,1); /* Move the cursor to the first line */
getch();
delline();        // To delete first line
getch();
delline();        // To delete second line
getch();
delline();        // To delete third line
cout<<"Press any key to exit program";
getch();
}
```

### void insline(void)

该函数用于使用文本的当前背景色在文本窗口的光标位置插入一个空行。空行是通过将下方的行向下移动一行位置来插入的。如果我们想在文本窗口的指定位置插入一个新空行，则首先使用 gotoxy 函数将光标位置移动到文本窗口的该指定位置，然后使用 insline() 函数插入新空行。Following is the programming example of the insline() function:

### 程序 # 10

```
#include <conio.h>
#include<iostream.h>
void main()
{
clrscr();
cout<<"This is the first line\n";
cout<<"This is the second line\n";
cout<<"This is the third line\n";
cout<<"This is the fourth line\n";
cout<<"This is the fifth line\n\n";
cout<<"Press any key to insert the blank line\n";
gotoxy(1, 3);
getch();
insline();
getch();
}
```

The above program inserts a blank line after the two lines and moves the third line to one line down position.

### int kbhit(void)

该函数用于检查键盘按键的可用性。当我们从键盘按下任何键时，该函数返回非零整数值，否则返回零。该函数通常用于 while 循环和 do-while 循环中作为条件，执行语句或一组语句，直到从键盘按下任何键为止。Following is the programming example of the kbhit() function:

### 程序 # 11

Write a program that prints a message on the screen continuously until we press any key from the keyboard.

### 程序

```
#include <conio.h>
#include<iostream.h>
#include<dos.h>
void main(void)
{
int i;
while (!kbhit())
{
cout<<"Welcome to C++\n";
delay(1500);
}
}
```

The above program will print "Welcome to C++" on the screen repeatedly after each 1500 microseconds until we press any key from the keyboard. When we press any key from the keyboard then the while loop will be terminated.

### wherex() 和 wherey() 函数

这些函数分别用于确定光标的当前水平位置和当前垂直位置。wherex() 函数返回当前列，wherey() 函数返回光标所在的当前行。Following is the programming example of the wherex() and wherey() functions:

### 程序 # 12

```
#include <conio.h>
#include<iostream.h>
void main(void)
{
clrscr();
gotoxy(25,11);
cout<<"Column ="<<wherex()<<" Row ="<<wherey();
getch();
}
```

### void window(int, int, int, int)

该函数用于在屏幕上定义一个文本窗口。它接受四个整数参数，分别指示文本窗口的左、上、右和下。左和上参数定义文本窗口的 x、y 左上角，而右和下参数定义文本窗口的 x、y 右下角。The following program demonstrates it in details:

### 程序 # 13

```
#include <conio.h>
void main(void)
{
window(10,10,40,11);
textcolor(RED);
textbackground(GREEN);
cprintf("This is a Window\n");
getch();
}
```

### char cgets(char *str)

该函数用于从控制台连续读取字符串，直到我们从键盘按下回车键。

### int cputs(const char *str)

该函数用于在控制台上写入以空字符结尾的字符串。

## MATH.H

此头文件包含各种类型的函数，用于执行不同的算术、三角和对数运算，例如查找数字的正弦、余弦、正切、对数、指数和幂等等。此头文件包含以下重要函数：

| abs | sin | cos | tan | sinl | cosl |
| --- | --- | --- | --- | --- | --- |
| tanl | log | log10 | pow | sqrt | floor |
| sinh | cosh | tanh | logl | log10l | powl |
| exp | hypot | modf | fmod | fabs | ceil |

### int abs(int x)

abs 表示绝对值。绝对值是一个始终为正的值。该函数接受一个正或负的整数值并返回一个正整数值。abs() 函数始终返回正值。当我们给该函数的参数传递一个负整数值时，该函数将其转换为正值并作为正整数值返回。

### sin(double), cos(double), tan(double)

这些函数是三角函数，分别用于计算输入 double 值的正弦、余弦和正切。这些函数以 double 值作为参数，并返回输入值的正弦、余弦和正切。

### sinl(long double), cosl(long double), tanl(long double)

这些函数分别用于计算输入值的正弦、余弦和正切。这些函数与上述 sin()、cos() 和 tan() 函数类似，但主要区别在于这些函数以 long double 值作为参数，并分别返回输入值的正弦、余弦和正切。

### sinh(double), cosh(double), tanh(double)

这些函数称为双曲函数，分别用于计算输入值的双曲正弦、双曲余弦和双曲正切。这些函数以 double 值作为参数，并分别返回输入值的双曲正弦、双曲余弦和双曲正切。Following is the programming example that calculates the sin, cosine, and tangent of the input double values:

### 程序 # 14

```
Program # 14
#include <iostream.h>
#include <math.h>
int main()
{
double result, x = 0.5;
result = sin(x);
cout<<"The sin() of "<<x<<" = "<<result<<"\n";
result = cos(x);
cout<<"The cos() of "<<x<<" = "<<result<<"\n";
result = tan(x);
cout<<"The tan() of "<<x<<" = "<<result<<"\n";
}
```

### double log(double), double log10(double)

这些函数是对数函数，用于计算输入值的自然对数。log10 计算输入值的以 10 为底的对数。这些函数接受一个 double 或 long double 类型的参数，并以 double 或 long double 值返回对数。

### double pow(double base, double exponent)

该函数用于计算给定值的幂。它接受两个 double 或 long double 类型的参数。第一个参数指示底数值，而第二个参数指示指数或幂值。The following program demonstrates it in details:

