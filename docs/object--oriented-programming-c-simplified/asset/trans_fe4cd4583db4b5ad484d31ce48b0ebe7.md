

该对象附带一个streambuf派生对象，两个类协同工作；istream类负责格式化，streambuf类负责低级缓冲输入。该类提供多种输入处理方法，如get、getline、read、peek、gcount、ignore、eatwhite、putback等。该类还包含重载的提取运算符>>，用于处理所有数据类型，如int、signed int、char、long、double、float、long double。提取运算符还重载用于处理streambuf和istream类型的对象。

### 3. istream_withassign 类

istream_withassign类是一种允许对象赋值的istream变体。预定义对象cin是此类的对象，因此可在运行时重新赋值给不同的istream类。

### 4. ostream_withassign 类

ostream_withassign类是允许对象赋值的ostream变体。预定义对象cout、cerr和clog是此类的对象，因此可在运行时重新赋值给不同的ostream对象。

## 11.3 非格式化输入/输出

到目前为止，所有程序都借助cin和cout进行输入，未使用任何格式化函数。因此，将数据用作输入和输出的一般语法如下：

```
cin >> data1 >> data2 >> data3 >> ..... >> data n;
cout << data1 << data2 << data3 << ... << data n;
```

其中data1、data2等为int、char、float等类型的变量。

数据在输入时按原样扫描，显示时也按原样显示。这是因为运算符>>和<<已为所有基本类型（如int、char、unsigned、float等）重载。

对于字符串数据，输入在遇到第一个空白字符（如制表符或空格）时中断。同样，读取int、float等时，输入必须与接受它的变量类型匹配。

在讨论如何格式化输入和输出数据之前，我们先了解一些用于输入和输出字符、扫描和打印字符串的函数。

### 1. get函数

该函数用于从键盘扫描单个字符。使用get函数有两种不同的语法。

- (a) void cin.get(char);
- (b) char cin.get();

在第一种语法中，get函数接受char类型的参数。用法如下：

```
char x;
cin.get(x);
```

从键盘输入的字符存入x。在第二种语法中，输入的字符由get函数返回。用法如下：

```
char x = cin.get();
```

### 2. put函数

put函数用于将单个字符输出到屏幕。其一般语法如下：

```
void put(char);
```

要显示的字符作为参数传递给put函数。用法如下：

```
char x = 'P';
cout.put(x);
```

我们甚至可以将ASCII值传递给put函数，它在内部转换为对应的字符，即：

```
cout.put(97)
```

将显示a。

### 3. getline函数

函数语法如下：

```
istream& getline(char *pch, int ncount, char delim = '\n');
```

我们在之前的多个程序中见过此函数的用法。getline函数将字符扫描到数组pch中，直到扫描了nCount-1个字符或遇到delim，默认值为'\n'。示例：

```
char str[20];
cin.getline(str, 20, '$');
```

该函数扫描前19个字符，或在首次出现'$'字符时中断。getline函数扫描所有空白字符（如制表符、空格等）。由于该函数返回istream类型的引用，我们可以这样编写getline函数：

```
char s1[10], s2[10];
cin.getline(s1, 10).getline(s2, 10);
```

### 4. write函数

```
ostream & write(const char *pch, int nCount);
```

该函数显示数组pch中的nCount个字符。例如：

```
cout.write("hello", 3);
display : hel
```

由于write函数的返回类型为ostream类型，我们可以编写多个write语句合并为一条：

```
cout.write("hello", 5).write("world", 6);
```

等同于

```
cout.write("hello", 5);
cout.write("world", 6);
```

### 5. gcount函数

原型是

```
int gcount() const;
```

返回上一个非格式化输入函数提取的字符数。格式化提取运算符可能会调用非格式化输入函数，从而重置此数值。

### 6. putback函数

函数原型如下：

```
istream & putback(char ch);
```

将字符放回输入流。putback函数可能会失败并设置错误状态。如果ch与先前提取的字符不匹配，结果未定义。

### 7. peek函数

原型如下：

```
int peek();
```

返回流中的下一个字符，但不从流中提取它。如果流已到达文件末尾，则返回EOF。

