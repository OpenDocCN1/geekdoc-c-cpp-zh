

```cpp
rw.open("demo1.txt", ios :: out);
char str[50];

cout << "ENTER A STRING" << endl;
cin.getline(str, 50);

rw << str << endl;

rw.close();

rw.open("demo1.txt", ios :: in);
rw.getline(str, 50);
cout << "STRING READ FROM FILE" << endl;
cout << str << endl;
rw.close();
}
```

输出：

ENTER A STRING
Hello pandey
STRING READ FROM FILE
Hello pandey

解释：使用 fstream 类的对象，可以通过 open 函数以读写两种模式打开文件。最初，文件以写入模式打开，如下所示：

```cpp
rw.open("demo1.txt", ios :: out);
```

第二个参数是文件打开标志。ios 是一个类，out 是该类的属性。两者合写为 ios :: out，表示我们已以写入模式打开文件 demo1.txt。同样，如果文件不存在，则会创建它。如果文件已存在，则其中的所有内容将被清除。从标准输入流获取一个字符串，并通过 rw << str << endl; 写入文件，然后通过调用 close 方法关闭文件，如下所示：

```cpp
rw.close();
```

文件关闭会清除与文件 demo1.txt 相关的所有缓冲区，并将文件 demo1.txt 从 fstream 对象 rw 中分离。必须关闭文件，因为随着字符写入文件，指针会在文件中前进；在将字符串 str 写入文件后，指针将前进 sizeof(str) 字节。要将指针移回文件开头并以读取模式重新打开文件，必须关闭文件。

要读取刚才输入的内容，我们需要再次打开文件。但这次使用 ios :: in 标志以读取模式打开。该标志以读取模式打开文件 demo1.txt。我们通过以下方式从文件中读取字符串：

```cpp
rw.getline(str, 50);
```

这将通过 rw 从文件指针读取字符串，并将字符串存储在 str 中。然后使用标准输出流 cout 将读取的字符串显示回屏幕。

```cpp
/*PROG 12.7 READING AND WRITING THE SAME FILE IN ONE PROGRAM VER 2 */
#include <iostream.h>
#include <fstream.h>
#include <conio.h>
void main()
{
fstream rw;
rw.open("demo1.txt", ios :: out | ios :: in);
char str[50];
clrscr();
cout << "Enter a string" << endl;
cin.getline(str, 50);
rw << str << endl;
rw.seekg(ios :: beg);
rw.getline(str, 50);
cout << "String read from file" << endl;
cout << str << endl;
rw.close();
}
```

输出：
Enter a string
MPSTME, NMIMS UNIVERSITY MUMBAI
String read from file
MPSTME, NMIMS UNIVERSITY MUMBAI

![](img/c847567204fa5bd1eb37c1263c328704_591_0.png)

图 12.1. 程序 12.7 的输出屏幕

解释：可以通过使用按位或符号（|）对标志进行或运算，以多种模式打开文件。给出的语句如下：

```cpp
rw.open("demo1.txt", ios :: out | ios :: in);
```

该语句以读写方式打开文件“demo1.txt”。最初，文件指针位于文件开头。从键盘读取字符串并写入文件后，指针会前进 len 个位置，其中 len 是写入文件 demo1.txt 的字符串长度。要从文件中读回字符串，指针必须位于文件开头。为此，我们使用了 seekg 函数（稍后详细讨论），该函数将文件指针从开头（第二个参数）移动到第 0 个字节（第一个参数）。现在我们可以从文件中读取。字符串被读取并显示。

```cpp
/*PROG 12.8 READING AND WRITING MOBILE DETAIL */
#include <iostream.h>
#include <fstream.h>
void main()
{
fstream rw;
rw.open("demo2.txt", ios :: out);
char mcomp[20], model[10];
float price;
cout << "Enter the mobile model" << endl;
cin.getline(model, 10);
cout << "Enter the mobile company" << endl;
cin.getline(mcomp, 20);
cout << "Enter the mobile price" << endl;
cin >> price;
rw << model << endl << mcomp << endl << price << endl;
rw.close();
rw.open("demo2.txt", ios :: in);
rw.getline(model, 10);
rw.getline(mcomp, 20);
rw >> price;
cout << "Mobile details read from file" << endl;
cout << "Model : " << model << endl;
cout << "Company : " << mcomp << endl;
cout << "Price : " << price << endl;
rw.close();
}
```

输出：
Enter the mobile model
z550i
Enter the mobile company
Sony
Enter the mobile price
8000
Mobile details read from file
Model :- z550i
Company :- Sony
Price :- 8000

![](img/c847567204fa5bd1eb37c1263c328704_593_0.png)

