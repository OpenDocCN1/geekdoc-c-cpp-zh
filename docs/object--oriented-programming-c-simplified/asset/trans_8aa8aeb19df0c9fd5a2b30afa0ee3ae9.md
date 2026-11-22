

在运行时为变量分配内存称为动态内存分配。已分配的内存也可以释放。在运行时动态分配内存，C++ 提供 new 运算符。对于内存释放，C++ 提供 delete 运算符。在 C 语言中，我们使用 malloc 和 free 进行内存的分配和释放。使用 new 分配的内存会一直保留，直到我们显式地使用 delete 销毁它。使用 new 的语法很简单，如下所示：

```
data_type *ptr = new data_type;
```

这里 ptr 是 data_type 类型的变量。编译器会自动计算 data_type 的大小来分配内存，并返回分配的内存地址，该地址存储在 ptr 中。几个示例如下：

```
int *ptr = new int;
char *ch = new char;
float *fp = new float;
```

之后我们可以为创建的变量赋值，如下：

```
*ptr = 34;
*ch = 'p';
*fp = 45.67;
```

我们也可以在使用 new 分配内存时初始化指针变量。请参见下面的示例：

```
int *ptr = new int (10);
cout<<*ptr; // prints 10
float *fp = new float (34.56);
cout<<*fp; // prints 34.56
```

我们也可以为数组、字符串甚至用户定义的数据类型动态创建内存。要动态创建大小为 10 的整型数组，我们这样写：

```
int *ptr = new int [10];
```

上述语句创建一个大小为 40 的内存块（Windows 中 int 占 4 字节），并返回指向第一个字节的指针。现在我们可以将 *ptr 视为一个包含 10 个元素的数组，并可以通过 *ptr[i] 或 *(ptr + i) 引用任何数组元素。我们甚至可以动态创建二维或三维数组。

如果可用内存不足，new 运算符将返回空指针。因此，在使用动态分配的变量之前，我们可以检查 new 返回的指针是否不等于空。如下所示：

```
buff = new char[57000];
if (buff == null)
{
code for handling;
}
```

delete 运算符可用于删除之前由 new 运算符分配的内存。例如，如果 ptr 指向由 new 分配的内存，当该内存不再需要时，我们可以通过编写以下内容将其删除：

```
delete ptr;
```

要删除由 ptr 指向的动态创建的数组，可以编写。

```
delete [ ] ptr;
```

```
/*PROG 4.15 DEMO OF NEW AND DELETE VER 1 */
#include<iostream.h>
#include<conio.h>
void main()
{
 int *p=new int;
 *p=20;
 char *ch=new char('p');
 float *fp=new float(2.34);
 cout <<"int value="<<*p<<" Address = "<<p<<endl;
 cout<<"ch value="<<*ch<<" Address = "<<ch<<endl;
 cout<<"Float value="<<*fp<<" Address = "<<fp<<endl;
 delete p;
 delete ch;
 delete fp;
 getch();
}
```

输出：
Array elements
1 2 3 4 5
int value = 20 Address=0x898128e
char value = p Address value=0x8981296
Float value = 2.34 Address=0x898129e

说明：在程序 4.15 中，我们使用动态内存分配器 new 创建了三个类型为 int、char 和 float 的动态变量。程序中同时使用了两种语法。注意，在显示 char 类型动态变量的地址时，进行了 void* 类型强制转换。如果不这样做，编译器会假设 ch 是字符串的地址，并开始显示 ch 之后内存位置中存储的字符，直到找到空字符为止。因此，输出中可能会出现字符 P 后跟垃圾数据。最后，使用 delete 运算符释放动态分配的内存。

```
/*PROG 4.16 ALLOCATING MEMORY FOR STRING*/
#include<iostream.h>
#include<conio.h>
void main( )
{
int n;
clrscr( );
cout << "Enter the length of your name\n";
cin>>n;
char *str=new char[n+1];
cout << "Enter you name\n";
cin>>str;
cout << "Hello "<<str<<endl;
delete str;
getch( );
}
```

输出：
Enter the length of your name
8
Enter you name
MADHURI
Hello MADHURI

说明：在程序 4.16 中，我们首先在变量 n 中从用户处获取姓名的长度，这样我们就可以确定要动态分配多少内存。语句 char *str= new char[n+1]; 从堆中动态分配大小为 n + 1 字节（1 个字节用于空字符）的内存，并返回分配的内存的第一个字节的地址，该地址赋给 char 类型指针 str。接下来从用户处获取字符串并显示。最后，使用 delete 释放内存。

