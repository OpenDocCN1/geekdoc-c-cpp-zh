
```
Enter ptr[2] element : 8
Enter ptr[2] element : 92

Matrix is
1 2 3
4 5 6
7 8 92
Max of each row is as follows
Row1->3
Row2->6
Row3->92
```

说明：要动态创建二维数组，需要使用双重指针。最初，指针 ptr 指向为 3 行分配的内存。语句 ptr= new int *[row]; 创建一个大小为 row 的指针数组。由于每一行都包含一个由 3 个元素组成的一维数组，因此使用针对行数（此处输出中为 3）的 for 循环，使用
for(i=0; i< row; i++)
ptr[i] = new int [col];
为列（此处输出中为 3）分配内存。

此处有三行，因此 ptr[0] 指向第一个一维数组，ptr[1] 指向第二个一维数组，ptr[2] 指向第三个一维数组。现在，指针 ptr 可以被视为二维数组（三个一维数组的组合）。要访问任何元素，可以写为 ptr[i][j] 或 *(*(ptr+i) +j)。

为了找出每一行的最大值，我们创建了一个大小为 row 的动态数组 max。最初，将每一行的第一个元素视为最大值。然后，对每一行运行 for 循环，找出该行元素的最大值。

要删除二维数组，我们写 delete [] ptr。该语句首先释放每一行的内存，然后删除指针本身。

## 4.6 MALLOC 与 NEW

两者之间存在若干差异：

- 1. malloc 不能被重载，而 new 可以。
- 2. new 运算符可用于创建对象。
- 3. malloc 的默认返回类型为 void *，而 new 返回相应的指针类型，即 int 类型对应 int，float 类型对应 float，当为对象或结构体分配内存时则返回用户定义数据类型的指针。
- 4. new 运算符会根据数据类型自动计算对象大小。无需使用 sizeof 运算符。

## 4.7 指针成员运算符

有三个运算符用于指向成员的指针或指向对象的指针。建议您先弄清类的概念，再参阅本节。这三种运算为：

- 1. :: * 称为指向成员声明符。
- 2. ->* 称为指向成员解引用运算符（通过指针）。
- 3. .* 称为指向成员解引用运算符（通过值）。

要创建指向类成员的指针，使用 :: 运算符。一般语法为：

```
data_type class_name :: *ptr_name = &class_name :: member_name;
```

例如，对于带有名为 data 的 int 数据成员的类 demo，指针可声明为：

```
int demo :: * ptr = &demo :: data;
```

为更清晰地理解，回顾如何创建指向整数的指针并存储 data 的地址。我们将其写为：

```
int * ptr = &data;
```

现在在 = 运算符左侧和 data 中插入 demo ::，并在 = 运算符右侧 & 与 data 之间插入 demo ::。你得到了什么？

```
int demo :: * ptr = &demo :: data;
```

看看定义指向类成员的指针是多么容易。

定义指针 ptr 后，可按如下方式使用：

```
demo d;
d.*ptr = 20; // assign value 20 to num of object d.
cout<<d.num<<endl; //display value 20.
```

一旦按上述方式创建了指针，它将可用于为类创建的所有对象。类似于为类的数据成员创建指针，我们也可以为对象创建指针。对于类 demo：

```
demo d;
demo *ptr = &d;
```

现在可以通过 ptr -> num 或 (*ptr) 访问数据成员或函数。例如 ptr->input(x)，ptr->show() 等。

-> 运算符称为指向成员运算符。其左侧始终是一个指针。

就像创建指向数据成员的指针一样，我们也可以创建指向类成员函数的指针。但在告诉你如何操作之前，我们先看看如何创建指向非类成员函数的普通函数的指针。我们举两个例子：

```
void show ();
int disp(int, float);
```

要创建指向函数的指针，需要注意函数原型。在程序中，函数返回类型为 void 且不接受参数。要创建此类函数的指针，我们这样写：

```
void (*pf) ();
```

这里 pf 是指向不接受参数的函数的指针。(*pf) 周围的括号是必须的，否则它将变成 void *pf(void)；这意味着 pf 是一个不接受参数并返回 void 类型地址的函数。

对于第二个函数，返回类型为 int，函数接受两个类型为 int 和 float 的参数。要创建此类函数的指针，我们这样写：

```
int (*pdisp) (int, float);
```

上述声明告诉编译器，指针 pdisp 是指向函数的指针，可以存储返回类型为 int 且接受两个类型为 int 和 float 参数的函数的地址。

这两个指向函数的指针可按如下方式使用：

