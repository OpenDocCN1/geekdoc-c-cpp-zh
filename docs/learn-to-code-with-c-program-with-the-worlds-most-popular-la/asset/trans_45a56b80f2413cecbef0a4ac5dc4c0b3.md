

不过，这里有一个问题。如果你已将代码分离到不同的文件中（通常称为 _模块_），那么有些文件会调用其他文件中的函数才能工作。这些文件在链接器处理它们之前不会相互发现；这些文件是单独编译的，如果你在一个编译器不知道的文件中使用函数，编译器会报错。

## [ 保持名称一致 ]

虽然你可以随意命名头文件——名称本身没有任何神奇之处——但最佳实践是为特定 C 文件中的函数提供的头文件命名，使其与 C 文件本身同名，只是扩展名为 .h 而非 .c。这样可以让阅读你代码的人更容易找到定义函数的文件。

我们使用 _头文件_ 来解决这个问题。这些是扩展名为 .h 的文件，用于保存模块中定义的函数声明，以便当其他模块使用它们时，编译器可以获悉它们。我们之前已经多次见过这一点；还记得示例开头的那行 #include <stdio.h> 吗？这正是这个过程；它告诉编译器，系统头文件 stdio.h 中声明的函数在本模块中被使用。

## 将代码拆分到多个文件中

让我们看一个示例来了解其工作原理。创建三个文件，两个扩展名为 .c，一个扩展名为 .h，如下所示：

```
function.c
int add_vals (int a, int b, int c)
{
return a + b + c;
}
```

```
function.h
extern int add_vals (int a, int b, int c);
```

```
main.c
#include <stdio.h>
#include "function.h"
void main (void)
{
printf ("The total is %d\n", add_vals (1, 2, 3));
}
```

将所有三个文件放在同一目录中，并运行 gcc，将两个 .c 文件的名称传给它 - gcc -o myprog main.c function.c。生成的程序将运行 main.c 中的 main 函数，该函数调用 function.c 中的 add_vals 函数。有几点需要注意。首先，在头文件中，我们声明了

![](img/a1a2154f587bd7f1e80b604129fc955b_95_0.png)

函数，并在声明开头使用 extern 关键字。这告诉编译器，该函数位于文件外部，即在另一个 C 文件中。

其次，虽然我们一直使用 <> 符号将名称包围来包含 stdio.h，但我们使用双引号来包含 function.h。<> 符号告诉编译器在存储系统头文件的目录中查找文件；"" 符号表示文件是本地的，并且与你正在构建的 .c 文件位于同一目录中。如果你创建自己的头文件，包含它们时请始终在名称周围使用双引号。

## 预处理器

那么 #include 到底做什么？它是预处理器的一条指令，预处理器是编译的第一阶段；它在将源文件传递给编译器本身之前，会替换源文件中的文本。预处理器通过所谓的指令来控制；这些指令很容易识别，因为它们都以 # 符号开头。

#include 指令指示预处理器用它所包含的文件替换该行。因此，在上面的示例中，.c 文件中的行 #include "function.h" 将被文件 function.h 的内容替换，这意味着传递给编译器的内容看起来像：

```
#include <stdio.h>
extern int add_vals (int a, int b, int c);
void main (void)
{
printf ("The total is %d\n", add_vals (1, 2, 3));
}
```

左图 add_vals 函数从 main 函数中被调用 - 链接器将 main.c 中的调用连接到 function.c 中的函数定义

## [ MAKEFILES ]

你可以想象，如果项目中有几十个或几百个 C 文件，每次调用 gcc 时都输入所有文件名会有点乏味！

大型项目使用名为“make”的工具构建，该工具将构建指令存储在“Makefile”中。Makefile 超出了本书的范围，但网上有大量关于它们的信息。

```
[ DON'T
#INCLUDE
.C FILES ]
```

#include 可用于任何文件；它只是用文件内容替换包含行。偶尔你会看到这种用法被滥用；有些程序员通过直接包含其他 C 文件本身来绕过使用头文件。虽然这样可行，但这是不良实践；不要尝试！

## #define

另一个有用的指令是 #define，可用于定义常量值。请看此示例：

