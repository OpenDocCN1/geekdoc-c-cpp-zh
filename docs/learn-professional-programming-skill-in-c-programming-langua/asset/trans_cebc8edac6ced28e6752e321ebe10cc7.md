

## 程序 # 21

编写一个程序，在屏幕同一行上显示两条消息，使第二条消息在第一条消息最后一个字符之后的第五列显示。

## 程序

```cpp
#include<iostream>
#include<iomanip>
#include<conio.h>
using namespace std;
int main()
{
cout<<"Welcome"<<setw(14)<<"Pakistan";
getch();
return 0;
}
```

该程序的输出如下：
Welcome Pakistan

在上述程序中，第一个文本字段的宽度为14列，第一个文本的大小为7个字符。因此，它仅占用了文本字段的前7列，文本字段的剩余七列为空。第二个文本“Pakistan”在屏幕上的第14列之后，在同一行文本字段外部显示，因为屏幕的前14列已分配给第一个文本。

## 程序 # 22

编写一个程序，设置浮点精度，仅显示任何浮点值小数点后三位数字。

## 程序

```cpp
#include<iostream>
#include<iomanip>
#include<conio.h>
using namespace std;
int main()
{
float value = 2.45671;
cout<<setprecision(3)<<value;
getch();
return 0;
}
```

该程序将显示以下输出：
2.457

上述程序将始终显示任何浮点值小数点后三位数字，并跳过其余数字。

## 程序 # 23

编写一个程序，为浮点值设置不同的浮点精度，并在不同精度设置下显示33/9的结果。

## 程序

```cpp
#include<iostream>
#include<iomanip>
#include<conio.h>
using namespace std;
int main( )
{
float result;
result = (float) 33/9;
//Display five digits after the decimal point
cout<<setprecision(5);
cout<<result<<"\n";
result = (float) 33/9;
//Display four digits after the decimal point
cout<<setprecision(4);
cout<<result<<"\n";
result = (float) 33/9;
//Display three digits after the decimal point
cout<<setprecision(3);
cout<<result<<"\n";
result = (float) 33/9;
//Display two digits after the decimal point
cout<<setprecision(2);
cout<<result<<"\n";
result = (float) 33/9;
//Display one digit after the decimal point
cout<<setprecision(1);
cout<<result<<"\n";
getch();
return 0;
}
```

该程序的输出如下：
3.66667
3.6667
3.667
3.67
3.7

## 程序 # 24

编写一个程序，定义文本字段宽度为7，在文本字段中显示上述程序的输出，并用‘#’符号填充文本字段前面的空列。

## 程序

```cpp
#include<iostream>
#include<iomanip>
#include<conio.h>
using namespace std;
int main()
{
float result;
cout<<setfill('$');
result = (float) 33/9;
cout<<setw(7); //set the text field width 7
//Display five digits after the decimal point
cout<<setprecision(5);
cout<<result<<"\n";
result = (float) 33/9;
cout<<setw(7);
//Display four digits after the decimal point
cout<<setprecision(4);
cout<<result<<"\n";
result = (float) 33/9;
cout<<setw(7);
//Display three digits after the decimal point
cout<<setprecision(3);
cout<<result<<"\n";
result = (float) 33/9;
cout<<setw(7);
//Display two digits after the decimal point
cout<<setprecision(2);
cout<<result<<"\n";
result = (float) 33/9;
cout<<setw(7);
//Display one digit after the decimal point
cout<<setprecision(1);
cout<<result<<"\n";
getch();
return 0;
}
```

该程序的输出如下：

```
3.66667
#3.6667
##3.667
###3.67
####3.7
```

## iostream 类

此类同时派生自iostream和ostream类，用于流上的输入和输出操作。此类的对象继承istream和ostream类的所有成员函数和成员数据。以下图表显示了流类的关系：

![](img/0e3637a7676877edf76226450b62eb23_459_0.png)

## 文件流

