

测试语句：在此表达式中，我们必须将条件置于审查之下。循环体将被执行，如果给定条件为真，则继续执行更新表达式；否则，我们将退出for循环并返回。举例：我等于10；

更新表达式：循环体执行后，此表达式按指定量增加或减少循环变量的值。举例：i++;

## 语法：

```
for (initialization expr; test expr; update expr)
{
    // body of the loop
    // statements we want to execute
}
```

## 示例 1：打印 Hello World

```
// C program to illustrate for loop
#include <stdio.h>

int main()
{
    int i=0;

    for (i = 1; i <= 10; i++)
    {
        printf("Hello World\n");
    }

    return 0;
}
```

## 输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_100_0.png)

## 嵌套for循环

当你在另一个循环中包含一个for循环时，这称为嵌套for循环。每当外层循环执行时，内层循环会完全运行。

## 示例 2：2到100之间的质数

```
#include <stdio.h>
int main () {
/* local variable definition */
int i, j;
for(i = 2; i<100; i++)
{
for(j = 2; j <= (i/j); j++)
if(!(i%j)) break; // if factor found, not prime
if(j > (i/j)) printf("%d is prime\n", i);
}
return 0;
}
```

输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_101_0.png)

## 2. while循环

预测试循环是while循环的另一个名称。使用while循环时，一段代码可以根据某个布尔条件为真或假而多次执行。可以将其视为递归if语句。当循环次数事先未知时，通常会使用while循环。

### while循环有什么讲究？

- while循环会对括号内的testExpression进行求值。
- 如果testExpression变量为真，while循环的主体将执行任何为真的语句。第二次，testExpression会再次接受测试。
- 一旦testExpression被判定为假，过程会重复，直到如此。
- 如果testExpression返回假（结束），则停止。

## 语法：

```
while (testExpression) {
// the body of the loop
}
```

## 示例 3：

```
// Print numbers from 1 to 5
#include <stdio.h>
int main() {
int i = 1;
while (i <= 5) {
printf("%d\n", i);
++i;
}
return 0;
}
```

输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_102_0.png)

## 3. do-while循环

do..while循环与while循环类似，有一个显著例外。do...while循环的主体至少执行一次迭代。测试表达式只能在之后求值。

### 关于do..while循环？

- 循环主体先执行一次。只有之后才会测试testExpression。
- 如果testExpression为真，会对testExpression进行第二次求值，然后循环主体再次运行。
- 这个循环会持续，直到testExpression被判定为假。
- 如果testExpression返回假，循环结束。

## 语法：

```
{
// the body of the loop
}
while (testExpression);
```

## 示例 4：

```
// Program to add numbers until the user enters zero
#include <stdio.h>
int main() {
double number, sum = 0;

// the body of the loop is executed at least once
do {
printf("Enter a number: ");
scanf("%lf", &number);
sum += number;
}
while(number != 0.0);
printf("Sum = %.2lf",sum);

return 0;
}
```

输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_103_0.png)

## 4. 无限循环

当一段代码没有正常的退出机制时，称为无限循环（死循环）。当谓词始终返回真时会发生这种情况。这通常是一个错误。

## 示例 5：

```
// C program to demonstrate infinite loops
// using for and while
// Uncomment the sections to see the output

#include <stdio.h>

int main ()
{
    int i;

    // This is an infinite for loop as the condition
    // expression is blank
    for ( ; ; )
    {
        printf("This loop will run forever.\n");
    }

    // This is an infinite for loop as the condition
    // given in while loop will keep repeating infinitely
    /*
    while (i != 0)
    {
        i-- ;
        printf( "This loop will run forever.\n");
    }
}

/*
// This is an infinite for loop as the condition
// given in while loop is "true"
/*
while (true)
{
    printf( "This loop will run forever.\n");
}
/*
}
```

输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_105_0.png)

## break关键字

当遇到break语句时，循环会立即中断。语法如下：

```
break;
```

## 示例 6：

```
while (testExpression) {
  // codes
  // if (condition to break) {
  //   break;
  // }
  // codes
}

do {
  // codes
  // if (condition to break) {
  //   break;
  // }
  // codes
} while (testExpression);

for (init; testExpression; update) {
  // codes
  // if (condition to break) {
  //   break;
  // }
  // codes
}
```

## continue关键字

使用continue语句时，会跳过循环的当前迭代，转而执行下一次迭代。语法如下：

```
while (testExpression) {
  // codes
  if (testExpression) {
    continue;
  }
  // codes
}

do {
  // codes
  if (testExpression) {
    continue;
  }
  // codes
} while (testExpression);

for (init; testExpression; update) {
  // codes
  if (testExpression) {
    continue;
  }
  // codes
}
```

## 第5章：指针

在C语言中，指针是可变的，并包含另一个变量的地址。该变量可以是整数、字符、数组、过程或任何其他类型的指针。指针的大小由架构决定。但是，在32位架构中，指针的大小为两字节。

请参考以下示例，了解如何定义存储整数地址的指针。

## 示例 1：

```
#include <stdio.h>

int main()
{
    int n = 10;
    int* p = &n; // Variable p of type pointer is pointing to the
    address of the variable n of type integer.
}
```

## 5.1：声明指针

在C语言中，可以使用*运算符（星号符号）来指定指针。此外，它还被称为间接指针，用于解引用指针。

## 示例 2：

```
#include <stdio.h>

int main()
{
    int* a;//pointer to int
    char* c;//pointer to char
}
```

## 指针示例 3：

以下是使用指针显示地址和值的示例。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_108_0.png)

如上所示，指针变量保存了number变量的地址，即0x123。number变量的值为100。但是，指针变量ptr的地址是0x155。你可以使用*（间接运算符）打印指针变量ptr的值。

请参考前面插图中所述的指针示例。

## 示例 4：

```
#include<stdio.h>
int main()
{
    int Var1 = 100;
    int* ptr;
    ptr = &Var1;//stores the address of number variable
    printf("Address of p variable is %x \n", ptr); // p contains the address of the number; therefore printing p gives the address of the number.
    printf("Value of p variable is %d \n", *ptr); // As you know
that * is used to dereference a pointer; therefore, if you print
*p, you will get the value stored at the address contained by
p.
    return 0;
}
```

输出：

Address of p variable is 780ff604
Value of p variable is 100

## 5.2：指向数组的指针

## 示例 5：

```
#include <stdio.h>
int main() {
int x[4];
int i;

for (i = 0; i < 4; ++i) {
    printf("&x[%d] = %p\n", i, &x[i]);
}

printf("Address of array x: %p\n", x);

return 0;
}
```

输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_109_0.png)

## 5.3：指向函数的指针

## 示例 6：

```
#include <stdio.h>
void swap(int* n1, int* n2);

int main()
{
    int num1 = 5, num2 = 10;
    // address of num1 and num2 is passed
    swap(&num1, &num2);
    printf("num1 = %d\n", num1);
    printf("num2 = %d\n", num2);
    return 0;
}

void swap(int* n1, int* n2)
{
    int temp;
    temp = *n1;
    *n1 = *n2;
    *n2 = temp;
}
```

输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_110_0.png)

## 5.3：指向结构体的指针

## 示例 7：

```
#include <stdio.h>
struct person
{
    int age;
    float weight;
};
```

