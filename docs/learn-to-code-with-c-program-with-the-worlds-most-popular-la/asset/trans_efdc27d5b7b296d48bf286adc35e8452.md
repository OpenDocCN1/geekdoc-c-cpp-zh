

## 基础知识

## [第九章]

## 用户输入

读取并解释用户的输入

stdin 是与终端关联的输入流

![](img/a1a2154f587bd7f1e80b604129fc955b_71_0.png)

### fgets 是从输入流读取文本的库函数

在上一章中，我们探讨了如何将程序输出打印到终端，但为了与用户交互，这需要是一个双向过程。本章探讨了如何读取和解释用户在终端中输入的内容。

我们在之前的章节中多次看到 printf 函数；它是将程序的格式化文本输出写入控制台（即运行程序的命令行）的标准方式。但如果你想从用户那里获取输入呢？我们如何读取用户在控制台中输入的内容？

在上一章中，我们探讨了 sscanf 函数，它从字符串中读取值。有一个名为 scanf 的等效函数，它直接从控制台读取值，如下例所示：

```c
#include <stdio.h>

void main (void) {
char input[256]; int age;

printf ("What is your name, user?\n"); scanf ( "%s" , input);
printf ("Hello, %s. How old are you?\n" , input); scanf ( "%d" , &age);
printf ( "Well, %s, you look young for %d...\n"
, input, age); }
```

scanf 的工作方式与 sscanf 完全相同，但少一个参数，因为它从控制台读取而不是从字符串读取。然而，它并不是获取控制台输入的最佳方式；只有当用户输入你期望的内容时才有效。不幸的是，用户往往有输入你意料之外内容的不良倾向，而 scanf 处理这种情况不佳。例如，在上面的代码中，如果用户在被要求输入姓名时输入了 257 个字符，他们将溢出为输入字符串分配的空间，可能会发生不好的事情...

### [ 标准输入和标准输出 ]

本文讨论 stdin，即“标准输入”流：用户在控制台中输入的内容。你有时可能会看到对 stdout 的引用，它是“标准输出”流——正如你所料，这是打印到控制台的输出，通常通过 printf。

### 更好的方法

更好的方法是将用户输入的每一行读入缓冲区字符串，然后使用 sscanf 从该字符串中读取值。C 库函数 fgets 对此很有用。看看这个例子：

```c
#include <stdio.h>
void main (void) {
char input[256], name[256]; int age;
printf ( "What is your name, user?\n"); fgets (input, 256, stdin);
sscanf (input, " %s", name);
printf ( "Hello, %s. How old are you?\n", name); while (1)
{
fgets (input, 256, stdin);
if (sscanf (input, " %d", &age) == 1) break; printf ("I don't recognise that as an age - try again!\n");
}
printf ( "Well, %s, you look young for %d...\n"
, name, age); }
```

fgets 接受三个参数。第一个是它应存储输入的缓冲区；第二个是它将写入该缓冲区的最大字节数；这有助于防止上述溢出情况。最后，它接受一个告诉它从哪里读取的参数；在此例中，设置为 stdin（标准输入的缩写），告诉它从控制台读取。

因此，每次我们要求用户输入时，都使用 fgets 读取他们输入的最多 256 个字符（直到他们按下回车键），然后使用 sscanf 来解释它。此外，在询问用户年龄时，我们使用 sscanf 返回的值（在上一章中描述过）来检查用户是否输入了你期望的内容，并循环直到他们给出有效答案。你可以使用此方法来解释用户输入的几乎任何内容，并安全处理他们输入意外内容的所有情况！

### 读取参数

将输入传递给程序的另一种方法是在从命令行启动程序时将其作为参数提供。在这一点上，我不得不承认，在过去 8 章中我并不完全诚实……我一直将 main 函数的定义显示为

```c
void main (void)
```

正如你所见，这有效，但它并不严格正确。main 的严格定义如下：

```c
int main (int argc, char *argv[])
```

但说实话：如果我在第一章就向你展示这个，你早就逃之夭夭了，对吧？那么这一切都是什么意思？

首先，我们可以看到 **main** 返回一个整数；这是一些操作系统可用于在 shell 脚本或类似环境中进行处理的成功或失败代码。传统上，如果程序成功，**main** 返回 0，如果失败，它返回非零错误代码。对于独立运行的程序，你真的不需要担心这个！

更有用的是另外两个参数。**argc** 是一个整数，这是启动程序时在命令行上提供的参数的数量。奇怪的是，数量包括程序名称本身，因此此值始终为 1 或更多；如果提供了参数，它将是 2 或更多。

char *argv[]; 现在这很令人困惑，对吧？这实际上是我们已经见过的几个东西的组合。那里有一个 *，所以它是一个指针；类型是 **char**，所以里面有字符，还有方括号，所以它是一个数组……

这实际上是一个指向字符的指针数组；数组的每个元素都是一个字符串，每个字符串都是提供给程序的参数之一。

### [ SCANF ]

与 sscanf 一样，scanf 返回一个整数，指示它成功读取了多少个值，你可以使用它来检查错误。一个问题是，scanf 只从输入缓冲区中删除匹配的值，因此如果 scanf 未能匹配任何内容，用户输入的内容将在下次调用 scanf 时再次读取。使用 fgets 和 sscanf 真的更容易！

### [ 获取正确的数字]

请记住，argv 数组中的第一个项目 argv[0] 是程序本身的名称，而不是第一个参数。实际参数从 argv[1] 开始。

正确，main 函数的 argc 和 argv 参数可用于访问运行程序时在命令行上输入的参数

```c
#include <stdio.h>
int main (int argc, char *argv[]) {
int param = 0;
while (param < argc) {
printf ("Parameter %d is %s\n", param, argv[param]); param++;
}
return 0;
}
```

尝试像以前一样运行它，只需输入其名称。然后尝试在命令行名称后输入其他内容，看看程序打印什么。

![](img/a1a2154f587bd7f1e80b604129fc955b_76_0.png)

这是一个使用程序参数编写的（非常）简单的计算器示例：

```c
#include <stdio.h>

int main (int argc, char *argv[]) {
    int arg1, arg2; if (argc == 4) {
        sscanf (argv[1], "%d", &arg1);
        sscanf (argv[3], "%d", &arg2);
        if (*argv[2] == '+') printf ("%d\n", arg1 + arg2); if (*argv[2] == '-')
        printf ("%d\n", arg1 - arg2); if (*argv[2] == '*') printf ("%d\n", arg1 *
        arg2); if (*argv[2] == '/') printf ("%d\n", arg1 / arg2); }
    return 0;
}
```

请注意，我们使用 *argv[2] 来获取第二个参数的第一个字符。这应该始终是一个单个字符，但由于每个参数都可以是一个字符串，**argv[2]**（不带星号）是指向字符的指针，而不是使用 == 进行比较所需的单个字符。

确保用空格将参数与运算符分开，以便它们被识别为单独的参数；`<progname> 2 + 2` 而不是 `<progname> 2+2`。

![](img/a1a2154f587bd7f1e80b604129fc955b_77_0.png)

### [ 检查返回值]

在 Linux 中，程序的返回值不会显示，而是被存储并可以从命令行读取。如果你在运行程序后立即键入 echo $?，将显示程序返回的值。返回值主要在你从脚本中调用程序时有用。

