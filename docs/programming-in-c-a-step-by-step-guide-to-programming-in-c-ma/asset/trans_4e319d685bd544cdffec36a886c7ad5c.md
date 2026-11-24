

```c
printf("\n How many Fibonacci numbers?");
scanf("%d\n", &n);
for(count=1;count<=n;count++)
{
printf("\ni=%d F=%ld", count, fib(count));
}
```

```c
long int fib(int count)
{
/* calculate a Fibonacci number using the formula if i=1, F=0; if i=2, F=1, and F=F1+F2 for i>=3 */
static long int f1=0, f2=1; /* declaration of static variables */ long int f;
if (count==1)
f=0;
else if (count==2)
f=1;
else
f=f1+f2;
f2=f1;

f1=f; /* f1 and f2 retain their values between different calls of the function*/
return f;
}
```

### Self Assessment Questions

- 9. 静态变量和自动变量的作用域相同。(正确/错误)
- 10. ________ 变量在程序的整个生命周期内保留其值。因此，如果函数退出后稍后重新进入，该函数中定义的静态变量将保留其先前的值。
- 11. 默认情况下，静态变量被初始化为 ________。

## 6.6 外部变量

将函数拆分为多个源文件是可能的，以便于维护。当多个源文件合并为一个程序时，编译器必须有一种方法来关联可能用于在多个源文件之间通信的变量。此外，如果变量要用于通信，则必须恰好有一个：你不希望一个源文件中的函数将值存储在名为 externvar 的一个变量中，然后另一个源文件中的另一个函数从另一个名为 externvar 的变量读取。因此，变量应该在一个源文件的一个位置恰好有一个定义实例。如果同一个变量要在其他地方使用（即在其他源文件或文件中），则该变量在其他文件中用外部声明进行声明，这不是定义实例。外部声明告诉编译器，该变量将在当前源文件中使用，但在其他源文件中定义。因此，编译器不会为此变量在当前源文件中分配空间。

要使变量成为在其他地方定义的外部声明，请在其前加上关键字 extern：

```c
extern int j;
```

### 程序 6.4：说明外部变量概念的程序。

将以下程序类型并保存在名为 `externvariables.h` 的源文件中。

```c
int principal=10000;
float rate=5.5;
int time=2;
float interest;
```

将以下程序类型并保存在名为 `demoexternvar.c` 的单独源文件中。

```c
#include<stdio.h>
#include "externvariables.h" /* the source file where the external variables are defined should be included here.*/
main()
{
/* external declarations of the variables which are defined in externvariables.h */
extern int principal;
extern float rate;
extern int time;
extern float interest;
/*compute interest*/
interest= principal*rate*time/100.0;
printf("Interest=%f\n", interest);
}
```

编译 demoexternvar.c 并执行程序。

外部存储类的概念也可以扩展到函数。一个源文件可以访问在任何其他源文件中定义的函数，前提是该源文件被包含在你访问该函数的源文件中。

### 程序 6.5：说明外部函数概念的程序。

将以下程序类型并保存在名为 externfunction.h 的文件中。

```c
void output(void)
{
printf(" Hi, Manipal!\n");
return;
}
```

将以下程序类型并保存在名为 demoexternfun.c 的单独源文件中。

```c
#include<stdio.h>
#include " externfunction.h"
extern void output(void);
main()
{
output();
}
```

编译并执行上述程序并观察结果。但是，在某些 C 编译器中，关键字 extern 是可选的。

### Self Assessment Questions

- 12. 使用外部变量的主要目的是在不同的 __________ 文件中访问同一个变量。
- 13. 编译器不会为在其中访问的外部变量分配内存。(正确/错误)
- 14. 全局变量和外部变量具有相同的作用域。(正确/错误)

### Example 6.1: Here is an example demonstrating almost everything we've seen so far:

```c
int globalvar = 1;
extern int anotherglobalvar;
static int privatevar;
f()
{
int localvar;
int localvar2 = 2;
static int persistentvar;
}
```

