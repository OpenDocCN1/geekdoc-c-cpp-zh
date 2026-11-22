

{
    int i, j;
    for (i = 0; i < R; i++)
        for (j = 0; j < C; j++)
        {
            cout << "\nEnter arr[" << i << "][" << j << "] elements :=";
            cin >> arr[i][j];
        }
}

int sqr_mat::diag_sum()
{
    int i, j, sum = 0;
    for (i = 0; i < R; i++)
    {
        for (j = 0; j < C; j++)
            if (i == j)
                sum += arr[i][j];
    }
    return sum;
}

void sqr_mat::display()
{
    int i, j;
    cout << "\nMatrix is \n";
    for (i = 0; i < R; i++)
    {
        for (j = 0; j < C; j++)
            cout << arr[i][j] << "\t";
        cout << endl;
    }
}

void main()
{
    clrscr();
    sqr_mat obj;
    obj.input();
    obj.display();
    cout << "\nSum of diagonal elements is" << obj.diag_sum() << endl;
    getch();
}

### 输出

Enter arr[0][0] elements := 1
Enter arr[0][1] elements := 2
Enter arr[0][2] elements := 3
Enter arr[1][0] elements := 4
Enter arr[1][1] elements := 5
Enter arr[1][2] elements := 6
Enter arr[2][0] elements := 7
Enter arr[2][1] elements := 8
Enter arr[2][2] elements := 9
Matrix is
1   2   3
4   5   6
7   8   9
Sum of diagonal elements is 15

### 解释
二维数组中，当行数和列数相同时，称为方阵。对角线元素是指行号和列号相等的数组元素，例如 [0,0]、[1,1] 和 [2,2] 等等。要计算对角线元素之和，我们比较 'i' 和 'j'，当它们相同时，将 arr[i][j] 加到 sum 中。这是在函数 diag_sum() 中完成的。

## 程序 6.23 字符串演示，求字符串长度 版本 1

```cpp
#include <iostream.h>
#include <conio.h>
class demo_str
{
    char str[12];
    int len;

public:
    void input()
    {
        cout << "ENTER A STRING :=";
        cin >> str;
    }

    void find_len()
    {
        int i = 0;
        while (str[i++] != 0);
        len = i;
    }

    void show()
    {
        cout << "String :=" << str << endl;
        cout << "Length :=" << len << endl;
    }
};

void main()
{
    demo_str str;
    clrscr();
    str.input();
    str.find_len();
    str.show();
    getch();
}
```

### 输出

ENTER A STRING :=Hari Mohan
String :=Hari
Length := 5

### 解释
字符串本质上是一个以空字符 '\0' 结尾的字符数组。我们有三个函数：input、find_len 和 show。函数 input 从用户处获取输入并将字符串存储在变量 str 中。函数 find_len 通过控制变量 i 查找字符串的长度，直到 str[i] != 0。while 循环体只是一个空语句。循环结束时，'i' 被赋值给 len。通过 show 我们显示 str 和 len。从输出中可以得出结论：cin 在遇到第一个空白字符时停止，"hari" 及其后的空格（在停止处）被赋值给 str。

![](img/c847567204fa5bd1eb37c1263c328704_252_0.png)

### 图 6.3. cin 语句的逻辑实现。

要扫描整个字符串，请参见下一个程序。

## 程序 6.24 字符串演示，求字符串长度 版本 2

```cpp
#include <iostream.h>
#include <conio.h>

class demostr
{
    char str[12];
    int len;

public:
    void input()
    {
        cout << "Enter a string \n";
        cin.getline(str, 12);
    }

    void find_len()
    {
        int i = 0;
        while (str[i] != 0)
            i++;
        len = i;
    }

    void show()
    {
        cout << "String :=" << str << endl;
        cout << "Length :=" << len << endl;
    }
};

void main()
{
    demostr str;
    clrscr();
    str.input();
    str.find_len();
    str.show();
    getch();
}
```

### 输出

Enter a string
Hari Mohan
String := Hari Mohan
Length := 11

### 解释
函数 getline 会扫描整一行，直到按下回车键或最先扫描了最多 19 个字符。该函数甚至会扫描空白字符，如空格、制表符等。这次扫描了整个字符串，输出结果符合我们的预期。

## 程序 6.25 更改字符串字符的大小写

