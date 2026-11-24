

- 4. 为你的项目选择一个名称，并可选择一个目录来存储你的项目文件。单击 Save。

- 5. 在右上角窗格中，你将看到文件 prog1.m（或你为项目指定的任何名称，后跟 .m）。突出显示该文件。将你的程序键入该窗格下方直接出现的编辑窗口中。

- 6. 通过选择 File，Save 来保存你输入的更改。

- 7. 通过选择 Build，Build and Run，或单击 Build and Go 按钮来构建并运行你的应用程序。

- 8. 如果你遇到任何编译器错误，或者输出不是你预期的那样，对程序进行更改并重复步骤 6 和 7。

## 使用终端

有些人可能希望避免学习 Xcode 来开始使用 Objective-C 编程。如果你习惯使用 UNIX shell 和命令行工具，你可能希望使用 Terminal 应用程序来编辑、编译和运行你的程序。这里我们将探讨如何做到这一点。

第一步是在 Mac 上启动 Terminal 应用程序。Terminal 应用程序位于应用程序文件夹中，存放在 Utilities 下。图 2.9 显示了它的图标。启动 Terminal 应用程序。你将看到一个类似于图 2.10 的窗口。

![](img/baa6a987bf81f56f303131b940ee64a8_26_0.png)

图 2.9 Terminal 程序图标

在每一行的 $（或 s，具体取决于你的 Terminal 应用程序配置）之后输入命令。如果你熟悉使用 UNIX，你会发现这很简单。

首先，你需要将程序 2.1 中的行输入到一个文件中。你可以先创建一个目录来存储你的程序示例。然后你必须运行一个文本编辑器，例如 vi 或 emacs，来输入你的程序：

```
sh-2.05a$ mkdir Progs        Create a directory to store programs in
sh-2.05a$ cd Progs           Change to the new directory
sh-2.05a$ vi prog1.m         Start up a text editor to enter program
..
```

![](img/baa6a987bf81f56f303131b940ee64a8_27_0.png)

图 2.10 Terminal 窗口

> 注意
> 在前面的示例以及本文其余部分中，你（用户）输入的命令以粗体表示。

对于 Objective-C 文件，你可以选择任何想要的名称；只需确保最后两个字符是 .m。这向编译器指示你有一个 Objective-C 程序。

在将程序输入到文件后，你可以使用名为 gcc 的 GNU Objective-C 编译器来编译和链接你的程序。这是 gcc 命令的一般格式：

```
gcc -framework Foundation files -o progname
```

此选项表示使用有关 Foundation 框架的信息：

```
-framework Foundation
```

只需记住在命令行中使用此选项。files 是要编译的文件列表。在我们的示例中，我们只有一个这样的文件，我们将其命名为 prog1.m。progname 是如果程序在没有任何错误的情况下编译，将包含可执行文件的文件的名称。

我们将程序命名为 prog1；那么，以下是编译你的第一个 Objective-C 程序的命令行：

```
$ gcc -framework Foundation prog1.m -o prog1 Compile prog1.m & call it prog1
$
```

如果命令提示符返回且没有任何消息，则表示程序中未发现错误。现在你可以在命令提示符下输入 prog1 来随后执行该程序：

```
$ prog1 Execute prog1
```

## 第 2 章 在 Objective-C 中编程

```
sh: prog1: command not found
$
```

除非你以前使用过 Terminal，否则你可能会得到这个结果。UNIX shell（运行你的程序的应用程序）不知道 `prog1` 位于何处（我们在这里不深入讨论所有细节），因此你有两个选择：一种是在程序名称前加上字符 `./`，以便 shell 知道在当前目录中查找要执行的程序。另一种是将存储程序的目录（或者简单地说是当前目录）添加到 shell 的 `PATH` 变量中。这里我们采用第一种方法：

```
$ ./prog1
2008-06-08 18:40:44.210 prog1[7195:10b] Programming is fun!
$
```

你应该注意，从终端编写和调试 Objective-C 程序是一种有效的方法。然而，这不是一个好的长期策略。如果你想构建 Mac OS X 或 iPhone 应用程序，除了可执行文件之外，还需要将其“打包”到应用程序包中。从 Terminal 应用程序中做到这一点并不容易，这是 Xcode 的专长之一。因此，我建议你开始学习使用 Xcode 来开发你的程序。这样做有一个学习曲线，但最终付出的努力将是非常值得的。

## 你的第一个程序说明

既然你已经熟悉了编译和运行 Objective-C 程序所涉及的步骤，让我们更仔细地看看这个第一个程序。它如下：

```
// First program example

int main (int argc, const char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSLog (@"Programming is fun!");
    [pool drain];

    return 0;
}
```

在 Objective-C 中，小写字母和大写字母是不同的。此外，Objective-C 不在乎你在行上的哪个位置开始输入——你可以在行上的任何位置开始输入你的语句。你可以利用这一点来开发更易于阅读的程序。

程序的第一行介绍了注释的概念：

```
// First program example
```

注释语句用于在程序中记录程序并增强其可读性。注释告诉程序的读者——无论是程序员还是负责维护程序的其他人——程序员在编写特定程序或特定语句序列时心中所想。

你可以用两种方式将注释插入到 Objective-C 程序中。一种是使用两个连续的斜杠字符（//）。编译器会忽略这些斜杠后面的任何字符，直到行尾。

你也可以使用字符 /* 和 * 来启动注释。这标记了注释的开始。这类注释必须终止。要结束注释，你使用字符 * 和 /，同样中间不带任何嵌入空格。开头 /* 和结尾 */ 之间包含的所有字符都被视为注释语句的一部分，并被 Objective-C 编译器忽略。当注释跨越多行代码时，通常使用这种形式的注释，如下所示：

```
/*
 This file implements a class called Fraction, which
 represents fractional numbers. Methods allow manipulation of
 fractions, such as addition, subtraction, etc.

 For more information, consult the document:
 /usr/docs/classes/fractions.pdf
 */
```

你使用哪种注释风格完全取决于你。只需注意，你不能嵌套 /* 风格的注释。

养成在编写或输入程序到计算机时插入注释语句的习惯，有三个很好的理由。第一，在特定程序逻辑仍然记忆犹新时记录程序，远比在程序完成后回头重新思考逻辑要容易得多。第二，在如此早期的阶段向程序中插入注释，你可以在调试阶段受益于注释，此时程序逻辑错误被隔离和调试。注释不仅可以帮助你（和其他人）阅读程序，还可以帮助指出逻辑错误的来源。最后，我还没有发现一个真正喜欢记录程序的程序员。事实上，在调试完程序后，你可能不愿意回头给程序插入注释。在开发程序时插入注释，使这项有时枯燥的任务变得容易处理一些。

程序 2.1 的下一行告诉编译器查找并处理名为 Foundation.h 的文件。

```
#import <Foundation/Foundation.h>
```

这是一个系统文件——也就是说，不是你创建的文件。#import 表示将该文件中的信息导入或包含到程序中，就好像文件的内容在该点被输入到程序中一样。你导入了文件 Foundation.h，因为它包含有关程序后面将使用的其他类和函数的信息。

