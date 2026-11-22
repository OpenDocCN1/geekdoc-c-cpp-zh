

![](img/c847567204fa5bd1eb37c1263c328704_597_0.png)

### 图 12.3. 程序 12.11 的输出屏幕。

### 说明

我们从用户处输入源文件名和目标文件名。假设源文件存在，因此程序中未添加任何错误检查代码。然后以读取模式打开源文件，以写入模式打开目标文件。我们一次从源文件中读取一个字符，并将其写入目标文件。此过程持续到源文件读取完毕。最后关闭两个文件。

```cpp
/* PROG 12.12 WORKING WITH TWO FILES AT A TIME */
#include <iostream.h>
#include <fstream.h>
#include <conio.h>
void main()
{
fstream f1, f2;
clrscr();
f1.open("names.txt", ios::out);
f1 << "Hari" << endl;
f1 << "Vijay" << endl;
f1 << "Ranjana" << endl;
f1.close();
f2.open("name.txt", ios::out);
f2 << "Pandey" << endl;
f2 << "Nath" << endl;
f2 << "Pandey" << endl;
f2.close();
f1.open("names.txt", ios::in);
f2.open("name.txt", ios::in);
char str[15];
while (f1.eof() == 0)
{
f1.getline(str, 15);
cout << str << " ";
f2.getline(str, 15);
cout << str << endl;
}
f1.close();
f2.close();
}
```

### 输出

- Hari Pandey
- Vijay Nath
- Ranjana Pandey

![](img/c847567204fa5bd1eb37c1263c328704_598_0.png)

### 图 12.4. 程序 12.12 的输出屏幕。

### 说明

在程序中，我们使用了两个文件：names.txt（存储了一些姓名）和 snames.txt（存储了姓氏）。我们同时打开这两个文件并显示全名。如果遇到第一个文件的末尾，则终止程序。

```cpp
/* PROG 12.13 COUNTING NUMBER OF CHARACTERS IN FILE */
#include <iostream.h>
#include <fstream.h>
#include <conio.h>
void main()
{
fstream rw;
char str[50];
int count = 0;
char ch;
clrscr();
rw.open("demo1.txt", ios::in);
cout << "Data read from file" << endl;
rw.get(ch);
while (rw.eof() == 0)
{
    cout.put(ch);
    rw.get(ch);
    count++;
}
cout << "\nNumber of character in file :- " << count << endl;
rw.close();
}
```

### 输出

从文件读取的数据
MPSTME, NMIMS UNIVERSITY MUMBAI
C 语言中的文件处理
文件中的字符数 :- 46

![](img/c847567204fa5bd1eb37c1263c328704_599_0.png)

### 图 12.5. 程序 12.13 的输出屏幕。

### 说明

该程序以读取模式打开文件 demo1.txt。它逐字符读取文件，并在每次迭代中递增计数。退出 while 循环后，count 显示文件中的字符数。注意，如果您通过手动查找字符数来交叉检查输出，则需要为换行符额外加 4。

## 12.6 文件随机访问

随机访问是指从文件中的任意位置随机读取数据。为此，我们需要先在文件中设置文件指针的位置，然后读取数据。C++ 文件流类提供了以下函数来操作文件中任意位置的文件指针。借助这些函数，我们可以以随机方式访问数据。

- (a) Seekg()
- (b) seekp()
- (c) tellg()
- (d) tellp()

函数 seekg 和 tellg 用于从文件读取时，即与获取指针（get pointer）一起使用，因此后缀为 g。函数 tellp 和 seekp 用于向文件写入时，即使用放置指针（put pointer）时，因此后缀为 p。seek（p/g）函数将指针移动到指定位置，tell（p/g）给出当前指针的位置。最常用的函数是 seekg，其语法如下：

```cpp
istream & seekg (streamoff off, ios::seek_dir dir);
```

off 是新的偏移量值，streamoff 是等价于 long 的 typedef，偏移量为正表示向前移动，为负表示向后移动，0 表示保持当前位置。文件中的第一个字节位于位置 0。dir 是查找方向。必须是以下枚举值之一：

- ios::beg 从流的开头查找。
- ios::cur 从流的当前位置查找。
- ios::end 从流的末尾查找。

