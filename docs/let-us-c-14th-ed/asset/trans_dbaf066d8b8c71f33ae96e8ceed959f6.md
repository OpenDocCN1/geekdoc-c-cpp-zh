
请注意，数组元素存储在连续的内存位置中，由于它是整型数组，每个元素占用 2 字节。当你运行此程序时，可能会得到不同的地址，但可以肯定的是，每个后续地址都比其直接前驱地址大 4 字节（Turbo C/C++ 中为 2 字节）。

接下来的两个程序展示了访问此数组元素的方式。

```
# include <stdio.h>
int main( )
{
    int num[ ] = { 24, 34, 12, 44, 56, 17 } ;
    int i ;
    for ( i = 0 ; i <= 5 ; i++ )
    {
        printf( "address = %u ", &num[i] ) ;
        printf( "element = %d\n", num[i] ) ;
    }
    return 0 ;
}
```

此程序的输出如下：

```
address = 65512 element = 24
address = 65516 element = 34
address = 65520 element = 12
address = 65524 element = 44
address = 65528 element = 56
address = 65532 element = 17
```

使用带下标变量访问数组元素的方法我们已经了解。事实上，此方法在此给出，以便与下一种方法进行轻松比较，下一种方法使用指针访问数组元素。

```
# include <stdio.h>
int main( )
{
    int num[ ] = { 24, 34, 12, 44, 56, 17 } ;
    int i, *j ;
    j = &num[0]; /* assign address of zeroth element */
    for ( i = 0 ; i <= 5 ; i++ )
    {
        printf ( "address = %u ", j ) ;
        printf ( "element = %d\n", *j ) ;
        j++ ; /* increment pointer to point to next location */
    }
    return 0 ;
}
```

此程序的输出如下：

```
address = 65512 element = 24
address = 65516 element = 34
address = 65520 element = 12
address = 65524 element = 44
address = 65528 element = 56
address = 65532 element = 17
```

在此程序中，首先，我们使用语句将数组的基地址（第 0 个元素的地址）收集到变量 j 中，

```
j = &num[0]; /* assigns address 65512 to j */
```

第一次进入循环时，j 包含地址 65512，该地址处的值为 24。这些值使用以下语句打印，

```
printf ( "address = %u ", j ) ;
printf ( "element = %d\n", *j ) ;
```

递增 j 后，它指向其类型的下一个内存位置（即位置号 65516）。但位置号 65516 包含数组的第二个元素，因此当 printf() 语句第二次执行时，它们会打印出数组的第二个元素及其地址（即 34 和 65516）……以此类推，直到打印完数组的最后一个元素。

显然，会出现一个问题：上述两种方法应该在何时使用哪种。通过指针访问数组元素始终比通过下标访问更快。然而，从编程便利性的角度来看，我们应遵循以下原则：

如果元素需要按固定顺序访问，例如从头到尾、从尾到头、每隔一个元素或任何此类确定逻辑，则应使用指针访问数组元素。

相反，如果访问元素没有固定逻辑，则使用下标访问元素会更容易。然而，在这种情况下，通过指针访问元素的速度仍然快于下标。

## 将整个数组传递给函数

在上一节中，我们看到了两个程序——一个是将数组的单个元素传递给函数，另一个是将单个元素的地址传递给函数。现在让我们看看如何将整个数组传递给函数，而不是其单个元素。请考虑以下示例：

```c
/* Demonstration of passing an entire array to a function */
#include <stdio.h>
void display( int *, int ) ;
int main( )
{
    int num[ ] = { 24, 34, 12, 44, 56, 17 } ;
    display ( &num[ 0 ], 6 ) ;
    return 0 ;
}
void display( int *j, int n )
{
    int i ;
    for ( i = 0 ; i <= n - 1 ; i++ )
    {
        printf( "element = %d\n", *j ) ;
        j++ ; /* increment pointer to point to next element */
    }
}
```

在此处，display() 函数用于打印数组元素。请注意，第 0 个元素的地址正在传递给 display() 函数。for 循环与之前用于通过指针访问数组元素的程序中的循环相同。因此，仅将数组第 0 个元素的地址传递给函数，就等同于将整个数组传递给函数。还需要传递数组中元素的总数，否则 display() 函数将不知道何时终止 `for` 循环。请注意，第 0 个元素的地址（许多时候称为基地址）也可以通过仅传递数组名来传递。因此，以下两个函数调用相同：

```
display ( &num[ 0 ], 6 );
display ( num, 6 );
```

## 真正的精髓