```
/*PROG 4.17 ALLOCATING & DE-ALLOCATING MEMORY DYNAMICALLY FOR ARRAY USING NEW AND DELETE OPERATOR*/
#include<iostream.h>
#include<conio.h>
#include<stdlib.h> //for exit ( )
void main( )
{
int i,n;
clrscr( );
cout << "How many elements you want in array\n";
cin >> n;
int* arr = new int[n];
for(i=0; i<n; i++)
{
    cout << "\n Enter arr[" << i << "] element :";
    cin >> arr[i];
}
int ele;
cout << "Enter the element you want to search\n";
cin >> ele;
for(i=0; i<n; i++)
{
    if(arr[i] == ele)
    {
        cout << "Element found at" << "index " << i << endl;
        exit(0);
    }
}
delete arr;
cout << "Element does not exist in array\n";
getch();
}
```

输出：
(First run)
How many elements you want in array
10

Enter arr[0] element :10

Enter arr[1] element :20

Enter arr[2] element :30

Enter arr[3] element :40

Enter arr[4] element :40

Enter arr[5] element :50

Enter arr[6] element :60
Enter arr[7] element :70
Enter arr[8] element :80
Enter arr[9] element :90
Enter the element you want to search
30
Element found at index 2
(Second run)
How many elements you want in array
10
Enter arr[0] element :12
Enter arr[1] element :13
Enter arr[2] element :14
Enter arr[3] element :15
Enter arr[4] element :16
Enter arr[5] element :17
Enter arr[6] element :18
Enter arr[7] element :19
Enter arr[8] element :20
Enter arr[9] element :21
Enter the element you want to search
10
Element does not exist in array

说明：一开始获取数组的大小并存储在 n 中。使用语句 int *arr = new int[n] ; 为该大小分配内存。从现在起，arr 被视为大小为 n 的数组。要查找的元素存储在变量 ele 中。使用 for 循环检查数组中的任何元素是否与 ele 匹配。如果是，我们显示元素的位置。如果元素不在数组中，for 循环结束，最后我们显示 Element does not exist in array。

```
/* PROG 4.18 DEMO OF ARRAY OF POINTERS AND NEW OPERATOR*/
#include <iostream.h>
#include <stdlib.h>
void main ()
{
int n,i;
cout << "How many elements you want in array\n";
cin>>n;
int*arr=new int [n];
int **ptr=new int*[n];
for(i=0;i<n;i++)
{
cout << "\n Enter arr["<<i<<"]element : ";
cin>>arr[i];
ptr[i]=&arr[i];
}
cout << "\nElement\tAddress\n";
for(i=0;i<n;i++)
{
cout << *ptr[i] << "\t" << ptr[i] << endl;
}
delete arr;
delete [ ] ptr;
}
```

输出：
How many elements you want in array
5
Enter arr[0]element : 12
Enter arr[1]element : 13
Enter arr[2]element : 14
Enter arr[3]element : 15
Enter arr[4]element : 16

| 元素 | 地址 |
|---------|---------|
| 12 | 0x8fd20f00 |
| 13 | 0x8fd20f02 |
| 14 | 0x8fd20f04 |
| 15 | 0x8fd20f06 |
| 16 | 0x8fd20f08 |

说明：语句 int *arr = new int [n]; 动态创建大小为 n 的数组。通过编写 int **ptr = new int *[n] 来存储数组元素的地址。在 for 循环中，我们将数组 arr 的元素地址赋给指针数组 ptr。现在，ptr [0] 和 &ptr [0] 相同。对于值 arr [0] 和 *ptr [0] 相同。使用 ptr 数组我们显示数组 arr 的地址和元素。

```
/**PROG 4.19 DYNAMIC MEMORY ALLOCATION FOR 2-D ARRAY */
#include <iostream.h>
#include <conio.h>
void main()
{
int **ptr;
int i,j;
int row,col;
clrscr();
cout<<"Enter the number of rows\n";
cin>>row;
cout<<"Enter the number of columns\n";
cin>>col;
ptr=new int *[row];
for(i=0;i<row;i++)
ptr[i]=new int [col];
int *max= new int [row];
for(i=0;i<row;i++)
for(j=0;j<col;j++)
{
cout<<"Enter ptr["<<i<<"]["<<j<<"] element : ";
cin>>*(ptr[i] + j);
}
cout<<"Matrix is\n";
for(i=0;i<row;i++)
{
for(j=0;j<col;j++ )
cout << ptr[i][j] << " " ;
cout << endl;
}
for(i=0;i<row;i++ )
{
max[i]=ptr[i][0];
for(j=1;j<col;j++ )
{
if(max[i] < ptr[i][j])
max[i]=ptr[i][j];
}
}
cout << "\nMax of each row is as follows\n ";
for(i=0;i<row;i++ )
cout << "\nRow" << i+1 << ": " << max[i] << endl;
delete [ ] ptr;
delete max;
getch( );
}
```

输出：
Enter the number of rows
3
Enter the number of columns
3
Enter ptr[0] element : 1
Enter ptr[0] element : 2
Enter ptr[0] element : 3
Enter ptr[1] element : 4
Enter ptr[1] element : 5
Enter ptr[1] element : 6
Enter ptr[2] element : 7

