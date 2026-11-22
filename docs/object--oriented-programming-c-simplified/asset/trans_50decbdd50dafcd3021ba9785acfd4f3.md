

## 第 13 章 模板编程

### 13.1 简介

模板是 C++ 最重要、最有用的特性之一，该特性是在几年前才添加的。模板提供了泛型类的概念。使用一个适用于所有数据类型的函数或类即为泛化。借助模板和函数，我们可以创建泛型数据类型，这一思想引出了泛型编程。在泛型编程中，泛型数据类型作为参数传递给函数和类。

- 模板提供了泛型类的概念。
- 使用一个适用于所有数据类型的函数或类即为泛化。
- 借助模板和函数，我们可以创建泛型数据类型，这一思想引出了泛型编程。
- 在泛型编程中，泛型数据类型作为参数传递给函数和类。
- 模板类似于宏，可以适用于不同类型的数据。
- 为函数创建的模板，使得该函数可适用于多种数据类型，称为函数模板。
- 例如，编写了一个名为 max 的函数模板，用于查找两个整数、两个浮点数、两个字符等的最大值。
- 同样，当为类编写模板，使得一个类可适用于多种数据类型时，称为类模板。

### 13.2 函数模板

- 当我们编写一个可适用于不同数据类型的函数定义时，即创建了函数模板。
- 函数模板不占用内存空间。
- 函数模板的实际定义是在使用特定数据类型调用函数时生成的。
- 函数模板并不会节省内存。
- 函数模板只是让我们免于为不同数据类型编写相同数量的代码。
- 创建函数模板的语法：

```
template <class name>
function definition;
```

在函数定义之前，我们编写关键字 template。在尖括号 < 和 > 中，我们编写 class 以及任何用作泛型类型的名称。该名称可以是单个字符或一个单词（类似于标识符）。名称通常大写，但也可以是小写。

下面给出一个函数模板的小示例。

```cpp
/*PROG 13.1 DISPLAYING DIFFERENT TYPES OF VARIABLES WITH THEIR TYPE USING FUNCTION TEMPLATE */
#include <iostream.h>
#include <typeinfo.h>
template <class FUNC>
void show(FUNC par)
{
cout << "Displaying" << typeid(par).name() << "Parameter" << par << endl;
}
void main( )
{
int x = 234;
float y = 34.56f;
double d = 3.444456;
char ch = 'P';
char *s = "Template";
show(x);
show(y);
show(d);
show(ch);
show(s);
}
```

输出：
Displaying int Parameter 234
Displaying float Parameter 34.56
Displaying double Parameter 3.44446
Displaying char Parameter P
Displaying char * Parameter Template

### 说明

函数模板编写如下：

```cpp
void show(FUNC par)
{
    cout << "Displaying" << typeid(par).name() << "<Parameter>" << par
         << endl;
}
```

每当你想要创建函数模板或类模板时，都必须编写一行 template<class FUNC>。名称 FUNC 是泛型数据类型名称。当使用特定数据类型进行函数调用时，它会被实际数据类型替换。语句 typeid(par).name 给出变量的实际数据类型，如前所述。在 main 中，当调用以下函数时，根据传递的参数类型，内存中会生成单独的函数定义。

```cpp
show(x);
show(y);
show(d);
show(ch);
show(s);
```

例如，对于 show(x)，由于 x 的类型为 int，将生成如下函数定义（因为函数模板 void show( )FUNC par）：

```cpp
void show(FUNC par)
{
    cout << "Displaying" << typeid(par).name() << "<Parameter>" << par
         << endl;
}
```

对于其他数据类型，也会生成相应的函数定义。也就是说，对于 5 种不同的数据类型，函数模板 show 在内存中生成了 show 的五个不同版本。因此，函数模板并不节省内存。它只是让我们免于编写适用于不同数据类型的重复代码。

```cpp
/* PROG 13.2 TO FIND MAXIMUM OF TWO NUMBER USING FUNCTION TEMPLATE */
#include <iostream.h>
#include <conio.h>
template < class FUNC >
FUNC max2(FUNC a, FUNC b)
{
 return (a>b? a :b);
}
void main( )
{
 int x=10,y=20;
 float f1=2.4, f2=4.5;
 char ch1='A', ch2='B';
 clrscr( );
 cout << "\n Max of two integers " << x << " & " << y
      << " is" << endl;
 cout << max2(x,y);
 cout << "\n Max of two floats " << f1 << " & " << f2
      << " is" << endl;
 cout << max2(f1,f2);
 cout << "\n Max of two chars " << ch1 << " & " << ch2
      << " is" << endl;
 cout << max2(ch1,ch2);
 getch( );
}
```

