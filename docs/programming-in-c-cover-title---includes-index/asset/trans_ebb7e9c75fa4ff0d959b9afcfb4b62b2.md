

### 17. 我遇到了以下使用对象类宏 PI 的代码片段。当我尝试执行该代码时，它会报错 'Undefined symbol PI'。原因是什么？

```
#define PI 3.141
#ifdef PI
main()
{
 int rad=2;
 printf("Area of circle is %f",PI*rad);
 }
```

该代码片段在编译时会因使用 undef 指令而报错 'Undefined symbol PI'。符号 PI 已被定义为对象类宏，但在使用前已通过 undef 指令取消定义；因此，预处理器无法进行宏替换。这就是编译器显示该错误的原因。

### 18. 什么是标记替换和标记粘贴？

> 向后参考：参阅第 8.3.4.1.3 节和第 8.3.4.1.4 节，了解标记替换和标记粘贴的描述。

### 19. 宏替换是否在字符串字面量常量中进行？

如果与宏同名的名称作为字符串字面量常量的一部分或作为其他名称的一部分出现，则不会进行替换。例如，请考虑以下代码片段：

```
main()
{
 int MAXLINE=25;
 printf("The length of LINE is %d", MAXLINE);
 }
```

上述代码片段执行时输出：The length of LINE is 25。作为字符串字面量一部分或作为名称 MAXLINE 一部分出现的名称 LINE 不会进行替换。

### 20. 源文件包含指令有哪些不同的写法？

> 向后参考：参阅第 8.3.4.2 节以回答此问题。

### 21. ANSI 规范中采用何种方法定位可包含的源文件？

根据 ANSI 规范：

- (1) #include <name-of-file> 在预设的目录列表（包含目录名称可在 IDE 设置中配置）中搜索源文件（文件名位于尖括号内），并将源文件的完整内容原样嵌入自身位置。如果未找到该文件，将显示错误 'Unable to include name-of-file'。
- (2) #include "name-of-file" 首先在当前工作目录中搜索文件。如果不支持此搜索或搜索失败，则该指令将被重新处理，仿佛其读取为 #include <name-of-file>，即将在预设的目录列表中进行搜索。如果搜索仍然失败，将显示错误 'Unable to include name-of-file'。
- (3) #include token-sequence 将根据标记序列处理后匹配的指令形式，如 (1) 或 (2) 所示搜索文件。

### 22. 如果在包含标准头文件时使用双引号而不是尖括号，会有任何区别吗？

如果使用双引号而不是尖括号来包含标准头文件，搜索空间将不必要地增大（除了预设的目录列表外，还会不必要地先在当前工作目录中搜索），包含所需的时间也会更长。

### 23. 在什么情况下应优先使用双引号而非尖括号来包含头文件？在什么情况下使用尖括号有好处？

自创或用户定义的头文件应使用双引号包含，因为使用双引号包含会使文件首先在当前工作目录（用户存放自创头文件的位置）中搜索，然后在预设的目录列表中搜索。如果要包含标准头文件，应使用尖括号，因为标准头文件位于预设的目录列表中，在当前工作目录中搜索它们没有意义。使用双引号包含标准头文件虽然可行，但会花费更多时间。

### 24. 什么是条件编译？

> 向后参考：参阅第 8.3.4.6 节，了解条件编译指令的描述。

### 25. error 指令的作用是什么？

> 向后参考：参阅第 8.3.4.4 节，了解 error 指令的描述。

假设用户想要开发一些特定于某些应用程序（如视频图形适配器 (VGA) 等）的功能。用户编写了以下代码片段：

```
main()
{
#ifdef VGA
#error This code is for Video Graphic Adaptors only
#else
int hresolution=640, resolution=480;
//..code specific to VGA follows
#endif
}
```

该代码在编译时会报错 'fatal error: This code is for Video Graphic Adaptors only'，因为 VGA 未被事先定义。如果使用 define 指令事先定义了 VGA，则该代码将水平和垂直分辨率分别设置为 640 和 480，并处理其他特定于 VGA 的代码语句。