```cpp
#include <iostream.h>
#include <conio.h>
#include <ctype.h>
class demo_str_case
{
    char str[12];

public:
    void input();
    void change_case();
};

void demo_str_case::input()
{
    int i = 0;
    cout << "ENTER A STRING \n";
    char ch;
    ch = cin.get();
    while (i < 12)
    {
        str[i] = ch;
        if (ch == '\n' || i == 11)
        {
            str[i] = '\0';
            break;
        }
        ch = cin.get();
        i++;
    }
}

void demo_str_case::change_case()
{
    int i = 0;
    char ch;
    while (str[i] != 0)
    {
        if (islower(str[i]))
        {
            ch = str[i] - 32;
            cout.put(ch);
        }
        else if (isupper(str[i]))
        {
            ch = str[i] + 32;
            cout.put(ch);
        }
        else
            cout.put(str[i]);
        i++;
    }
}

void main()
{
    demo_str_case str;
    clrscr();
    str.input();
    cout << " STRING IN CHANGE CASE" << endl;
    str.change_case();
    getch();
}
```

### 输出

ENTER A STRING
Hari Mohan
STRING IN CHANGE CASE
hARI mOHAN

### 解释
在 input 函数中，我们借助 cin.get() 函数逐个字符获取输入，该函数每次从键盘接受一个字符。由于我们的字符数组 str 的最大大小为 12，因此我们使用一个控制变量 'i' 运行 while 循环，当 i 变为 19 时退出循环。但在此之前，我们向 str[i] 赋空字符以表示字符串结束。在 change_case 函数中，我们使用宏 islower 检查字符串 str 中的每个字符是否为小写，使用宏 isupper 检查是否为大写（得益于 ctype.h）。如果字符是小写，则从字符中减去 32；如果字符是大写，则向字符加上 32。如果字符不是字母，则按原样显示。

## 程序 6.26 反转字符串

```cpp
#include <iostream.h>
#include <string.h>
#include <conio.h>

class string
{
    char str[20];
    int len;

public:
    void input()
    {
        cout << "Enter a string \n";
        cin.getline(str, 20);
        len = strlen(str);
    }

    char* reverse()
    {
        int i, j;
        char* rev = new char[len + 1]; // Dynamic memory allocation
        for (i = len - 1, j = 0; i >= 0; --i, ++j)
        {
            rev[j] = str[i];
        }
        rev[j] = '\0';
        return rev;
    }
};

void main()
{
    string obj;
    clrscr();
    obj.input();
    cout << "Reverse string is\n";
    cout << obj.reverse() << endl;
    getch();
}
```

### 输出

Enter a string
NMIMN
Reverse string is
SMIMN

### 解释
反转字符串的逻辑非常简单。我们从末尾取出最后一个字符，将其放置在新反转字符串的起始位置。然后递减原字符串的计数器并递增反转字符串的计数器（即本例中的 j++ 和 i--）。由于我们是逐字符反转字符串，因此在复制完成时需要添加空字符。请注意，反转字符串的空间是根据原字符串的长度动态分配的。

## 程序 6.27 检查字符串是否为回文

```cpp
#include <iostream.h>
#include <string.h>
#include <conio.h>
class string
{
    char str[20];
    int len;

public:
    void input()
    {
        cout << "Enter a string \n";
        cin.getline(str, 20);
        len = strlen(str);
    }

    char* reverse()
    {
        int i, j;
        char* rev = new char[len + 1];
        for (i = len - 1, j = 0; i >= 0; --i, ++j)
            rev[j] = str[i];
        rev[j] = '\0';
        return rev;
    }

    void checkpal()
    {
        if (strcmp(reverse(), str) == 0)
            cout << "String is palindrome\n";
        else
            cout << "String is not palindrome\n";
    }
};

void main()
{
    string obj;
    clrscr();
    obj.input();
    cout << "\nReverse string is \n";
    cout << obj.reverse() << endl;
    obj.checkpal();
    getch();
}
```

### 输出

（第一次运行）

Enter a string
HARI
Reverse string is
IRAH
String is not palindrome

（第二次运行）

Enter a string
MADAM
Reverse string is
MADAM
String is palindrome

### 解释
如果字符串反转后保持不变，则称为*回文*，*即* peep、sos 等等。我们只是反转了字符串，并使用 `strcmp` 函数检查原字符串和反转字符串是否相同。请注意，`reverse` 函数在 `checkpal` 函数中被调用。函数 `strcmp` 比较两个字符串，如果两者相等，则 `返回 0`。

## 程序 6.28 字符串数组演示

```cpp
#include <iostream.h>
#include <string.h>
#include <conio.h>
#define S 5
class string
{
    char str[S][15];

public:
    void input()
    {
        for (int i = 0; i < S; i++)
        {
            cout << "Enter a string \n";
            cin.getline(str[i], 15);
        }
    }

    void show()
    {
        for (int i = 0; i < S; i++)
            cout << str[i] << endl;
    }
};

void main()
{
}
```