图 12.2. 程序 12.8 的输出屏幕。

解释：该程序很简单。我们从键盘输入移动设备详细信息，将其写入文件并关闭文件。我们以读取模式打开文件，从文件中读取移动设备详细信息并在屏幕上显示。

## 12.5 检查文件结束

当文件以读取模式打开时，只要文件打开且未遇到文件结束，就可以从文件中读取数据。可以通过两种方式检查文件结束：

- (A) 在第一种方法中，可以将文件流对象写在 while 循环中，如下所示：

```cpp
while (filestr)
{
read from file pointer by filestr;
process data;
}
```

只要我们在读取，filestr 就返回非零值。一旦遇到文件结束，filestr 返回零，while 循环终止。

- (B) 第二种方法也是最常用的方法，即使用 eof() 函数查找文件。只要文件中有数据，即未到达文件结束，eof() 函数就返回零。一旦到达文件结束，eof() 函数就返回非零值。它可以与 while 循环一起使用，如下所示：

```cpp
while (filestr.eof() == 0) or while (filestr.eof())
{
read from file pointer by filestr;
process data;
}
```

```cpp
/*PROG 12.9 DEMO OF EOF FUNCTION AND APPEND MODE */
#include <iostream.h>
#include <fstream.h>
#include <conio.h>
void main()
{
fstream rw;
char str[100];
clrscr();
rw.open("demo.txt", ios :: in);
cout << "data read from file" << endl;
while (rw.eof() == 0)
{
rw.getline(str, 100);
cout << str << endl;
}
rw.close();
rw.open("demo.txt", ios :: app);
cin.getline(str, 100);
rw << str << endl;
rw.close();
rw.open("demo.txt", ios :: in);
cout << "File with append data \n";
while (rw.eof() == 0)
{
rw.getline(str, 100);
cout << str << endl;
}
rw.close();
getch();
}
```

输出：
data read from file
This program for checking end of file
Hello C ++
File with append data
This program for checking end of file
Hello C ++

解释：文件 demo.txt 最初以读取模式打开。只要我们在从文件中读取，eof 函数就返回 0。一旦到达文件结束，eof 函数就返回非零值。我们从文件中读取，直到 eof 函数返回 0。在 while 循环的每次迭代中，我们读取最多 99 个字符的字符串 str。一旦遇到文件结束，while 循环终止。我们关闭文件，并使用 ios :: app 标志以追加模式打开文件。当文件以追加模式打开时，文件指针位于文件末尾。用户输入的要追加到文件的字符串会被追加到文件中。再次关闭文件。接下来，文件以读取模式打开并显示，显示追加的字符串连同追加前的原始内容。

```cpp
/* PROG 12.10 TO READING AND WRITING USING GET AND PUT */
#include <iostream.h>
#include <fstream.h>
#include <stdio.h>
void main()
{
fstream rw;
char ch;
rw.open("temp.txt", ios :: in | ios :: out);
cout << "Enter some data " << endl;
cin.get(ch);
while (ch != EOF)
{
rw.put(ch);
cin.get(ch);
}
rw.seekg(0, ios :: beg);
while (rw.eof() == 0)
{
cout.put(ch);
rw.get(ch);
}
rw.close();
}
```

输出：
Enter some data
Hari Mohan Pandey faculty in CSE Dept.(Enter F6 or Ctrl+Z)Z
Hari Mohan Pandey faculty in CSE Dept.(Enter F6 or Ctrl+Z)

解释：put 和 get 两个函数允许我们顺序写入和读取文件。我们以读写模式打开文件 temp.txt。我们提示用户输入一些数据。数据使用 get 逐字符扫描，并使用 put 逐字符写入文件。当用户输入 F6 或 Ctrl+Z 时，第一个 while 循环终止。然后通过编写 rw.seekg(0, ios :: beg) 将指针移动到文件开头。现在，我们逐字符从文件中读取，直到到达文件结束。EOF 是在文件 stdio.h 中定义的宏，其 ASCII 值为 26。

```cpp
/*PROG 12.11 FILE COPYING USING GET AND PUT */
#include <iostream.h>
#include <fstream.h>
#include <conio.h>

void main()
{
    fstream source, dest;
    char sfile[15], dfile[15];
    char ch;
    clrscr();
    cout << "Enter the source file name" << endl;
    cin >> sfile;
    source.open(sfile, ios :: in);
    cout << "Enter the destination file name" << endl;
    cin >> dfile;
    dest.open(dfile, ios :: out);
    while (source.eof() == 0)
    {
        source.get(ch);
        dest.put(ch);
    }
    source.close();
    dest.close();
}
```

输出：
Enter the source file name
Hari.txt
Enter the destination file name
Pandey.txt

