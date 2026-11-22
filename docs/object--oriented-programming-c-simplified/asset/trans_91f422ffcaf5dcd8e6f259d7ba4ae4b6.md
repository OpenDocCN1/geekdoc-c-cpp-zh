
## 第4章 C++中的运算符和引用

### 4.1 引言

本章讨论C++引入的所有新运算符。它还讨论了一些C不支持的C++新特性。既在C中又在C++中的运算符已在第3章中讨论。将讨论C++的一个新特性“引用”。C++的新运算符如下表所示：

### 表4.1 C++中的新运算符

| 序号 | 运算符 | 含义 |
|---|---|---|
| 1. | :: | 作用域解析运算符 |
| 2. | >> | 提取运算符 |
| 3. | << | 插入运算符 |
| 4. | ::* | 成员指针声明 |
| 5. | ->* | 成员指针运算符[用于解引用] |
| 6. | .* | 成员指针运算符[用于解引用] |
| 7. | new | 动态内存分配器 |
| 8. | delete | 动态内存释放器。 |

我们在前一章展示的几乎所有程序中都见过>>和<<的用法。因此，我们从作用域解析运算符开始讨论。

### 4.2 作用域解析运算符

运算符::在C++中称为作用域解析运算符。该运算符用于两个目的：

- 用于访问全局变量。
- 识别类成员所属的类。

我们将理解第一个。第二个将在介绍类时讨论。在C++中，可以使用{和}创建块。在该块内声明的任何变量仅限于该块。现在，如果在某个块中声明的变量与同名的全局变量，则优先使用局部变量。如果我们也想在块中使用同名的全局变量怎么办？作用域解析运算符在这些情况下很有帮助。要访问任何全局变量（例如gb），可以写成:: gb。现在，如果我们有一个局部变量gb，则可以直接引用gb来访问该变量。也就是说，作用域解析运算符::允许我们在局部变量和全局变量同名时使用变量的全局版本。

如果一个块包含在另一个块中，且两者都有同名变量，则优先使用内层块。外层块的变量可以在内层块中使用，但反之则不行。

下面展示了作用域解析运算符的多个使用示例。

```
/*PROG 4.1 DEMO OF SCOPE RESOLUTION OPERATOR :: VER 1*/
#include<iostream.h>
#include<conio.h>
int num=100;
void main()
{
int num=30;
clrscr();
cout<<"In main\n";
cout<<"Local num="<<num<<"\n";
cout<<"Global num="<< :: num<<endl;
{
int num=40;
cout<<"In block1\n";
cout<<"Local num="<<num<<"\n";
cout<<"Global num="<< :: num<<endl;
}
{
int num=50;
cout<<"In block2\n";
cout<<"Local num="<<num<<"\n";
cout<<"Global num="<< :: num<<endl;
}
getch();
}
```

输出：
In main
Local num = 30         Global num = 100
In block1
Local num = 40         Global num = 100
In block2
Local num = 50         Global num = 100

解释：如前所述，::称为作用域解析运算符。任何全局变量（例如gb）都可以通过写成::gb在程序的任何位置访问。在程序中，我们在四个位置声明了num：一个是全局，第二个在main函数中，第三个在一个块中，第四个在第二个块中。可以使用{和}创建块。一个块中的变量num只能在该块内使用，但main中的num可以在main函数的任何位置使用。全局num可以通过写成::num来访问。基于此，我认为很容易理解程序的输出。

/*PROG 4.2 DEMO OF SCOPE RESOLUTION OPERATOR :: VER 2*/