```
#include <stdio.h>
#define PI 3.14159

void main (void) {
float rad = 3;
float circ = rad * 2 * PI;
float area = rad * rad * PI;
printf ("The circumference of a circle radius %f is %f\n", rad, circ);
printf ("The area of a circle radius %f is %f\n", rad, area);
}
```

#define 指令用于设置 pi 的值。需要记住的重要一点是，PI 不是变量；它是将由预处理器替换的文本。#define 行告诉预处理器在将文件传递给编译器之前，遍历文件并将符号 PI 的每个实例替换为数字 3.14159。因此，像 PI = 5; 这样的行会导致错误；编译器将看到无意义的语句 3.14159 = 5；

这有什么用？为什么不直接声明一个名为 PI 的 float 变量并将其设置为 3.14159？浮点变量需要分配内存来存储它；使用 #define 可以节省该内存，如果内存有限，这很有用。

你也可以 #define 函数：

```
#include <stdio.h>
#define ADD(a,b) (a+b)
void main (void) {
printf ("The sum of %d and %d is %d\n", 5, 2, ADD(5,2));
printf ("The sum of %d and %d is %d\n", 3, 7, ADD(3,7));
}
```

同样，这是文本替换；每当代码中出现 ADD(a,b) 时，它都会被 (a+b) 替换，a 和 b 的值被替换为传递给 ADD 的参数。

预处理器还可以使用 #if 指令求值条件：

```
#include <stdio.h>
void main (void)
{
#if 0
printf ( "Some code\n");
#else
printf ( "Some other code\n");
#endif
}
```

在 #if 后跟 0 时，#if 和 #else 之间的代码不会被调用，但 #else 和 #endif 之间的代码会被调用。如果将 #if 后的值改为 1，#if 和 #else 之间的代码会被调用，但 #else 和 #endif 之间的代码不会被调用。在调试时，这是暂时删除或替换一段代码的非常有用的技巧。

![](img/a1a2154f587bd7f1e80b604129fc955b_99_0.png)

如果对文本字符串使用 #define，应将其用双引号括起来，否则替换后的文本将在第一个空格处结束。因此请使用 #define MY_TEXT "This is some replace." 双引号包含在替换中，因此你可以

```
then just call printf(MY_TEXT);
```

左图 #if 最常见的用途是暂时删除代码 - 只需将其包裹在 #if 0 和 #endif 之间即可。#else 是可选的，但有时你希望用不同的代码替换已删除的代码。

## 后续步骤

本书旨在作为初学者的 C 语言编程入门。它并非对 C 的每个细节进行完整描述；那样的书至少会是本书长度的两倍，并且会涵盖大量即使是经验丰富的程序员也不会经常使用的内容。

C 语言的权威参考书是 Kernighan 和 Ritchie 编写的《C 程序设计语言》，现已出第二版。如果你已跟随并理解了这里的所有内容，并想了解 C 语言更高级的方面，它是下一个值得查阅的好地方。

## 必要知识

## [ 第十三章 ] 快速参考

### 控制结构

- 如果
- if (<test>)
- 测试为真时执行的代码
- 如果-否则

```
if (<test>)
<code executed if test is true>
else
<code executed if test is false>
```

### 多重 if-else

```
if (<test1>)
<code executed if test1 is true>
else if (<test2>)
<code executed if test1 is false and test2 is true>
else
<code executed if test1 is false and test2 is false>
```

### Switch

```
switch (<variable>) {
case <testval1> : <code executed if variable is testval1> break;
case <testval2> : <code executed if variable is testval2> break;
default : <code executed if variable is neither testval1 nor testval2>
break;
}
```

### 带贯穿的 Switch

```
switch (<variable>) {
case <testval1> : <code executed if variable is testval1>
case <testval2> : <code executed if variable is either testval1 or testval2>
break;
default : <code executed if variable is neither testval1 nor testval2>
break
;
}
```

在所有循环中，关键字 **break** 可用于退出循环并立即在循环后恢复执行。

在所有循环中，关键字 **continue** 可用于跳过循环体中剩余的代码，并在循环测试的下一次迭代处恢复执行。

### While

```
while (<test>)
```