这里我们有六个变量，三个在函数外声明，三个在函数 f() 内声明。

**全局变量** 是一个全局变量。我们看到的声明是它的定义实例（它也碰巧包含一个初始值）。**全局变量** 可以在这个源文件的任何地方使用，也可以在其他源文件中使用（只要在那些其他源文件中发出相应的外部声明）。

**另一个全局变量** 是第二个全局变量。它*未*在此定义；它的定义实例（及其初始化）在别处。

**私有变量** 是一个“私有”全局变量。它可以在这个源文件的任何地方使用，但其他源文件中的函数无法访问它，即使它们试图为它发出外部声明。（如果其他源文件试图声明一个名为“私有变量”的全局变量，它们会得到自己的变量；它们不会共享这个。）由于它具有静态生存期且没有显式初始化，privatevar 将被初始化为 0。

localvar 是函数 f() 内的局部变量。它只能在函数 f() 内访问。（如果程序的其他部分声明了一个名为“localvar”的变量，该变量将与我们这里看到的变量不同。）从概念上讲，localvar 每次调用 f() 时都会被“创建”，并在 f() 返回时消失。上次 f() 运行时存储在 localvar 中的任何值都将丢失，下次调用 f() 时将不可用。此外，由于它没有显式初始化器，localvar 的值在每次调用 f() 时通常都是垃圾值。

localvar2 也是局部变量，我们关于 localvar 所说的一切都适用于它，只不过由于其声明包含显式初始化器，它每次调用 f() 时都会被初始化为 2。

最后，persistentvar 同样局限于 f()，但它在 f() 调用之间保持其值。它具有静态生存期但没有显式初始化器，因此其初始值将为 0。

“声明”这一术语是一个一般性术语，涵盖了定义实例和外部声明；定义实例和外部声明是两种不同的声明。此外，任一类型的声明都足以让编译器知道特定变量（或函数）的名称和类型。如果在源文件中有全局变量的定义实例，该源文件的其余部分可以使用该变量而无需发出任何外部声明。只有在未见过定义实例的源文件中，才需要外部声明。

你有时会听到定义实例简称为“定义”，也会听到外部声明简称为“声明”。这些用法略有歧义，因为脱离上下文你无法判断“声明”是泛指声明（可能是定义实例或外部声明），还是特指不是定义实例的外部声明。同样，在 C 中还有其他可以称为“定义”的结构，即预处理器宏、结构体和 typedef 等的定义。

### Program 6.6: Program to illustrate the hiding of variables in blocks

```c
/* hiding.c -- variables in blocks */
#include <stdio.h>
int main()
{
int x = 30;
printf("x in outer block: %d\n", x);
{
int x = 77; /* new x, hides first x */
printf("x in inner block: %d\n", x);
}
printf("x in outer block: %d\n", x);
while (x++ < 33)
{
int x = 100; /* new x, hides first x */
x++;
printf("x in while loop: %d\n", x);
}
return 0;
}
```

## 6.7 Summary

变量是程序内部的通信渠道。存储类指的是变量的持久性及其在程序中的作用域，即变量被识别的程序部分。局部或自动变量的作用域局限于定义它的函数。全局变量在定义它的程序中可能随处可见。静态变量在程序的整个生命周期内保留其值。因此，如果函数退出后稍后重新进入，该函数中定义的静态变量将保留其先前的值。外部变量声明告诉编译器，全局变量将在当前源文件中使用，但在其他源文件中定义。

## 6.8 Terminal Questions

- 1. 列出 C 中可用的一些存储类。
- 2. 头文件的用途是什么？使用头文件是否绝对必要？
- 3. 函数的声明和定义有什么区别？
- 4. 外部声明的意义是什么？
- 5. 你如何证明变量是程序中的通信渠道？

## 6.9 Answers to Self Assessment Questions

- 1. 正确

