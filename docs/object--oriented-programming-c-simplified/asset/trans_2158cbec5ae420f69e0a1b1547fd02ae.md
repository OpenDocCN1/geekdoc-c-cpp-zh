

```cpp
void input(char n[15], float s)
{
 strcpy(ename, n);
 sal = s;
}

float getsal( )
{
 return sal;
}

char * getname( )
{
 return ename;
}

void main( )
{
 Emp e1;
 clrscr( );
 e1.input("HARI", 26000);
 Emp e2;
 e2.input("VIJAY",30000);
 if(e1.getsal( ) > e2.getsal( ))
 cout<<e1.getname( ) << " 's salary is higher \n";
 else
 cout<<e2.getname( ) << " 's salary is higher \n";
 getch( );
}
```

VIJAY 的薪水更高

### 说明：
类 `Emp` 有两个数据成员 `ename` 和 `sal`。我们希望比较两名员工的薪水。我们最初为由两个对象 `e1` 和 `e2` 表示的两名员工分配姓名和薪水。这两个数据成员是 `private`，我们无法在 `main` 内部使用它们。将它们设为 `public` 将违背数据隐藏的目的，因此我们创建了 `public` 成员函数 `getsal` 和 `getname`，用于返回这些数据成员的值。在 `if` 条件中，`e1.getsal()` 返回对象 `e1` 的薪水，`e2.getsal()` 返回 `e2` 的薪水。比较薪水并显示相应结果。

## 6.5 编程示例（第二部分）

```cpp
/*PROG 6.17 DEMO OF ARRAY WITHIN CLASS, INPUT AND DISPLAY */
#include <iostream.h>
#include <conio.h>
#define S 5 // condition compilation (MACRO)
class demo_Arr
{
 int arr[S];
 public :
 void input ()
 {
 for(int i = 0; i<S; i++ )
 {
 cout << "\n Enter arr[" << i << "]element :=";
 cin >> arr[i];
 }
 }
 void show( )
 {
 cout << "\nARRAY ELEMENTS ARE \n";
 for(int i = 0; i<S; i++ )
 cout << "\n arr[" << i << "] :-" << arr[i] << endl;
 }
};
 void main( )
 {
 demo_Arr obj;
 clrscr ( );
 obj.input ( );
 obj.show ( );
 getch ( );
 }
```

### 输出：
请输入 arr[0] 元素 := 10
请输入 arr[1] 元素 := 11
请输入 arr[2] 元素 := 12
请输入 arr[3] 元素 := 13
请输入 arr[4] 元素 := 14

数组元素为
arr[0] :- 10
arr[1] :- 11
arr[2] :- 12
arr[3] :- 13
arr[4] :- 14

### 说明：
从上面的程序可以看出，在类中使用数组很简单。我们将大小为 S 的数组声明为类 demo_Arr 的私有数据成员。通过 'input' 我们从用户处获取元素并存储到数组 'arr' 中。借助 'show' 函数我们显示数组值。动态数组的初始化和构造将在下一章通过构造函数展示。

```cpp
/*PROG 6.18 SORTING OF ARRAY ELEMENTS */
#include <iostream.h>
#include <conio.h>
#define S 5
class demoArr
{
int arr[S];
public :
void input( )
{
for(int i=0;i<S;i++ )
{
cout << "\nEnter arr[" << i << "]element := ";
cin >> arr[i];
}
}
void show( )
{
cout << "\nARRAY ELEMENTS ARE GIVEN HERE \n";
for(int i=0;i<S;i++ )
{
cout << "arr[" << i << "] = " << arr[i] << endl;
}
void sort()
{
int i,j,t;
for(i=0; i<S; i++ )
for(j=i+1; j<S; j++ )
if(arr[i] > arr[j])
{
t=arr[i];
arr[i]=arr[j];
arr[j]=t;
}
show( )
};
void main( )
{
clrscr( );
demoArr obj;
obj.input( );
obj.show( );
cout << "SORTED ARRAY IS SHOWN HERE\n";
obj.sort( );
getch( );
}
```

