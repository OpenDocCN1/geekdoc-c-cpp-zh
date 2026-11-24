

## 示例 16：详细说明如何使用指针修改数组元素

```c
#include<stdio.h>
int main()
{
 int arr[5] = { 100, 200, 300, 400, 500}, i;
 int *ptr = arr;
 printf("The array elements Before modification \n");
 for(i = 0; i < 5; i++)
 {
 printf("arr[%d] = %d\n",i,*(ptr+i));
 }
 //changing 3rd element(300) as 1000.
 *(ptr+2) = 1000;
 printf("The array elements After modification \n");
 for(i = 0; i < 5; i++)
 {
 printf("arr[%d] = %d\n",i,*(ptr+i));
 }
 return 0;
}
```

## 输出

The array elements Before modification
arr[0] = 100
arr[1] = 200
arr[2] = 300
arr[3] = 400
arr[4] = 500
The array elements After modification
arr[0] = 100
arr[1] = 200
arr[2] = 1000
arr[3] = 400
arr[4] = 500

## 示例 17：详细说明如何使用指针交换数组元素

```c
#include<stdio.h>
int main()
{
int arr[5] = { 100, 200, 300, 400, 500}, i;
int *ptr = arr;
printf("The array elements Before Swapping \n");
for(i = 0; i < 5; i++)
{
printf("arr[%d] = %d\n",i,*(ptr+i));
}
//Swapping with a third variable
*(ptr+5) = *(ptr+2);
*(ptr+2) = *(ptr+3);
*(ptr+3) = *(ptr+5);
printf("The array elements After Swapping \n");
for(i = 0; i < 5; i++)
{
printf("arr[%d] = %d\n",i,*(ptr+i));
}
return 0;
}
```

## 输出

The array elements Before Swapping
arr[0] = 100
arr[1] = 200
arr[2] = 300
arr[3] = 400
arr[4] = 500
The array elements After Swapping
arr[0] = 100
arr[1] = 200
arr[2] = 400
arr[3] = 300
arr[4] = 500

## 示例 18：详细说明如何在不使用第三个变量的情况下使用指针交换两个数组元素

```c
#include<stdio.h>
int main()
{
 int arr[5] = {100, 200, 300, 400, 500}, i;
 int *ptr = arr;
 printf("The array elements Before Swapping \n");
 for(i = 0; i < 5; i++)
 {
   printf("arr[%d] = %d\n",i,*(ptr+i));
 }
 //Swapping without a third variable
 *(ptr+2) = *(ptr+2) + *(ptr+3);
 *(ptr+3) = *(ptr+2) - *(ptr+3);
 *(ptr+2) = *(ptr+2) - *(ptr+3);
 printf("The array elements After Swapping \n");
 for(i = 0; i < 5; i++)
 {
   printf("arr[%d] = %d\n",i,*(ptr+i));
 }
 return 0;
}
```

## 输出

The array elements Before Swapping
arr[0] = 100
arr[1] = 200
arr[2] = 300
arr[3] = 400
arr[4] = 500
The array elements After Swapping
arr[0] = 100
arr[1] = 200
arr[2] = 400
arr[3] = 300
arr[4] = 500

## 5.1.10 C 中的按引用调用

- 在按引用调用中，变量的地址作为实际参数传递给函数调用。
- 由于传递的是实际参数的地址，可以通过更改形式参数来修改实际参数的值。
- 在按引用调用中，形式参数和实际参数的内存分配相似。函数中的所有操作都在实际参数地址存储的值上执行，修改后的值将存储在同一地址。

## 示例 19：使用按引用调用给数字加 100 的基本示例

```c
#include<stdio.h>
void change(int *num) ;
int main()
{
int x=100;
printf("Before function call x = %d \n", x);
change(&x);//passing reference in function
printf("After function call x = %d \n", x);
return 0;
}
void change(int *num)
{
printf("Before adding value inside function =%d \n",*num);
*num = (*num) + 100;
printf("After adding value inside function num=%d \n", *num);
}
```

## 输出

Before function call x = 100
Before adding value inside function num=100
After adding value inside function num=200
After function call x = 200

## 示例 20：使用按引用调用交换两个变量值的示例

```c
#include <stdio.h>
void swap(int *a, int *b);
int main()
{
int a = 10;
int b = 20;
printf("Before swapping the values a = %d, b = %d\n",a,b);
swap(&a,&b);
return 0;
}
void swap (int *a, int *b)
{
int temp;
temp = *a;
*a=*b;
*b=temp;
printf("After swapping values in function a = %d, b = %d\n", *a,*b);
}
```

## 输出

Before swapping the values a = 10, b = 20
After swapping values in function a = 20, b = 10

## 5.1.11 C 中的动态内存分配

数组基本上是固定数量值的集合，因此一旦声明，就无法更改。