文件是存储在计算机硬盘上的数据集合。文件的数据永久存储在计算机磁盘上，可以检索、更新和删除。C++编程语言允许我们对磁盘文件执行不同的操作。我们可以对磁盘文件执行不同的操作，例如创建新文件、从磁盘删除现有文件、更新磁盘上的现有文件以及在文件中搜索等。C++编程语言还允许我们从磁盘文件读取数据并将数据写入磁盘文件，并将其永久保存在计算机内存中。辅助存储器设备用于以文件形式永久存储数据。C++编程语言提供了称为文件流类的特殊流类。这些流类用于对磁盘文件执行输入/输出操作。文件流类在头文件fstream.h中声明。因此，在使用磁盘输入/输出流类时，必须包含此头文件和iostream.h头文件。以下是文件流类的详细信息：

- ifstream 类
- ofstream 类
- fstream 类

### ifstream 类

ifstream表示输入文件流。此类的对象从磁盘文件读取数据并将其发送到输出设备。它派生自istream类。ios_base、ios和istream类的成员函数在此类中被继承。如果要从任何磁盘文件读取数据，则首先创建此类的对象，通过此类的对象打开指定文件，然后从打开的文件读取数据。读取数据后，关闭打开的文件并销毁对象。以下是声明此类对象的一般语法：

```
ifstream object_name;
```

### ifstream 类的成员函数

ifstream 类提供以下成员函数：

| 函数 | 描述与声明 |
| :--- | :--- |
| open() | 此函数用于以指定模式打开磁盘文件以读取数据。其一般声明如下：`void open(const char *filename, mode);` 此函数接受两个参数。第一个参数 `filename` 指定包含要打开的磁盘文件名的常量字符串。第二个参数 `mode` 指定要以何种模式打开文件。参数 `mode` 是 `openmode` 类型的对象，包含一个或多个在 `ios_base` 类中定义并在 `ios` 类中继承的位掩码值。mode 参数定义的不同常量值如下：**ios::app**：此常量值用于在文件末尾添加数据。它将文件指针移动到文件末尾，并将读取的数据追加到文件中现有数据的末尾。**ios::ate**：此常量值用于打开文件并将文件指针的当前位置移动到文件末尾。**ios::binary**：此常量值用于以二进制模式打开文件。**ios::in**：此常量值用于仅打开文件进行读取。**ios::out**：此常量值用于仅打开文件进行写入。**ios::trunc**：此常量值用于擦除现有文件的内容。如果以此模式打开文件，则它会删除其先前的内容并将其大小设置为零。 |
| close() | 此函数用于关闭当前打开的文件。此函数的一般声明如下：`void close(void);` |
| is_open() | 此函数用于检查文件是否打开。如果文件已打开，则此函数返回 true 或非零值，否则返回 false 或零。其一般声明如下：`int is_open(void);` |
| rdbuf() | 此函数用于返回文件缓冲区。其一般声明如下：`filebuf * rdbuf();` |

### ofstream 类

ofstream表示输出文件流。此类的对象从输入设备读取数据并将其写入磁盘文件。它派生自ostream类。ios_base、ios和ostream类的成员函数在此类中被继承。如果要在任何磁盘文件中写入数据，则创建此类的对象，通过此类的对象打开指定文件，然后将数据写入打开的文件。在磁盘文件中写入数据后，关闭打开的文件并销毁对象。以下是声明ofstream类对象的一般语法：

```
ofstream object_name;
```

### ofstream 类的成员函数

此类提供三个成员函数：open()、is_open() 和 close()。这些函数已在上面的ifstream成员函数表中详细介绍：

## 程序 # 25

编写一个程序，从键盘读取一个字符并将其存储在磁盘文件中。

## 程序

```cpp
#include<iostream>
#include<fstream>
#include<conio.h>
using namespace std;
int main()
{
    ofstream r; //create an object of class ofstream
    char ch;
    r.open("test.txt", ios::app); //open a file "test.txt" in append mode
    cin.get(ch); //read a character from the keyboard
    r<<ch; //write a character into the file
    r.close(); //close a file
    getch();
    return 0;
}
```