### 输出：
请输入 arr[0] 元素 := 45
请输入 arr[1] 元素 := 23
请输入 arr[2] 元素 := 90
请输入 arr[3] 元素 := 15
请输入 arr[4] 元素 := 67

此处给出的数组元素
arr[0] := 45
arr[1] := 23
arr[2] := 90
arr[3] := 15
arr[4] := 67

此处显示排序后的数组
此处给出的数组元素
arr[0] :- 15
arr[1] :- 23
arr[2] :- 45
arr[3] :- 67
arr[4] :- 90

### 说明：
排序是指将数组元素按升序或降序排列。在程序中，我们将数组按升序排序。

为了理解程序背后的逻辑，我们取数组的 5 个元素并跟踪逻辑如下：

初始状态

| arr [0] | arr [1] | arr [2] | arr [3] | arr [4] |
|---|---|---|---|---|
| 4 | 0 | 3 | 1 | 2 |

当 i = 0 时，内部循环 j 从 1 到 4，它将 a[0] 与数组的所有其他元素（即 a[1]、a[2]、a[3] 和 a[4]）进行比较。如果任何元素大于 a[0]，则交换这两个元素。例如，a[0] 是 4，a[1] 是 0，如果条件为真，则交换 a[0] 和 a[1]。现在数组变为：

| arr [0] | arr [1] | arr [2] | arr [3] | arr [4] |
|---|---|---|---|---|
| 4 | 0 | 3 | 1 | 2 |

```
if (arr[0] > arr[1])
t = arr[0] = 4
arr[0] = arr[1] = 0
arr [1] = t = 4
```

| arr [0] | arr [1] | arr [2] | arr [3] | arr [4] |
|---|---|---|---|---|
| 0 | 4 | 3 | 1 | 2 |

```
if (arr [1] > arr [2])
t = arr [1] = 4
arr [1] = arr [2] = 3
arr [2] = t = 4
```

| arr [0] | arr [1] | arr [2] | arr [3] | arr [4] |
|---|---|---|---|---|
| 0 | 1 | 2 | 3 | 4 |

图 6.2 排序实现逻辑。

因此，内部 for 循环结束后，数组将如上图所示，即第二小的数位于数组的第二个位置。因此，当外部循环结束时，数组将按升序排序。

```cpp
/* PROG 6.19 REVERSING ARRAY ELEMENTS */
#include <iostream.h>
#include <conio.h>
#define S 5

class demoArr
{
 int arr[S];

public :
 void input()
 {
 for(int i=0;i<S;i++ )
 {
 cout<<"\n ENTER ARRAY["<<i<<"] element :=";
 cin>>arr[i];
 }
 }

void show()
{
 cout<<"\nARRAY ELEMENTS ARE \n";
 for(int i = 0; i<S; i++ )
 cout<<"\narr["<<i<<"] :"<<arr[i]<<endl;
}

void reverse( )
{
 int i,j;
 for(i=0;i<S;i++ )
 for(j=i+1;j<S;j++ )
 {
 arr[i]=arr[i]+arr[j];
 arr[j]=arr[i]-arr[j];
 arr[i]=arr[i]-arr[j];
 }
}
void main()
{
clrscr();
demoArr obj;
obj.input();
obj.show();
cout << "REVERSE";
obj.reverse();
getch();
}
```

### 输出：
请输入 ARRAY[0] 元素 :- 12
请输入 ARRAY[1] 元素 :- 13
请输入 ARRAY[2] 元素 :- 14
请输入 ARRAY[3] 元素 :- 15
请输入 ARRAY[4] 元素 :- 16

数组元素为
arr[0] :- 12
arr[1] :- 13
arr[2] :- 14
arr[3] :- 15
arr[4] :- 16