#include<iostream.h>
#include<conio.h>
int num = 100;
void main()
{
 int num = 30;
 cout << "In main\n";
 cout << "Local num =" << num << "\t";
 cout << "Global num =" << :: num << endl;
 int copynum = num;
 {
 int num = 40;
 cout << "In block 1\n ";
 cout << "Local num =" << num << "\t";
 cout << "Global num =" << :: num << "\t";
 cout << "num of main =" << copynum << endl;
 }
 {
 int num = 50;
 cout << "In block 2\n";
 cout << "Local num =" << num << "\t";
 cout << "Global num =" << :: num << "\t";
 cout << "Num of main =" << copynum << endl;
 }
 getch();
}
```

输出：
In main
Local num = 30   Global num = 100
In block1
Local num = 40   Global num = 100
In block2
Local num = 50   Global num = 100
In main
Local num = 30   Global num = 100
In Block 1
Local num = 40   Global num = 100   num of main = 30
In block 2
Local num = 50   Global num = 100   Num of main = 30

解释：在之前的程序中，我们无法在任何块中使用main中声明的num，且局部变量num优先于main中的num。但在这里，我们将main中的num保存在一个新变量copynum中。现在，我们可以使用这个copynum变量在任何块中打印main中num的值。

/*PROG 4.3 DEMO OF SCOPE RESOLUTION OPERATOR :: VER 3*/

#include<iostream.h>
#include<conio.h>
int num = 100;
char *str="I am Global";
void main()
{
    int num = 30;
    clrscr();
    char *str="I am in main\n";
    cout << str;
    cout << "\nLocal num = " << num << "\n";
    :: num = :: num + 10;
    cout << "\nGlobal num = " << :: num << endl;
    cout << "\nGlobal str = " << :: str << endl;
    {
        int num = 40;
        char *str="I am in block\n";
        cout<<str;
        cout<<"Local num = "<< num <<endl;
        :: num = :: num*2;
        cout<<"Global num = "<< :: num<<endl;
        cout<<"Global str = "<< :: str<<endl;
    }
    {
    int num=50;
    char *str="I am in block 2\n";
    cout<<str;
    cout<<"Local num = "<< num <<endl;
    :: num = :: num/2;
    cout<<"Global num = "<< :: num<<endl;
    cout<<"Global str = "<< :: str<<endl;
    }
    getch();
}
```

输出：
I am in main
Local num = 30 Global num = 110
Global str = I am Global
I am in block1
Local num = 40 Global num = 220
Global str = I am Global
I am in block 2
Local num = 50 Global num = 110
Global str = I am Global

解释：在程序中，我们定义了一个char*类型的全局变量str，以及一个int类型的num。我们还对全局num进行了算术运算（如粗体所示）。其余部分易于理解

/*PROG 4.4 DEMO OF SCOPE RESOLUTION OPERATOR :: VER 4*/
#include<iostream.h>
#include<conio.h>
int g1;
float g2;
char g3[10];
void main()
{
    int g1;
    float g2;
    char g3[10];
    clrscr();
    cout << "\nEnter an int, float and a string for global data\n";
    cin >> g1 >> g2 >> g3;
    cout << "\nEnter an int,float and a string for local data\n";
    cin >> g1 >> g2 >> g3;
    cout << "\nLocal Data\n";
    cout << g1 << "<" << g2 << "<" << g3 << endl;
    cout << "\nGlobal Data\n";
    cout << :: g1 << "<" << :: g2 << "<" << :: g3 << endl;
    getch();
}
```

输出：
Enter an int, float and a string for global data
234 56.78 Hari
Enter an int, float and a string for local data
456 34.56 Pandey
Local Data
456 34.560000 Pandey
Global Data
234 56.779999 Hari

解释：就像我们为局部变量赋值一样，也可以为全局变量赋值。在程序中，我们有三个全局变量：:: g1和g2，类型分别为int和float，g3为大小为10的char类型数组。在main中，我们有相同类型和相同名称的局部变量。为了区分它们，我们再次使用:: 。

/*PROG 4.5 DEMO OF SCOPE RESOLUTION OPERATOR :: VER 5*/
#include<iostream.h>
#include<conio.h>
int g1;
g1=123;
float g2;
g2=123.45;
char *g3;
g3="Global";
void main()
{
    clrscr();
    cout<<"Global data\n";
    cout<< :: g1<<"<"<< :: g2<<"<"<< :: g3<<endl;
    getch();
}
输出：
Multiple Errors

解释：全局变量必须在声明时初始化。不能将全局变量的声明和初始化分开。你会得到编译错误：缺少存储类或类型说明符。

/*PROG 4.6 DEMO OF SCOPE RESOLUTION OPERATOR :: VER 6*/
#include<iostream.h>
#include<conio.h>
int num=20;
void main()
{
int num=30;
clrscr();
cout<<"Local num\n";
cout<<"Value = "<<num<<" address = "<<&num<<endl;
cout<<"Global num\n";
cout<<"Value = "<< :: num<<" address = "<<& :: num<<endl;
getch();
}
输出：
Local num
Value = 30 address = 0x8fdcff4
Global num
Value = 20 Address = 0x8fdc00aa

解释：该程序简单演示了如何获取全局数据的地址。

### 4.3 引用变量

引用变量是C++中的一个新概念。引用变量是可以获取先前定义的变量或任何常量引用的变量。例如：

```
int x = 10;
int &refx = x;
```

