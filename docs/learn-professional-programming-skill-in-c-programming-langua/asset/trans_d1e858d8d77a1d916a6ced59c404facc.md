

## Program

```cpp
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
int value;
value = 12345; //five-digit integer value
cout.width(5); //define the text field width 5
cout<<value<<"\n";

value = 1234; //four-digit integer value
cout.width(5); //define the text field width 5
cout<<value<<"\n";

value = 123; //three-digit integer value
cout.width(5); //define the text field width 5
cout<<value<<"\n";

value = 12; //two-digit integer value
cout.width(5); //define the text field width 5
cout<<value<<"\n";

value = 1; //one-digit integer value
cout.width(5); //define the text field width 5
cout<<value;

getch();
return 0;
}
```

## Program # 4

编写一个程序，用 '$' 符号填充上述三角形输出中前面的空列，以产生以下输出：

```
12345
$1234
$$123
$$$12
$$$$1
```

## Program

```cpp
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
 int value;
 cout.fill('$'); //fill the empty columns of the text field
 //by '$' symbol
 value = 12345; //five-digit integer value
 cout.width(5); //define the text field width 5
 cout<<value<<endl;
 value = 1234; //four-digit integer value
 cout.width(5); //define the text field width 5
 cout<<value<<endl;
 value = 123; //three-digit integer value
 cout.width(5); //define the text field width 5
 cout<<value<<endl;
 value = 12; //two-digit integer value
 cout.width(5); //define the text field width 5
 cout<<value<<endl;
 value = 1; //one-digit integer value
 cout.width(5); //define the text field width 5
 cout<<value;
 getch();
 return 0;
}
```

## Program # 5

编写一个程序，将任意十进制数转换为八进制和十六进制数。

## Program

```cpp
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
int number;
cout<<"Enter any decimal number = ";
cin>>number;
cout<<"Octal = "<<oct<<number<<"\n";
cout<<"Hexadecimal = "<<hex<<number;
getch();
return 0;
}
```

## Program # 6

编写一个程序，在文本字段的左侧显示不同的值，并用“@”符号填充文本字段中剩余的空列。

## Program

```cpp
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
cout.fill('@'); //set the fill character @
//Set text on the left side of the text field
cout.setf(ios::left, ios::adjustfield);
//Set width of the text field 10 for integer value
cout.width(10);
cout<<1234<<"\n";
//Set text on the left side of the text field
cout.setf(ios::left, ios::adjustfield);
//Set width of the text filed 15 for alphabetic value
cout.width(15);
cout<<"Pakistan";
getch();
return 0;
}
```

该程序的输出如下：

```
1234@@@@@@@@@
Pakistan@@@@@@@@@@
```

## Program # 7

编写一个程序，在文本字段的右侧显示不同的值，并用“@”符号填充文本字段中剩余的前置空列。

## Program

```cpp
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
cout.fill('@');
//Set text on the right side of the text field
cout.setf(ios::right, ios::adjustfield);
//Set width of the text field 10 for integer value
cout.width(10);
cout<<1234<<"\n";
//Set text on the right side of the text field
cout.setf(ios::right, ios::adjustfield);
//Set width of the text field 15 for alphabetic value
cout.width(15);
cout<<"Pakistan";
getch();
return 0;
}
```

该程序的输出如下：

```
@@@@@@@@@1234
@@@@@@@@@@Pakistan
```

## Program # 8

编写一个程序，以科学计数法形式显示简单的浮点数值。

## Program

```cpp
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
float x;
cout<<"Enter any float value = ";
cin>>x;
cout.setf(ios::scientific, ios::floatfield);
cout<<x;
getch();
return 0;
}
```

该程序对不同浮点数值的输出如下：
输入任意浮点数值 = 12.3
1.23e+01
输入任意浮点数值 = 0.001
1e-03
输入任意浮点数值 = 123.45
1.2345e+02

上述程序将任何简单浮点数值转换为科学计数法形式。输出 1.23e+01、1e-03 和 1.2345e+02 分别是 12.3、0.001 和 123.45 的科学计数法形式。在科学计数法形式中，符号 e 表示指数，而加号 + 表示正指数，减号 - 表示负指数，在加号 + 和减号 - 之后的 01、03 和 02 表示小数点从左向右或从右向左移动的位数。当小数点从右向左移动时，指数为正；否则指数为负。

## Program # 9

编写一个程序，将任意浮点数值的科学计数法形式转换为简单的固定记数法形式。

## Program

```cpp
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
float x;
cout<<"Enter float value in scientific notation form = ";
cin>>x;
cout.setf(ios::fixed, ios::floatfield);
cout<<x;
getch();
return 0;
}
```

该程序对不同数值的输出如下：输入科学计数法形式的浮点数值 = 1.23e+01 12.3 输入科学计数法形式的浮点数值 = 1e-03 0.001 输入科学计数法形式的浮点数值 = 1.2345e+02 123.45

## Program # 10

编写一个程序，显示任意正数及其正号 +。

## Program

```cpp
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
cout.setf(ios::showpos);
cout<<2;
getch();
return 0;
}
```

该程序的输出如下：
+2

## Program # 11

编写一个程序，将小数点和零追加到任意数值。

## Program

```cpp
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
float x;
cout<<"Enter any numeric value = ";
cin>>x;
cout.setf(ios::showpoint);
cout<<x;
getch();
return 0;
}
```

该程序的输出如下：
输入任意数值 = 12
12.000000
输入任意数值 = 45.5
45.500000
输入任意数值 = 3.48
3.480000

## The istream Class

istream 类表示输入流。该类派生自 ios 类，并为流上的不同输入操作而声明。ios_base 类和 ios 类的成员函数和成员数据被继承到此类中，并且此类还声明了各种成员函数，用于流上的格式化和非格式化输入操作。该类提供标准对象 cin，用于执行输入操作。可以通过此对象调用此类的成员函数。以下是此类成员函数的详细信息：

| 函数 | 描述和声明 |
| :--- | :--- |
| gcount() | 该函数返回从输入流中最后提取的非格式化字符数。它用于计算给定字符串中的字符数（包括空字符）。如果文本包含五个字符，则它返回大小 6，因为它还计算字符串的最后一个空字符。该函数的一般声明如下：int gcount(); |
| get() | 该函数用于从输入流中读取单个字符或字符块。该函数的一般声明如下：int get(void); get(char *str); get (char* Array_name, int Array_size ); get() 函数的第一个声明从输入流中读取一个字符，并将其 ASCII 码返回给整型变量。get() 函数的第二个声明读取一个字符并将其赋给参数 *str。get() 函数的第三个声明从输入流中读取单个字符或字符块，并将读取的字符存储到数组 Array_name 中。该声明读取字符，直到输入的字符数等于第二个参数 Array_size 的值，或者输入了换行符。如果输入序列中到达文件末尾或输入操作期间发生错误，字符读取过程也会停止。 |