反转后的数组元素为
arr[0] :- 16
arr[1] :- 15
arr[2] :- 14
arr[3] :- 13
arr[4] :- 12

### 说明：
在之前的排序程序中，两个数组元素的交换是基于比较进行的。如果删除这个 if 条件，两个元素将基于条件进行交换，当一个内部循环结束时，顶部元素将存储在数组底部。

```cpp
/*PROG 6.20 DEMO OF 2-D WITHIN CLASS */
#include <iostream.h>
#include <conio.h>
#define R 2
#define C 3
class demo_arr
{
int arr[R][C];
public :
void input ()
{
int i,j;
for(i=0;i<R;i++ )
for(j=0;j<C;j++ )
{
cout<<" \n Enter arr["<<i<<"]["<<j<<"]element :-=";
cin>>arr[i][j];
}
}
void show()
{
int i,j;
cout<<" \n Array elements are \n";
for(i=0;i<R;i++ )
{
cout<<" \n "<<i+1<<" <-->";
for(j=0;j<C;j++ )
cout<<arr[i][j]<<" \t";
cout<<endl;
}
}
};
void main()
{
clrscr();
demo_arr obj;
obj.input();
obj.show();
getch();
}
```

### 说明：
我们只是定义了一个大小为 R×C 的二维数组 arr。通过 input 函数我们向数组中输入元素，通过 show 我们显示元素。

```cpp
/*DEMO 6.21 SORTING OF EACH ROW OF 2-D ARRAY WITHIN CLASS */

#include <iostream.h>
#include <conio.h>
#define R 2
#define C 4
class demo_arr
{
 int arr[R][C];

public :
 void input()
 {
 int i,j;
 for(i=0;i<R;i++)
 for(j=0;j<C;j++)
 {
 cout<<"\nENTER arr["<<i<<"]["<<j<<"] ELEMENT :=";
 cin>>arr[i][j];
 }
 }

void sort()
{
 int i, j, k, t;
 for(i=0;i<R;i++)
 {
 for(j=0;j<C;j++)
 for(k=j+1;k<C;k++)
 if(arr[i][j]>arr[i][k])
 {
 t=arr[i][j];
 arr[i][j]=arr[i][k];
 arr[i][k]=t;
 }
 }
 show();
 }

void show()
{
 int i,j;
 cout<<"\nARRAY ELEMENTS ARE \n";
 for(i=0;i<R;i++)
 {
 cout<<"\nROW "<<i+1<<"\n";
 for(j=0;j<C;j++)
 cout<<arr[i][j]<<"\t";
 cout<<endl;
 }
 }
};

void main()
{
 clrscr();

 demo_arr obj;
 obj.input();
 obj.show();
 cout<<"\nSORTED ARRAY ELEMENTS ARE \n";
 obj.sort();
 getch();
}
```

### 输出：
请输入 arr[0][0] 元素 :- 12

请输入 arr[0][1] 元素 :- 45

请输入 arr[0][2] 元素 :- 89

请输入 arr[0][3] 元素 :- 11

请输入 arr[1][0] 元素 := 17
请输入 arr[1][1] 元素 := 19
请输入 arr[1][2] 元素 := 10
请输入 arr[1][3] 元素 := 26
数组元素为
第 1 行 -> 12 45 89 11
第 2 行 -> 17 19 10 26
排序后的数组元素为
数组元素为
第 1 行 -> 11 12 45 89
第 2 行 -> 10 17 19 26

### 说明：
一维数组排序的逻辑之前已介绍。现在，假设将二维数组的每一行视为一维数组进行排序。第二和第三个循环共同执行排序，外部循环对所有行执行此操作。

```cpp
/* PROG 6.22 SUM OF DIAGONAL ELEMENTS OF A SQUARE MATRIX */
#include <iostream.h>
#include <conio.h>
#define R 3
#define C 3
class sqr_mat
{
int arr[R][C];
public :
void input ( );
int diag_sum( );
void display( );
};
void sqr_mat::input( )
```

