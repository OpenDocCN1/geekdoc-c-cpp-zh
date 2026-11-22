

## 程序 18.1. 创建字符文件并从文件中读取字符

```cpp
#include <fstream.h>

int main(void)
{
    ofstream fout;
    char ch;

    fout.open("text.dat");

    cout << "Enter a character and type 'q' to terminate\n";
    cin >> ch;
    while (ch != 'q')
    {
        fout.put(ch);
        cin >> ch;
    }

    fout.close();
    cout << "The contents of the file text" << "\n";

    ifstream fin;
    fin.open("text.dat");
    while (!fin.eof())
    {
        fin.get(ch);
        cout << ch;
    }
    fin.close();

    return 0;
}
```

### 输入-输出

Enter a character and type 'q' to terminate
abc...
The contents of the file text
abc...

### 说明

在程序 18.1 中，fout 被声明为 ofstream 类型的对象，用于表示以输出模式打开的文件 text.dat。char 变量 ch 用于一次接受一个字符，其内容被写入文件。语句 fout.open("text.dat"); 以输出模式打开文件 text.dat，此时对象 fout 表示该文件，并用于将接受的字符写入文件。

以下代码段会不断接受字符并将其写入文件，直到我们输入字符 'q'：

```cpp
cin >> ch;
while (ch != 'q')
{
    fout.put(ch);
    cin >> ch;
}
```

一旦输入字符 'q'，由于条件 (ch!='q') 计算结果为 false，循环退出。此时，文件中包含在输入 'q' 之前输入的所有字符。然后通过语句 fout.close(); 关闭文件。应关闭文件，因为在随后的代码中我们将以输入模式重新打开同一文件。

fin 被声明为 ifstream 类型的对象，刚刚创建的文件 text.dat 通过语句 fin.open("text.dat"); 以输入模式打开。此时，对象 fin 表示该文件，并在读取文件内容时使用。

负责读取文件内容并在屏幕上显示的代码段是：

```cpp
while (!fin.eof())
{
    fin.get(ch);
    cout << ch;
}
```

只要未到达文件末尾，文件中的每个字符都会被读入变量 ch 并在屏幕上显示。

然后通过语句 fin.close(); 关闭文件。这里使用 close() 显式关闭文件并非强制性的。这是因为对象 fin 在 main() 退出后超出作用域，由于 fin 是 ifstream 类的对象，该类的析构函数会被执行，从而销毁 fin。一旦析构函数执行，对象所代表的文件也会被关闭。

## 18.6.2 字符串 I/O - << 运算符和 getline() 成员函数

插入运算符 << 已被重载，用于将内置类型数据写入文件流。我们可以写入 int 类型、float 类型甚至字符串的值。所有这些都出现在运算符的右侧，而文件流对象出现在运算符的左侧。在本程序中，我们使用插入运算符将字符串写入文件：

```cpp
fout << "Object Oriented Programming\n";
```

其中 fout 是 ofstream 类的对象，表示一个输出文件流。该语句执行时，将双引号内的字符串写入文件。

getline() 成员函数属于 ifstream 类，用于将文件中的字符串读入缓冲区。其用法语法如下：

```cpp
fin.getline(buffer, size);
```

从对象 fin 表示的文件中读取 size 个字符，或直到遇到换行符（以先发生者为准），并将其读入缓冲区。

## 程序 18.2 创建包含字符串的文件并从文件中读取字符串

```cpp
#include <fstream.h>
int main(void)
{
    ofstream fout;

    fout.open("strings.dat");

    fout << "Data Encapsulation\n";
    fout << "Polymorphism\n";
    fout << "Inheritance\n";

    fout.close();

    ifstream fin;
    char str[20];

    fin.open("strings.dat");
    cout << "The contents of the file strings.dat \n";
    while(!fin.eof())
    {
        fin.getline(str, 20);
        cout << str << "\n";
    }
    fin.close();

    return 0;
}
```

### 输入-输出

The contents of the file strings.dat
Data Encapsulation
Polymorphism
Inheritance