### 8. eatwhite函数

原型如下：

```
void eatwhite();
```

通过将获取指针移过空格和制表符，从流中提取空白字符。

### 9. ignore函数

```
istream & ignore(int nCount = -1, int delim = EOF);
```

提取并丢弃最多nCount个字符。如果提取了分隔符delim或到达文件末尾，则停止提取。如果delim = EOF（默认值），则仅文件末尾条件会导致终止。分隔符字符会被提取。

第5至9个函数的用法将在后续程序中给出。

/*PROG 11.1 DEMO OF INPUTTING A CHARACTER USING get()*/

#include <iostream.h>
#include <conio.h>

void main()
{
    clrscr();

    char ch;

    cout<<"Enter a character :=";
    cin.get(ch);

    cout<<"You have entered :="<<ch<<endl;
    getch();
}

输出：
Enter a character := S
You have entered := S

说明：我们只是从用户处输入一个字符，并使用cin.get()函数接受它。随后使用cout显示该字符。

/*PROG 11.2 DEMO OF INPUTTING A CHARACTER USING get() AND OUTPUT USING put()*/

#include <iostream.h>
#include <conio.h>

void main()
{
    char ch;
    clrscr();

    cout<<"Enter a character :=";
    ch=cin.get();

    cout<<"You entered :=";
    cout.put(ch);
    getch();
}

输出：
Enter a character = a
You entered : = a

说明：在这里，我们使用了cin.get()的第二个版本，它返回用户输入的字符。这存储在ch中。随后使用cout.put(ch)将该字符显示回来。

/*PROG 11.3 DEMO OF put()*/

#include <iostream.h>
#include <conio.h>

void main()
{
char ch = 97;
clrscr();
cout << "Character is :=";
cout.put(ch);

getch();
}

输出：
Character is = a

说明：字符可以存储字符的ASCII值形式的整数。因此97存储在字符ch中。当我们显示它时，得到字符'a'。

/*PROG 11.4 DISPLAYING ASCII AND CHARACTER VALUES */

#include <iostream.h>
#include <conio.h>

void main()
{
char ch;
clrscr();

for(ch=65;ch<91;ch++)
{
    cout << int(ch) << "<--->";
    cout.put(ch) << "\n";
    ch++;
    cout << int(ch) << "<--->";
    cout.put(ch) << endl;
}
getch();
}

输出：
65---> A 66---> B
67---> C 68---> D
69---> E 70---> F
71---> G 72---> H
73---> I 74---> J
75---> K 76---> L
77---> M 78---> N
79---> O 80---> P
81---> Q 82---> R
83---> S 84---> T
85---> U 86---> V
87---> W 88---> X
89---> Y 90---> Z

说明：在程序中，我们显示大写字母及其ASCII值。注意我们将字符强制转换为int，因此语句int(ch)显示ch的ASCII值。但put方法仅显示字符值。

/*PROG 11.5 ENTER A LINE OF TEXT AND DISPLAY IT BACK USING get() AND put() FUNCTION */
#include <iostream.h>
#include <conio.h>
void main()
{
    char ch;
    clrscr();

    cout << "Enter a line of text" << endl;
    cin.get(ch);
    while(ch!='\n')
    {
    cout.put(ch);
    cin.get(ch);
    }
    getch();
}
输出：
Enter a line of text
this is NMIMS university
this is NMIMS university

说明：输入行的第一个字符使用get方法扫描到ch中。检查输入的字符是否为'\n'。如果不是，则使用put将其显示在屏幕上，并再次扫描下一个字符。一旦扫描的下一个字符等于'\n'，while循环终止。注意，按下Enter键时会显示整行。输入的数据在显示回屏幕之前存储在输入中。

/*PROG 11.6 ENTER A LINE OF TEXT AND DISPLAY IT BACK USING getline AND cout */
#include <iostream.h>
#include <conio.h>
void main()
{
char str[50];
clrscr();
cout << "Enter line of text" << endl;
cin.getline(str,50);
cout << "You entered " << endl;
cout << str << endl;
getch();
}
输出：
Enter line of text