如果你已经掌握了数组元素在内存中的存储概念和指针运算，这里有一些真正值得深思的内容。再次考虑以下数组：

![](img/ba4d03fb54edbb0717add6d6c33d7c02_283_0.png)

图 13.3

在 C 中声明上述数组的方式如下，

```
int num[] = { 24, 34, 12, 44, 56, 17 };
```

我们还知道，提及数组名时，会得到其基地址。因此，通过 `*num`，我们可以引用数组的第 0 个元素，即 24。可以轻松看出 `*num` 和 `*( num + 0 )` 都引用 24。

同样，通过 `*( num + 1 )`，我们可以引用数组的第一个元素，即 34。事实上，这就是 C 编译器在内部所做的操作。当我们说 `num[ i ]` 时，C 编译器在内部将其转换为 `*( num + i )`。这意味着以下所有表示法都相同：

```
num[ i ]
*( num + i )
*( i + num )
i[ num ]
i [ num ]
```

下面是一个证明我观点的程序。

```
/* Accessing array elements in different ways */
#include <stdio.h>
int main( )
{
    int num[ ] = { 24, 34, 12, 44, 56, 17 } ;
    int i ;
    for ( i = 0 ; i <= 5 ; i++ )
    {
        printf ( "address = %u ", &num[i] ) ;
        printf ( "element = %d %d ", num[i] , *( num + i ) ) ;
        printf ( "%d %d\n", *( i + num ), i[ num ] ) ;
    }
    return 0 ;
}
```

此程序的输出如下：

```
address = 65512 element = 24 24 24
address = 65516 element = 34 34 34 34
address = 65520 element = 12 12 12 12
address = 65524 element = 44 44 44 44
address = 65528 element = 56 56 56 56
address = 65532 element = 17 17 17 17
```

## 总结

- (a) 数组与普通变量类似，区别在于它可以存储多个相同类型的元素。
- (b) 编译器不会对数组进行边界检查。
- (c) 数组变量充当指向数组第 0 个元素的指针。在一维数组中，第 0 个元素是一个单值，而在二维数组中，该元素是一个一维数组。
- (d) 递增指针后，它指向其类型的下一个位置。
- (e) 数组元素存储在连续的内存位置中，因此可以使用指针访问它们。
- (f) 指针上只能进行有限的运算。

## 练习

### [A] 以下程序的输出将是什么：

```
(a) # include <stdio.h>
int main( )
{
    int num[ 26 ], temp ;
    num[ 0 ] = 100 ;
    num[ 25 ] = 200 ;
    temp = num[ 25 ] ;
    num[ 25 ] = num[ 0 ] ;
    num[ 0 ] = temp ;
    printf ( "%d %d\n", num[ 0 ], num[ 25 ] ) ;
    return 0 ;
}
```

```
(b) # include <stdio.h>
int main( )
{
    int array[ 26 ], i ;
    for ( i = 0 ; i <= 25 ; i++ )
    {
        array[ i ] = 'A' + i ;
        printf ( "%d %c\n", array[ i ], array[ i ] ) ;
    }
    return 0 ;
}
```

```
(c) # include <stdio.h>
int main( )
{
    int sub[ 50 ], i ;
    for ( i = 0 ; i <= 48 ; i++ )
    {
        sub[ i ] = i ;
        printf ( "%d\n", sub[ i ] ) ;
    }
    return 0 ;
}
```

### [B] 指出以下程序片段中的错误（如果有）：

(a) /* mixed 包含一些 char 值和一些 int 值 */

```
# include <stdio.h>
int char mixed[ 100 ];
int main()
{
    int a[ 10 ], i;
    for ( i = 1 ; i <= 10 ; i++ )
    {
        scanf ( "%d", a [ i ] );
        printf ( "%d\n", a [ i ] );
    }
    return 0 ;
}
```

```
(b) # include <stdio.h>
int main()
{
    int size ;
    scanf ( "%d", &size ) ;
    int arr[ size ] ;
    for ( i = 1 ; i <= size ; i++ )
    {
        scanf ( "%d", &arr[ i ] ) ;
        printf ( "%d\n", arr[ i ] ) ;
    }
    return 0 ;
}
```

```
(c) # include <stdio.h>
int main()
{
    int i, a = 2, b = 3 ;
    int arr[ 2 + 3 ] ;
    for ( i = 0 ; i < a+b ; i++ )
    {
        scanf ( "%d", &arr[ i ] ) ;
        printf ( "%d\n", arr[ i ] ) ;
    }
    return 0 ;
}
```

### [C] 回答以下问题：

- (a) 数组是一组：
