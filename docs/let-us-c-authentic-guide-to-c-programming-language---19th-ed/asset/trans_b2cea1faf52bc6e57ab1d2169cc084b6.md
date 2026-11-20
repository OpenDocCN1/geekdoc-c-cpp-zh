

与通过下标访问相比。然而，从编程便利性的角度来看，我们应遵循以下原则：

如果数组元素需要按固定顺序访问（例如从头到尾、从尾到头、每隔一个元素或任何此类确定逻辑），则应使用指针访问数组元素。

如果访问元素没有固定逻辑，使用下标访问元素会更容易。

## 将数组传递给函数

我们已经知道如何将数组的单个元素或数组中单个元素的地址传递给函数。现在让我们看看如何将整个数组传递给函数。请考虑以下程序：

```c
/* Demonstration of passing an array to a function */
#include <stdio.h>
void display1( int * , int ) ;
void display2( int [ ] , int ) ;
int main( )
{
    int num[ ] = { 24, 34, 12, 44, 56, 17 } ;
    display1( &num[0], 6 ) ;
    display2( &num[0], 6 ) ;
    return 0 ;
}
void display1( int *ptr, int n )
{
    int i ;
    for ( i = 0 ; i <= n - 1 ; i++ )
    {
        printf( "element = %d\n", *ptr ) ;
        ptr++ ;   /* increment pointer to point to next element */
    }
}
void display2( int ptr[], int n )
{
    int i ;
    for ( i = 0 ; i <= n - 1 ; i++ )
        printf( "element = %d\n", ptr[ i ] ) ;
}
```

这里，第零个元素的地址和数组中的元素个数正在被传递给 display1() 函数。for 循环使用指针访问数组元素。请注意，必须传递数组中的元素总数，否则函数将不知道何时终止 for 循环。

相同的参数也正在被传递给 display2()。但它们以不同的形式接收

```c
void display2( int ptr[], int n )
```

这里，虽然 ptr 仍然是整数指针，但数组表示法让我们可以使用方便的表达式 ptr[i] 来访问数组元素，而无需对 ptr 执行任何指针运算。

请注意，第零个元素的地址（通常称为基址）也可以通过仅传递数组名来传递。因此，以下两个函数调用是相同的：

```c
display1( &num[ 0 ], 6 );
display1( num, 6 );
```

## 真正的精髓

如果你已经掌握了数组元素在内存中的存储概念和指针运算，这里有一些值得深思的内容。再次考虑以下数组：

```c
int num[ ] = { 24, 34, 12, 44, 56, 17 };
```

我们知道，提及数组名时，我们会得到其基址。因此，通过说 *num*，我们可以引用数组的第零个元素，即 24。可以轻松看出，*num* 和 *( num + 0 ) 都引用 24。

同样，通过使用 *( num + 1 )，我们可以引用数组的第一个元素，即 34。事实上，这就是 C 编译器在内部所做的。当我们说 num[ i ] 时，C 编译器在内部将其转换为 *( num + i )。这意味着以下所有表达式都相同：

```c
num[ i ]   *( num + i )   *( i + num )   i[ num ]
```

下面是一个程序来证明我的观点。

```c
/* Accessing array elements in different ways */
#include <stdio.h>
int main( )
{
	int num[ ] = { 24, 34, 12, 44, 56, 17 } ;
	int i ;
	for ( i = 0 ; i <= 5 ; i++ )
	{
		printf ( "address = %u ", &num[i] ) ;
		printf ( " element = %d %d ", num[i], *( num + i ) ) ;
		printf ( " %d %d\n", *( i + num ), i[ num ] ) ;
	}
	return 0 ;
}
```

该程序的输出如下：

```
address = 65512 element = 24 24 24 24
address = 65516 element = 34 34 34 34
address = 65520 element = 12 12 12 12
address = 65524 element = 44 44 44 44
address = 65528 element = 56 56 56 56
address = 65532 element = 17 17 17 17
```

## 灵活数组

如果在编写程序时不知道数组的大小，可以在执行期间接收它。如下所示。

```c
int max ;
scanf ( "%d", &max ) ;
int arr[ max ] ;
```