输出：
Max of two integers 10 & 20 is 20
Max of two floats 2.4 & 4.5 is 4.5
Max of two chars A & B is B

### 说明

在程序中，我们编写了一个函数模板，用于查找作为参数传递的不同数据类型的最大值，并从函数模板中返回它。函数模板编写如下：

```cpp
template < class FUNC >
FUNC max2(FUNC a, FUNC b)
{
 return (a>b ? a :b);
}
```

这里只使用了一种泛型数据类型，但用了三次：两次作为函数模板 max2 的参数，第三次作为函数模板 max2 的返回类型。

在 main 中，再次遇到函数调用 max2(x,y)、max2(f1,f2) 和 max2(ch1,ch2)。从函数模板定义生成了三个不同的函数，所有泛型类型的实例分别在单独的函数定义中被替换为 int、float 和 char。

如下所示：

```cpp
int max2(int a, int b)
{
    return (a>b ? a :b);
}
float max2(float a, float b)
{
    return (a>b ? a :b);
}
char max2(char a, char b)
{
    return (a>b ? a :b);
}
```

```cpp
/* PROG 13.3 SORTING ARRAY ELEMENTS USING FUNCTION TEMPLATE VER 1*/
#include <iostream.h>
#define S 5
template<class TYPE>
void sort(TYPE arr[])
{
    int i,j;
    for(i=0;i<S;i++ )
    for(j=i+1;j<S;j++ )
    if(arr[i]>arr[j])
    {
        TYPE t = arr[i];
        arr[i] = arr[j];
        arr[j] = t;
    }
    for(i=0;i<S;i++ )
    cout << arr[i] << " ";
    cout << endl;
}
```

```cpp
void main( )
{
    int arr[S]={1, 34, 56,22, 15};
    float far[S]={2.3, 1.5, 4.8, 1.3, 5.8};
    char carr[S]={'a','c','e','b','d'};
    cout << "SORTED INTEGER ARRAY" << endl;
    sort(arr);
    cout << "SORTED FLOAT ARRAY" << endl;
    sort(far);
    cout << "SORTED CHAR ARRAY" << endl;
    sort(carr);
}
```
输出：
SORTED INTEGER ARRAY
1 15 22 34 56
SORTED FLOAT ARRAY
1.3 1.5 2.3 4.8 5.8
SORTED CHAR ARRAY
a b c d e

![](img/c847567204fa5bd1eb37c1263c328704_633_0.png)

图 13.1. 显示程序 13.3 的输出屏幕

### 说明

这次我们编写了一个函数模板 sort，用于对不同数据类型的数组进行排序。排序逻辑之前已在数组中使用过，无需再次讨论。在 main 中，我们初始化了三个类型为 int、float 和 char 的数组。当调用函数 sort(arr)、sort(far) 和 sort(carr) 时，会生成三个不同版本的函数模板，泛型类型 TYPE 分别被替换为 int、float 和 char。其余部分易于理解。

```cpp
/* PROG 13.4 SORTING ARRAY ELEMENTS USING FUNCTION TEMPLATE VER 2*/
#include <iostream.h>
#include <typeinfo.h>
#define S 5
```

```cpp
template<class TYPE>
void sort(TYPE arr[])
{
    int i,j;
    for(i=0;i<S;i++)
    for(j=i+1;j<S;j++)
    if(arr[j]>arr[i])
    {
        TYPE t=arr[i];
        arr[i]=arr[j];
        arr[j]=t;
    }
}

template<class TYPE>
void input(TYPE arr[])
{
    int i;
    cout << "Enter" << S << " " << typeid(arr[0]).name() << " numbers" << endl;
    for(i=0;i<S;i++)
    cin >> arr[i];
}

template<class TYPE>
void show(TYPE arr[])
{
    int i;
    for(i=0;i<S;i++)
    cout << arr[i] << " " << ",";
    cout << endl;
}

void main()
{
    int a[5];
    input(a);
    sort(a);
    cout << "SORTED ARRAY IS" << endl;
    show(a);
    float f[5];
}
```