### 说明

在程序 18.2 中，fout 被声明为 ofstream 类型的对象，用于表示要创建的文件 strings.dat。语句 fout.open("strings.dat"); 以输出模式打开文件 strings.dat。此时，对象 fout 表示该文件，并用于将字符串写入文件。以下语句将三个字符串写入文件：

```cpp
fout << "Data Encapsulation\n";
fout << "Polymorphism\n";
fout << "Inheritance\n";
```

然后通过语句 fout.close(); 关闭文件，因为我们需要重新打开文件以进行读取。

fin 被声明为 ifstream 类型的对象，str 被声明为大小为 20 的 char 类型数组。我们通过语句 fin.open("strings.dat"); 以输入模式打开文件 strings.dat。此时，对象 fin 表示文件 strings.dat，并用于读取其中包含的字符串。以下代码段负责从文件中读取每个字符串并在屏幕上显示：

```cpp
while(!fin.eof())
{
    fin.getline(str, 20);
    cout << str << "\n";
}
```

只要未到达文件末尾，文件中的每个字符串都会被读入 char 数组 str 并在屏幕上显示。然后通过语句 fin.close() 关闭文件 strings.dat。再次注意，使用 close() 显式关闭文件并非强制性的。这是因为对象 fin 在 main() 退出后超出作用域，由于 fin 是 ifstream 类的对象，该类的析构函数会被执行，从而销毁 fin。一旦析构函数执行，对象所代表的文件也会被关闭。

## 18.6.3 混合数据 I/O—重载的插入运算符 (<<) 和提取运算符 (>>)

插入运算符 << 已被重载，用于将内置类型（int、char、float 等）数据写入文件。

```cpp
fout << 125 << "\n";
fout << 's' << "\n";
fout << 123.56 << "\n";
```

其中 fout 是 ofstream 类型的对象，上述都是有效语句，它们将运算符 << 右侧的值写入由流对象 fout 表示的文件。需要注意的是，换行符用于分隔文件中的每个数据项。之所以需要，是因为文本文件按文本行组织，而在从文件中读取数据项时会用到这一属性。

同样，提取运算符 >> 也已被重载，用于从文件中读取内置类型（int、char、float 等）数据。

```cpp
fin >> i;
fin >> c;
fin >> f;
```

其中 fin 是 ifstream 类型的对象，上述都是有效语句，它们将由对象 fin 表示的文件中由换行符分隔的值读入变量 i、f 和 c。

## 程序 18.3 创建包含混合类型数据的文件并从文件中读取数据

```cpp
#include <fstream.h>
int main(void)
{
    ofstream fout;
    int i = 2345;
    float f = 315.25;
    char c = 'a';

    fout.open("mixed.dat");

    fout << i << "\n";
    fout << f << "\n";
    fout << c << "\n";

    fout.close();

    cout << "The contents of the file mixed.dat \n";
    ifstream fin;
    fin.open("mixed.dat");

    fin >> i;
    cout << i << " \n";
    fin >> f;
    cout << f << " \n";
    fin >> c;
    cout << c << " \n";

    fin.close();

    return 0;
}
```

### 输入/输出

The contents of the file mixed.dat
12345
315.25
a

### 说明

程序 18.3 的工作原理与前两个程序类似，区别在于本程序创建的文件 mixed.dat 存储混合类型的数据，并将其读取并在屏幕上显示。

## 18.7 二进制文件

当我们需要处理由记录组成的数据库时，二进制文件非常有用。由于记录通常包含异构数据类型，二进制文件有助于优化存储空间，并且与文本文件相比，文件 I/O 速度更快。

### 18.7.1 对象 I/O - write() 和 read() 成员函数

ofstream 提供了成员函数 write()，用于将二进制数据写入文件。其用法语法如下：

```cpp
fout.write((char*) &variable, sizeof(variable));
```

fout 是 ofstream 类型的对象。该函数需要两个参数。第一个参数是变量的地址，其内容将被写入文件，第二个参数是变量的大小