这使得数组更加灵活，因为我们不必在编写程序时确定其大小。此功能已在 C99 中添加，旧编译器会拒绝它，因为它们期望数组维度是正非零整数常量。

可变大小的数组也可以通过使用标准库函数 malloc() 来创建。以下程序展示了如何使用它。

```c
/* Flexible array size */
#include <stdio.h>
#include <stdlib.h>
int main( )
{
    int max, i, *p ;
    printf( "Enter array size: " ) ;
    scanf( "%d", &max ) ;
    p = ( int * ) malloc ( max * sizeof ( int ) );
    for ( i = 0 ; i <= max ; i++ )
    {
        p[i] = i * i ;
        printf( "%d ", p[i] ) ;
    }
    return 0 ;
}
```

对 malloc() 函数，我们需要传递要在内存中分配的字节数。这样做后，它会分配字节并将分配块的基址作为 void 指针返回。我们需要将 void 指针转换为 int 指针。此转换是必要的，因为无法对 void 指针执行操作。转换是使用类型转换操作完成的。在类型转换操作中，目标类型应用 ( ) 括起来。一旦地址赋给 p，就可以通过表达式 p[i] 将其用作普通数组。

## 返回数组

数组可以传递给函数，同样也可以从函数返回。如下程序所示。

```c
#include <stdio.h>
int * fun ( int * num ) ;
int main( )
{
    int max, *p, i ;
    p = fun ( &max ) ;
    for ( i = 0 ; i < max ; i++ )
        printf( "%d ", p[i] ) ;
    return 0 ;
}
int * fun ( int *num )
{
    static int arr[] = { 10, 20, 30, 40, 50 } ;
    *num = sizeof( arr ) / sizeof( arr[ 0] );
    return arr ;
}
```

关于该程序，有几个重要点需要注意：

- (a) arr 已声明为 static，以确保在从 fun() 返回控制权时它仍然保持活动状态，我们可以在 main() 中访问它。
- (b) 当我们尝试从 fun() 返回数组 arr 时，返回的只是其基址。因此 fun() 的返回类型是 int *。
- (c) 由于函数只能返回一个值，数组地址通过 return 语句显式返回，而数组大小则通过 num 使用引用传递返回。
- (d) 数组中的元素个数通过将数组大小除以其第 0 个元素的大小来获得。

![](img/514a0dd9e574c2180d1bdfd5c1b238ae_244_0.png)

## 问题 13.1

编写一个程序，交换 10 元素数组中奇数位置和偶数位置的元素。

### 程序

```c
/* Interchange adjacent elements of an array */
#include <stdio.h>
int main()
{
    int num[] = { 12, 4, 5, 1, 9, 13, 11, 19, 54, 34 };
    int i, t;
    for ( i = 0 ; i <= 9 ; i = i + 2 )
    {
        t = num[i];
        num [ i ] = num [ i + 1 ];
        num [ i + 1 ] = t;
    }
    for ( i = 0 ; i <= 9 ; i++ )
        printf( "%d", num[ i ] );
    return 0 ;
}
```

### 输出

```
4 12 1 5 13 9 19 11 34 54
```

## 问题 13.2

编写一个程序，将 5 元素整数数组的内容按逆序复制到另一个数组中。

### 程序

```c
/* Program to copy one array into another in reverse order */
#include <stdio.h>
int main( )
{
    int arr1[ 5 ], arr2[ 5 ], i, j ;
    printf( "\nEnter 5 elements of array.\n" ) ;
    for ( i = 0 ; i < 4 ; ++i )
        scanf( "%d", &arr1[ i ] ) ;
    for ( i = 0, j = 4 ; i < 4 ; ++i, j-- )
        arr2[ j ] = arr1[ i ] ;
    printf( "\nElements in reverse order.\n" ) ;
    for ( i = 0 ; i < 4 ; ++i )
        printf( "%d", arr2[ i ] ) ;
    return 0 ;
}
```

### 输出

```
Enter 5 elements of array:
10 20 30 40 50
Elements in reverse order:
50 40 30 20 10
```

## 问题 13.3

一个数组包含 10 个整数。接收要在数组中搜索的数字作为输入。编写一个程序在数组中搜索此数字，并显示它在数组中出现的次数。