但有时声明的数组大小可能不足。在这种情况下，在运行时手动分配内存可以是一个实用的解决方案，这在 C 语言编程中被称为动态内存分配。

动态内存分配可以通过名为 malloc()、calloc()、realloc() 和 free() 的库函数完成，这些函数定义在 <stdio.h> 头文件中。

### 5.1.11.1 malloc()

"malloc" 这个名字代表内存分配。

malloc() 函数保留指定字节数的内存块。并且，它返回一个 void 指针，可以强制转换为任何形式的指针。

### malloc() 的语法

```c
ptr = (castType*) malloc(size);
```

### 示例：

```c
ptr = (float*) malloc(100 * sizeof(float));
```

上述语句分配 400 字节的内存。这是因为 float 的大小为 4 字节。

并且，指针 ptr 保存分配内存中第一个字节的地址。

注意：如果无法分配内存，该表达式将产生一个 NULL 指针。

### 5.1.11.2 calloc()

"calloc" 这个名字代表连续分配。

malloc() 函数分配内存并使内存未初始化，而 calloc() 函数分配内存并将所有位初始化为零。

### calloc() 的语法

```c
ptr = (castType*) calloc(n, size);
```

### 示例：

```c
ptr = (float*) calloc(20, sizeof(float));
```

上述语句在内存中为 20 个 float 类型元素分配连续空间。

### 5.1.11.3 realloc()

如果动态分配的内存不足或超过所需，可以使用 realloc() 函数更改先前分配内存的大小。

### realloc() 的语法

```c
ptr = realloc(ptr, x);
```

在这里，ptr 将以新大小 x 重新分配。

### 5.1.11.4 free()

使用 calloc() 或 malloc() 创建的动态分配内存不会自行释放。必须显式使用 free() 来释放空间。

### free() 的语法

```c
free(ptr);
```

此语句释放 ptr 指向的内存中分配的空间。

![](img/0a230e3fcb691813838968ca88d5cd25_235_0.png)

## 示例 21：malloc() 和 free()

```c
//Program to calculate the sum of n numbers entered by the user
#include <stdio.h>
#include <stdlib.h>
int main()
{
    int n, i, *ptr, sum = 0;
    printf("Enter number of elements: ");
    scanf("%d", &n);
    ptr = (int*) malloc(n * sizeof(int));
    if(ptr == NULL) // if memory cannot be allocated
    {
        printf("Error! memory not allocated.");
        exit(0);
    }
    printf("Enter the elements:\n");
    for(i = 0; i < n; i++)
    {
        scanf("%d", ptr + i);
        sum = sum + *(ptr + i);
    }
    printf("Sum of entered elements is = %d\n", sum);
    free(ptr); // deallocating the memory
    return 0;
}
```

## 输出

Enter number of elements: 5
Enter the elements:
1
2
4
5
8
Sum of entered elements is = 20

## 示例 22：calloc() 和 free()

```c
//Program to calculate the sum of n numbers entered by the user
#include <stdio.h>
#include <stdlib.h>
int main()
{
    int n, i, *ptr, sum = 0;
    printf("Enter number of elements: ");
    scanf("%d", &n);
    ptr = (int*) calloc(n, sizeof(int));
    if(ptr == NULL) // if memory cannot be allocated
    {
        printf("Error! memory not allocated.");
        exit(0);
    }
    printf("Enter the elements:\n");
    for(i = 0; i < n; i++)
    {
        scanf("%d", ptr + i);
        sum = sum + *(ptr + i);
    }
    printf("Sum of entered elements is = %d\n", sum);
    free(ptr); // deallocating the memory
    return 0;
}
```

## 输出

Enter number of elements: 5
Enter the elements:
23
45
34
67
21
Sum of entered elements is = 190

## 示例 23：realloc() 和 free()

```c
//Program to allocate and then reallocate the memory
#include <stdio.h>
#include <stdlib.h>
int main()
{
    int *ptr, i, n1, n2;
    printf("Enter size: ");
    scanf("%d", &n1);
    //Allocating the memory
    ptr = (int*) malloc(n1 * sizeof(int));
    printf("Addresses of previously allocated memory:\n");
    for(i = 0; i < n1; i++)
    {
        printf("%p\n",(ptr + i));
    }
    //Enter a new size for reallocaton
    printf("\nEnter the new size: ");
    scanf("%d", &n2);
    // reallocating the memory
    ptr = realloc(ptr, n2 * sizeof(int));
    printf("Addresses of newly allocated memory: \n");
    for(i = 0; i < n2; i++)
    {
        printf("%p\n", (ptr + i));
    }
    free(ptr);
    return 0;
}
```

## 输出

Enter size: 3
Addresses of previously allocated memory:
0x7f80ac4059d0
0x7f80ac4059d4

