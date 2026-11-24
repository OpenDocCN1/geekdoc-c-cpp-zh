

```
printf("%d\n", j);
}
```

### 输出

```
3
2
1
```

## 4.3.3.2 extern 存储类

extern 代表外部存储类。当我们有在两个或多个文件之间共享的全局函数或变量时，使用 extern 存储类。

关键字 extern 用于在另一个文件中声明全局变量或函数，以提供已在原始文件中定义的变量或函数的引用。

使用 extern 关键字定义的变量称为全局变量。这些变量在整个程序中都可访问。请注意，extern 变量不能初始化，因为它已在原始文件中定义。

示例，extern void display();

### 示例 31：演示 extern 存储类

第一个文件：main.c

```
#include <stdio.h>
extern i;
main()
{
printf("value of the external integer is = %d\n", i);
return 0;
}
```

第二个文件：original.c

```
#include <stdio.h>
i=48;
```

### 输出

```
value of the external integer is = 48
```

全局变量在整个文件中都可访问，而静态变量仅可访问代码的特定部分。

![](img/0a230e3fcb691813838968ca88d5cd25_201_0.png)

## 4.3.3.3 static 存储类

静态变量在函数/文件内作为局部静态变量使用。它们也可以用作全局变量。

- 静态局部变量是一个局部变量，它在函数调用或块之间保留并存储其值，并且仅在定义它的函数或块中可见。
- 静态全局变量是仅在其声明的文件中可见的全局变量。

```
Example: static int count = 10;
```

请记住，静态变量的默认初始值为零，并且在其生命周期中仅初始化一次。

### 示例 32：演示 static 存储类

```
#include <stdio.h> /* function declaration */
void next();
static int counter = 7; /* global variable */
int main()
{
while(counter<10)
{
next();
counter++;
}
return 0;
}
void next()
{
static int iteration = 13; /* local static variable */
iteration ++;
printf("iteration=%d and counter = %d\n", iteration, counter);
}
```

### 输出

```
iteration=14 and counter= 7
iteration=15 and counter= 8
iteration=16 and counter= 9
```

## 4.3.3.4 register 存储类

register 存储类用于定义应存储在寄存器而非 RAM 中的局部变量。这意味着变量的最大大小等于寄存器大小（通常为一个字），并且不能对其应用一元 '&' 运算符（因为它没有内存位置）。

```
Example: register int age;
```

register 应仅用于需要快速访问的变量，例如计数器。还应注意，定义 'register' 并不意味着变量将存储在寄存器中。这意味着它可能根据硬件和实现限制存储在寄存器中。

### 示例 33：演示 register 存储类

```
#include <stdio.h>
int main()
{
register int a = 0;
printf("%u",&a); //Trying to access the address of a register variable.
}
```

### 输出

```
sample25.c:5:13: error: address of register variable requested
printf("%u",&a); //Trying to access the address of a register variable.
^~
1 error generated.
```

## 4.3.4 变量的作用域和生命周期

### 作用域

变量可被访问的区域称为变量的作用域。

### 生命周期

变量在内存中存在的时间段称为变量的生命周期。

### 1.1 自动/局部变量的作用域

局部变量只能在声明它的函数中使用。

### 1.2 自动/局部变量的生命周期

局部变量的生命周期始于控制进入声明它的函数，并在控制退出该函数时销毁。

### 2.1 全局变量的作用域

这些变量可以从程序的任何部分全局访问。它们在 main 函数之前声明。

### 2.2 全局变量的生命周期

全局变量在程序运行期间存在于内存中。当程序终止时，这些变量会从内存中销毁。这些变量占用内存的时间比局部变量长。

### 3.1 静态变量的作用域

- a) 静态（局部）：只能在声明它的函数中使用。
- b) 静态（全局）：可以从程序的任何部分全局访问。

### 3.2 静态变量的生命周期

- a) 静态（局部）：在程序运行期间存在于内存中。
- b) 静态（全局）：在程序运行期间存在于内存中。

