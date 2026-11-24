

int m[5];
m[0] = 10;
m[4] = 20;
for(i=1;i<4;i++)
{
    m[i] = 0;
}
printf("the elements of the array follow \n");
for(i=0;i<5;i++)
{
    printf("%d\n",m[i]);
}
}

在上述程序中，我们直接将第0个元素和第4个元素的值分别赋为10和20。其他元素（第1、2和3个）的值在for循环中被赋为零。

```
The output of the program is given below:
the elements of the array follow
10
0
0
0
20
```

在下一个示例中，我们再次展示该程序，但与上述程序中直接为数组的第一个和最后一个元素赋值不同，我们通过下标使用指定初始化器显式地初始化它们。

```
// Example 8.9
#include<stdio.h>
int main()
{
    int i;
    int m[5]=
    { [0]=10, // initialize elements with designated
      initializers
      [4]=20
    };
    printf("The elements of the array follow \n");
    for(i=0;i<5;i++)
    printf("%d\n",m[i]);
}
```

程序的结果如下
数组的元素如下
10
0
0
0
20

仔细查看上述程序。我们使用指定初始化器[0]和[4]显式地为数组元素赋值。注意，最后一个赋值后面没有逗号。初始化在花括号内进行，右花括号后跟一个分号。任何未显式初始化的元素都会被隐式初始化为零。这种语法在早期的C90版本中是不允许的。

指定初始化器支持用于用户定义的数据类型，例如数组、结构体和联合体。指定初始化器（或称指示符）指向要初始化的特定元素。指示符列表是一个或多个指示符的逗号分隔列表。后跟等号的指示符列表构成一个指定。

指定初始化器允许以下灵活性：

- 用户定义数据类型中的元素可以按任何顺序初始化。
- 初始化器列表可以省略数据类型中任何位置声明的元素。被省略的元素将像静态对象一样初始化：算术类型初始化为0；指针初始化为NULL。

## 可变长度数组

在C99中，数组的大小是常量且预先确定的。假设我们在编译时不知道数组的大小，那么在不使用动态内存分配的情况下如何处理这种情况？C99允许我们通过使用可变长度数组来处理大小未知的数组。可变长度数组是指其长度或大小在执行时定义的数组。以下示例展示了使用可变长度数组的方法。在示例中，我们声明了一个名为printarray的函数，它接受两个参数：一个表示数组大小的整数和另一个整数数组。我们在运行时获取arraysize。在for循环中，为了简单起见，我们将数组元素的值生成为数组索引i的平方。如果需要，也可以通过scanf函数为for循环获取不同的值。然后我们调用函数printarray，并传递数组大小和数组的所有元素。请看下面语句的简洁性

printarray (arraysize, array);
数组元素的值在被调用的函数中打印。

```
// Example 8.10
#include<stdio.h>
int main ()
{
void printarray(int size, int arr[size]);
int i, arraysize;
printf("enter size of array ");
scanf("%d",&arraysize);
int array[arraysize]; // declare variable length array
printf("\nsize of (array) array size of %d bytes\n", sizeof(array));
for(i=0; i<arraysize; i++)
{
 array[i]=i*i;
}
printf("\n one-dimensional Array\n");
printarray(arraysize, array);
}

void printarray (int size, int array[size])
{
 int i;
 for( i=0; i<size; i++)
 {
 printf("array[%d]=%d\n",i,array[i]);
 }
}
```

程序结果
enter size of array 6
size of (array) array size of 24 bytes
一维数组
array[0]=0
array[1]=1
array[2]=4
array[3]=9
array[4]=16
array[5]=25

## 案例研究：二分查找

存在多种查找方法。我们在第7章中已经讨论过线性查找。在这里，我们来看二分查找。二分查找的一个重要前提是数据在数组中是有序的，或者按升序或降序排列，就像电话簿中的名字按字母顺序排列一样。

现在让我们研究二分查找的算法以理解其概念。我们将假设数字数组按递增顺序排列。

```
Algorithm for Binary Search(a[n], x, left, right)
{
 int a[n]; /* subscript of left most element will be 0 and
 right most n-1 */
 left = 0
 right = n-1
 found = false;
 while (left < right)
 {
 mid = (left + right)/2;
 if (a[mid] == x) found = true;
 else
 if (a[mid] < x) left = mid + 1;
 else right = (mid-1);
 }
 if (found) print ("found"); else print ("Not found");
}
```

下面给出了实现二分查找算法的程序：

```
/* Example 8.11 */
/* Binary search- The numbers are ordered*/
#include <stdio.h>
#define UPPER 5
#define TRUE 1
#define FALSE 0
int main ()
{
int left =0, mid=0, right=UPPER, found=FALSE;
int x;
int a [] = {10, 20, 30, 40, 50, 60};
printf("ENTER THE NUMBER TO SEARCH\n");
scanf("%d", &x);
while ((left <= right) && (!found))
{
mid = (left+right)/2;
if (a[mid]==x) found = TRUE;
else
if (a[mid] < x)
left = (mid +1);
else
right = (mid-1);
}
if (found)
printf("found the number %d in position %d\n", x, mid+1);
else
printf("NOT found the number %d", x);
}
```

在数组中查找一个数字时程序的结果

```
ENTER THE NUMBER TO SEARCH
60
found the number 60 in position 6
```

在数组中未找到要查找的数字时程序的结果
ENTER THE NUMBER TO SEARCH
25
NOT found the number 25

尝试理解程序的工作原理。它忠实地实现了该算法。

## 总结

数组是用户定义的数据类型，包含多个相同类型的元素。在C语言中，对于大小为n的数组，数组下标从0开始到n-1结束。数组可以声明为一维或多维。数组的类型，如 **整数**、**浮点数** 或 **字符**，必须在使用前声明。数组元素的初始值也可以定义。数组元素在内存中连续存储。数组a的第一个元素的地址是&a[0]。多维数组及其操作也进行了讨论。二维数组被视为行和列的形式。右方括号给出列数，左方括号指示行数。我们开发了用于查找矩阵转置、打印上三角矩阵和矩阵乘法的程序。在本章中，我们还讨论了C99中引入的两个新概念，即可变长度数组和指定数组初始化器。二分查找算法作为案例研究进行了讨论。

## 复习问题

- 1. 判断正误：
- (a) 数组可以同时包含浮点数和整数。
- (b) 整数数组可以包含int、char和long。
- (c) 在C语言中，数组的第一个元素的下标始终是[0]。
- (d) 数组有助于简化同类型多个变量的声明。
- (e) 数组的元素存储在内存的随机位置。
- (f) &s1[10]是数组变量s1的第11个元素的地址。
- (g) 一个4维数组在变量名后面会包含四对方括号。
- (h) 在线性查找中，对于大小为n的数组，需要进行n次比较来查找一个值。
- (i) 在C语言中，数组索引从1开始。
- (j) 二分查找需要log n次比较。
- (k) 二分查找要求数组是有序的。
- (l) *if (flag)*表示 *flag = 1* 是否成立
- (m) 不使用数组解决查找问题并不容易。
- (n) 动态初始化器可以直接为选定的数组元素赋值。
- (o) 可变长度数组有助于在运行时声明数组大小。

- 2. 下面给出了二分查找的另一种算法。
- 步骤1：left = 0 right = n – 1
- 步骤2：While (left < right )
- { mid = (left + right)/2
- if (a[mid] < x)