### 26. pragma 指令的作用是什么？

> 向后参考：参阅第 8.3.4.5 节，了解 pragma 指令的描述。另请参阅第 27-30 题及其答案。

### 27. C 语言中默认允许嵌套多行注释吗？如果不允许，如何使用 pragma 指令来允许它们？

不允许，默认情况下不允许嵌套多行注释。使用 #pragma option -C 可以允许嵌套多行注释。

> 向后参考：参阅第 8.3.4.5 节中给出的描述。另请参阅第 1 章第 12 题及其答案。

### 28. 如何使用 pragma 指令来抑制 'function should return a value' 警告？

> 向后参考：参阅第 8.3.4.5 节中给出的描述以回答此问题。

### 29. 默认情况下，程序执行始终以 main 函数开始和结束。我可以让其他函数在 main 函数执行之前或之后执行吗？如果可以，如何实现？

可以，可以使用 #pragma startup 和 #pragma exit 指令在 main 函数执行之前和之后执行函数。

> 向后参考：参阅第 8.3.4.5 节，了解 pragma startup 和 pragma exit 的描述。

### 30. 编译器可以将高级语言程序翻译成等效的低级语言程序，即汇编语言或机器语言程序。到目前为止，编译器一直生成机器级代码。我该如何配置编译器，使其开始生成汇编级代码？

可以使用 Turbo C 3.0 编译器的 -S 选项生成汇编级代码。应注意，此选项不能与 pragma 指令一起使用。它只能从命令行调用。

## 代码片段

确定以下代码片段的输出。假设已包含所需的头文件，并且由于它们而没有原型错误。此外，三字符处理器可用且首先被调用。

### 31. ?=#include<stdio.h>
main()
{
 int arr?{??}??-?2,4,3,4,5??>;
 printf("The first three elements are: %d %d %d",arr[0],arr[1],arr[2]);
}

### 32. %#include<stdio.h>
main()
%
 int arr<=>=<91,2,3,4,5%>;
 printf("The first three elements are: ?n%d %d %d",arr[0],arr[1],arr[2]);
%>

### 33. main()
{
 printf("Trigraph??/sequences??/nin string literal");
}

### 34. main()
{
 printf("Digraph<sequences>");
}

### 35. main()
{
 printf("Will it be replaced??/Yes/No");
}

### 36. main()
{
 printf("Hello
Readers!");
}

### 37. main()
{
 printf("Hello \
Readers!");
}

### 38. main()
{
 printf("Hello ""Readers!");
}

### 39. main()
{
 printf("Hello "" "Readers!");
}

### 40. main()
{
 char *str="Hello";
 printf(str,"Readers!");
}

### 41. #define PI=3.14
main()
{
 int rad=2;
 printf("Circumference of the circle is %f",2*PI*rad);
}

### 42. #define PI 3.14
main()
{
 int rad=2;
 printf("Circumference of the circle is %f",2*PI*rad);
}

### 43. #define PI 3.14;
main()
{
 int rad=2;
 printf("Circumference of the circle is %f",2*PI*rad);
}

### 44. #define int char
main()
{
 int var;
 printf("The size of var is %d",sizeof(var));
}

### 45. #define + -
#define * /*
main()
{
 int a;
 a=2-3*5;
 printf("The value of a is %d",a);
}

### 46. #define clrscr() 200
main()
{
 printf("This will be printed\n");
 clrscr();
 printf("The value is %d",clrscr());
}

### 47. #define SQUARE(x) x*x
main()
{
 printf("The square value of 2 is %d", SQUARE(2));
}

### 48. #define SQUARE (x) x*x
main()
{
 printf("The square value of 2 is %d",SQUARE(2));
}

### 49. #define SQUARE(x) x*x
main()
{
 int a=20,b;
 b=a/SQUARE(2);
 printf("The value of b is %d",b);
}

### 50. #define SQUARE(x) (x*x)
main()
{
 int a=20,b;