### 4.1 寄存器变量的作用域

寄存器变量只能在声明它的函数中使用。

### 4.2 寄存器变量的生命周期

寄存器变量的生命周期始于控制进入声明它的函数，并在控制退出该函数时销毁。

## 4.3.5 使用函数的简单程序

### 程序 1：打印从整数 X 到整数 Y 的素数

```
#include <stdio.h>
int primechecker(int n);
int main() {
int n1, n2, i, check;
printf("Enter two positive integers: ");
scanf("%d %d", &n1, &n2);
printf("Prime numbers from %d to %d are: ", n1, n2);
for (i = n1; i<=n2; i++) {
check = primechecker(i);
if (check == 0)
printf("%d ", i);
}
return 0;
}
// user-defined function
int primechecker(int n) {
int j, flag = 0;
for (j = 2; j <= n-1; j++)
{
if (n % j == 0)
{
flag = 1;
break;
}
}
return flag;
}
```

![](img/0a230e3fcb691813838968ca88d5cd25_204_0.png)

### 输出

```
Enter two positive integers: 19 79
Prime numbers from 19 to 79 are: 19 23 29 31 37 41 43 47 53 59 61 67 71 73 79
```

### 程序 2：使用递归计算自然数之和

```
#include <stdio.h>
int summing( int n);
int main()
{
int num;
printf("Enter a positive integer: ");
scanf("%d", &num);
printf("Sum of %d natural numbers is = %d \n",num,summing(num));
return 0;
}
//User-Defined function
int summing( int n)
{
int sum=0;
if (n != 0)
{
sum = n + summing(n - 1);
return sum;
}
else
{
return n;
}
}
```

### 输出

```
Enter a positive integer: 10
Sum of 10 natural numbers is = 55
```

### 程序 3：检查给定整数是否可以表示为两个素数之和

```
#include <stdio.h>
int primechecker(int n);
int main()
{
int input,i,check=0;
printf("Enter a positive integers: ");
scanf("%d",&input);
printf("\n");
for (i = 2; i<=input/2; i++)
{
if (primechecker(i)==0)
{
if (primechecker(input-i)==0)
{
check = 1;
printf("%d Can be expressed as a sum of %d and %d \n",input,i,input-i);
}
}
}
if (check == 0)
{
printf("%d cannot be expressed as the sum of two prime numbers.\n",input);
}
return 0;
}
// user-defined function
int primechecker(int n)
{
int j, flag = 0;
for (j = 2; j <= n/2; j++)
{
if (n % j == 0)
{
flag = 1;
break;
}
}
return flag;
}
```

### 输出

```
Enter a positive integer: 46
46 Can be expressed as a sum of 3 and 43
46 Can be expressed as a sum of 5 and 41
46 Can be expressed as a sum of 17 and 29
46 Can be expressed as a sum of 23 and 23
```

### 程序 4：使用递归反转句子

```
#include <stdio.h>
void reverseSentence();
int main() {
printf("Enter a sentence: ");
reverseSentence();
printf("\n");
return 0;
}
//user defined function
void reverseSentence() {
char c;
scanf("%c", &c);
if (c != '\n') {
reverseSentence();
printf("%c", c);
}
}
```

### 输出

```
Enter a sentence: hai everyone
enoyreve iah
```

### 程序 5：求二次方程 cx² + bx + a = 0 的根

```
#include<stdio.h>
#include<math.h>
float a,b,c,D,r1,r2,rp,ip;
void quadraticsolution(float D,float b,float a);
int main()
{
printf("Enter the variables c, b and a: ");
scanf("%f%f%f",&c,&b,&a);
D = b*b - 4*a*c;
printf("The value of Discriminant is %.2f\n",D);
quadraticsolution(D,b,a);
return 0;
}
//user defined function
void quadraticsolution(float D,float b,float a)
{
if (D>=0)
{
r1=(-b + sqrt(D))/(2 * a);
r2=(-b - sqrt(D))/(2 * a);
```