```
pf = &show ; // assigning address of function show
(*pf) (); // calls function show using pointer
pdisp =&disp; // assigning address of function disp
int ans=(*pdisp) (20,34.5f);//call function disp using pointer.
```

取地址符（&）不是必需的，因为函数名本身即代表其地址。

现在，假设上述提到的函数 show 和 disp 是类 demo 的公共成员。我们现在来看看如何创建指向 demo 类这些函数的指针。

我们先为函数 show 编写。返回类型为 void，函数不接受任何参数。遵循与之前相同的方式，只需插入 demo :: 即可。

```
void (demo :: *pf) ( ) = &demo :: show;
```

同样地，对于 disp 函数，我们这样写：

```
int (demo :: *pdisp) (int, float) = &demo :: disp;
```

现在，对于 demo 类的对象 d，函数可以按如下方式调用：

```
(d.*pf) ( ); and int ans = (d.*pdisp) (20, 34.5f);
```

### PROG 4.20 字符串动态数组

```
#include <iostream.h>
#include <conio.h>
void main()
{
int n,j;
clrscr();
cout<<"Enter how many strings \n ";
cin>>n;
char **ptr = new char*[n];
int *len=new int [n];
for(i=0;i<n;i++)
{
cout << "\n Enter the length of string no." << i+1 << endl;
cin >> len[i];
cout << "\nEnter string no." << i+1 << endl;
ptr[i] = new char [len[i]+1];
cin >> ptr[i];
}
cout << "\nSTRING \t LENGTH\n";
for(i=0;i<n;i++)
{
cout << ptr[i] << "\t" << strlen(ptr[i]) << endl;
delete [] len;
delete [] ptr;
getch();
}
```

# 输出：

Enter how many strings
3
Enter the length of string no.1
6
Enter string no.1
Hari
Enter the length of string no.2
6
Enter string no.2
Ranjana
Enter the length of string no.3
7
Enter string no.3
Manmohan

| 字符串 | 长度 |
|---|---|
| Hari | 6 |
| Ranjana | 6 |
| Manmohan | 7 |

### 说明：

该语句创建一个大小为 n 的 char 类型指针数组 ptr。ptr[0] 将指向第一个字符串，ptr[1] 指向第二个字符串，依此类推。使用 for 循环，我们首先依次询问每个字符串的长度。然后我们使用语句 ptr[i] = new char [len[i]+1] 为每个字符串动态分配内存。内存分配后，从用户处获取字符串输入并赋给 ptr[i]。最后，我们显示字符串及其长度。

### PROG 4.21 指向类成员的指针演示 1

```
#include <iostream.h>
#include <conio.h>
class demo
{
    public :
    int num;
};
void main( )
{
    int demo :: *ptr=&demo :: num;
    demo d;
    clrscr( );
    d.*ptr = 30;
    cout<<"Number is :- "<<d.num<<endl;
    getch( );
}
```

输出：
Number is :- 30

### 说明：类 demo 只有一个公共成员 num。在 main 中，我们声明 demo 类的指针 ptr 以保存数据成员 num 的地址。请注意，num 为公共成员，可以在类外部访问。如果它是私有成员，则我们将无法在类外部使用它。

### PROG 4.22 指向类成员的指针演示 2

```
#include <iostream.h>
#include <conio.h>
class demo
{
    public :
    int num;
    float f;
    char *str;
};
void main( )
{
    int demo :: *iptr=&demo :: num;
    float demo :: *fptr=&demo :: f;
    char *demo :: *cptr=&demo :: str;
    demo d;
    clrscr();
    d.*iptr=30;
    d.*fptr=24.56;
    d.*cptr="Object oriented Programming C ++";
    cout<<"num :- "<<d.num<<endl;
    cout<<"f :- "<<d.f<<endl;
    cout<<"str :- "<<d.str<<endl;
    getch();
}
```

输出：
num :- 30
f :- 24.559999
str :- Object oriented Programming C ++

### 说明：在程序中，我们声明了类所有数据成员的指针。这里值得注意的是，类数据成员的赋值是通过指向成员的指针完成的，如下：

- d.*iptr = 30
- d.*fptr = 24.56
- d.*cptr="Object Oriented Programming C ++"

稍后我们将使用数据成员 num、f 和 str 显示这些值。

### PROG 4.23 指向类成员的指针演示 3

```
#include <iostream.h>
#include <conio.h>
class demo
{
public :
int num;
};
void main()
{
int demo :: *iptr=&demo :: num;
demo d;
clrscr();
d.*iptr=30;
cout<<"num :- "<<d.num<<endl;