- ifstream file;
- file.seekg(2, ios::beg); // 从开头算起的第三个字节。
- file.seekg(6, ios::cur); // 从当前位置向前移动 6 个字节。
- file.seekg(-5, ios::cur); // 从当前位置向后移动 5 个字节。
- file.seekg(-4, ios::end); // 从末尾向后移动 4 个字节。
- file.seekg(0, ios::cur); // 保持当前位置。

与 seekg 类似，可以使用 seekp 在打开用于写入的文件内移动指针。函数 tellg 和 tellp 可用于通过打开文件并将指针移动到文件末尾来查找文件中的字节数。用法如下：

```cpp
ofstream file("num.txt", ios::ate);
```

```cpp
cout << file.tellp() << endl;
```

打开文件时，指针位于文件末尾，tellp 将返回文件中的字节数。同样，可以使用 tellg，如下所示：

```cpp
ifstream file("num.txt", ios::in);
```

```cpp
file.seekg(0, ios::end);
```

```cpp
cout << file.tellg() << endl;
```

以读取模式打开文件时，文件指针位于文件开头，因此我们使用 seekg 将指针移动到文件末尾。

现在让我们看几个使用这些函数的程序。

```cpp
/* PROG 12.14 REVERSING FILE CONTENTS */
#include <iostream.h>
#include <fstream.h>
#include <conio.h>
void main()
{
fstream file;
int count, x = 1;

char ch;
clrscr();
file.open("num.txt", ios::in);
cout << "file contents";
cout << endl;
while (file.eof() == 0)
{
  file.get(ch);
  cout.put(ch);
}
cout << endl;
cout << "Reversing contents";
cout << endl;
file.clear();
file.seekg(0, ios::end);
count = file.tellg();
while (x < count)
{
  file.seekg(-x, ios::end);
  file.get(ch);
  cout.put(ch);
  x++;
}
cout << endl;
file.close();
getch();
}
```

### 输出

file contents
Love is blind
I Love programming
Reversing contents
gnimmargorp evol I
dnilb si evol.

### 说明

最初以读取模式打开文件并显示其内容。随后文件到达末尾并设置错误位。必须清除此文件结束位，否则在将指针设置到文件最后一个字符后将无法从文件中读取。然后按如下方式找出文件中的字符数：

```cpp
file.seekg(0, ios::end);
count = file.tellg();
```

现在，要显示文件的逆序内容，我们从 1 开始，一直持续到 x <= count。当 x = 1 时，我们按如下方式从末尾读取第一个字符：

```cpp
file.seekg(x, ios::end);
file.get(ch);
```

使用 cout.put(ch) 显示该字符。随着 x 递增，我们得到第二个字符，依此类推。

```cpp
/* PROG 12.15 RANDOM ACCESS DEMO, PRINTING NAME "PARI" */
#include <iostream.h>
#include <fstream.h>
#include <conio.h>
void main()
{
fstream file;
char ch;
clrscr();
file.open("alpha.txt", ios::out);
file << "ABCDEFGHIJKLMNOPQRSTUV";
file.close();
file.open("alpha.txt", ios::in);
//file character is at 0 pos
//16th byte from beginning
file.seekg(15, ios::beg);
file.get(ch);
cout << ch; //prints P
//first character from the beginning
file.seekg(0, ios::beg);
file.get(ch);
cout << ch; //prints A
//11th character from end Z at -3, 'R'
file.seekg(-5, ios::end);
file.get(ch);
cout << ch; //prints R
//10th character from current position
//including current pos 'I'
file.seekg(-10, ios::cur);
file.get(ch);
cout << ch; //prints I
cout << endl;
file.close();
}
```

### 输出

PARI

![](img/c847567204fa5bd1eb37c1263c328704_603_0.png)

### 图 12.6. 程序 12.15 的输出屏幕。

### 说明

该程序在适当位置插入了注释，因此相当自解释。如果在文件中放置 \n（如程序中所示），则从 -3 位置开始计数 z，否则从 -1 位置开始计数 z（删除 \n）。

```cpp
/*PROG 12.16 COUNTING LINES AND CHARACTERS */

#include <iostream.h>
#include <fstream.h>
#include <stdio.h>

void main()
{
 fstream file;
 int lines=0, count=0;
 char ch;
 file.open("temp.txt", ios::out);
 cout << "Enter some text\n";
 cin.get(ch);
 while (ch != 'EOF')
 {
 file.put(ch);
 cin.get(ch);
 }
 file.close();
 file.open("temp.txt", ios::in);
 while (file.eof() == 0)
 {
 file.get(ch);
```

