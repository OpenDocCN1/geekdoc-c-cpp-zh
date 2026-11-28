

```
print;
}
```

如果此代码存储在名为 pattern3.pl 的文件中，则在 data2.txt 文件上执行它会产生以下输出：

```
ahoover@video> pattern3.pl < data2.txt
Hello Mr. Turtles, how are you?
Fine! Thank you Mr. Turtle.
How are you Mr. Turtle?
I've seen a lot of Turtles today...
Is it a holifrog day?
ahoover@video>
```

| 符号表示“或”，( ) 符号表示优先级，因此搜索模式为一个空格，后跟 F 或 f，再跟 rog。空格的加入是为了防止在 Frog 或 frog 出现在单词中间时进行替换，例如 holifrog。

可以使用大量符号和运算符来构建复杂的搜索和替换模式。例如，假设已声明以下变量：

```
$a="Hello Mr. Frog, how are you?";
```

以下是一些提供模式快捷方式的符号列表：

- `$a =~ s/r./oo/g;    # Hello Moo Foog, how aoo you?`
- `$a =~ s/r\./Rs\./;  # Hello Mrs. Frog, how are you?`
- `$a =~ s/e\*o/ezo/;  # Hezo Mr. Frog, how are you?`
- `$a =~ s/l/z*/g;     # Hezo Mr. Frog, how are you?`

. 符号匹配除换行符之外的任何字符。语句末尾的 g 字符表示搜索和替换应在变量中所有出现处全局执行；否则，它仅对第一个出现处执行。\ 符号提供转义机制，以便下一个字符被按字面解释。* 符号表示前一个字符应匹配零次或多次。+ 符号表示前一个字符应匹配一次或多次。其他快捷方式包括 \d 表示任何数字字符，\w 表示任何单词字符，以及 \s 表示任何空白字符。模式或模式的部分可以通过各种机制取反，这意味着匹配是所描述内容的相反。模式可以从左到右、从右到左搜索或替换，或在特殊情况下（例如仅从行首开始）进行。

所有这些快捷方式的完整语言超出了本文的范围。重点是了解 Perl 为完成哪些类型的操作提供了良好的编程快捷方式。例如，假设一项任务需要解析 HTML 文件并删除所有标记标签。这些标签由 <> 符号对括起来的文本组成。以下简单程序完成此任务：

```
#!/usr/local/bin/perl
while (<STDIN>) {
    s/<.*>//;
    print;
}
```

编写此程序只需片刻。即使是经验丰富的程序员，使用 C 语言完成相同任务也可能需要几分钟。

### 9.3.5 其他功能

Perl 语言包含此处未讨论的其他功能。Perl 提供哈希，它们类似于数组，但允许索引采用任意值，而不是整数。此工具用于创建数据对列表，例如名和姓、IP 地址和 DNS 名称，或城市和州。Perl 提供一个系统函数调用，其工作方式与同名的 C 函数类似，允许调用其他程序。外部程序可以使用反引号机制运行，类似于 shell 脚本中的做法。Perl 提供引用，它们很像 C 语言中的指针。还有大量此处未讨论的运算符，包括 pop、push、reverse 和 sort，以及用于处理列表变量的其他快捷方式。

对于高级 Perl 编程，模块是一个重要工具。它们很像 C 编程的库，为程序员提供额外的函数集。两个重要示例是公共网关接口 (CGI) 和数据库无关 (DBI) 模块。这些模块通过提供标准函数调用和接口，使编写与 Web 服务器和数据库程序协作的 Perl 程序变得更加容易。

- 6. HTML 代表超文本标记语言，是编写网页的基础语言。

## 9.4 • MATLAB

MATLAB 是一个专为数学工作设计的软件包，例如求解几何、三角函数、线性代数和统计问题。像 shell 一样，它可以交互使用，也可以作为解释器运行脚本程序。它包括绘制二维和三维函数及数据集的功能，使其在数据分析和可视化方面很有用。MATLAB 是商业产品；免费开源的 GNU Octave 程序表现类似，可用于执行本节中的所有示例。还有许多其他类似工具，例如 Mathematica、LabVIEW 和 Maple。这些工具的方法各不相同；例如，Mathematica 侧重于符号数学运算，而 MATLAB 侧重于数值分析。然而，所有这些软件包的功能都有重叠，本节讨论的概念在大多数数学软件包中都是通用的。

图 9.1 显示程序启动时显示的标准 MATLAB 界面。它由三个子窗口组成：命令窗口（右侧）、文件列表（左上角）和命令历史记录（左下角）。MATLAB 也可以不带图形界面启动，如下所示：

```
matlab -nodesktop -nojvm -nosplash
```

在这种情况下，仅显示命令窗口。无论哪种情况，命令窗口都是输入 MATLAB 命令的主窗口。

MATLAB 可以交互使用，很像 shell。例如：

```
>> format compact
>> x=7
x =
7
>> y=x*2
y =
14
>> disp 'Hello from MATLAB'
Hello from MATLAB
>>
```

>> 符号是 MATLAB 命令窗口提示符。在此提示符处键入命令后，结果会立即计算并显示。默认情况下，MATLAB 在大多数输出周围显示空行。命令

![](img/3bfbcfb46d240f555427c57f41220558_346_0.png)

图 9.1 标准 MATLAB 接口。

format compact 抑制空行的显示，从而无需滚动即可查看更多文本。通过在行末包含分号 (;) 可以完全抑制输出的显示。例如：

```
>> x=7;
>> y=-3;
>> z=2*x*y
z =
-21
>>
```

最后一行之后，会显示结果，因为该命令未以分号结尾。

MATLAB 脚本是一系列旨在像程序一样执行的 MATLAB 命令。可以使用任何文本编辑器编写。MATLAB 界面提供了自己的文本编辑器，可从主菜单的 File->New->M-File 访问。按照惯例，MATLAB 脚本使用 .m 文件扩展名存储，有时也称为 M 文件。以下代码将用于演示 MATLAB 脚本的执行：

```
x=41;
y=3.3;
z=x/y;
disp( z );
```

假设此代码存储在名为 intro1.m 的文件中，则可以按以下方式执行：

```
>> run intro1
12.4242
>>
```

也可以直接键入其文件名来运行：

```
>> intro1
12.4242
>>
```

像 shell 一样，MATLAB 会跟踪其当前工作目录。可以使用标准 Unix 命令来打印和更改工作目录。例如：

```
>> cd /users/ahoover
>> pwd
ans =
/users/ahoover
>>
```

本节介绍了 MATLAB 语言的一些基础知识及其在编程中的用途。目标是让读者熟悉节省编程时间的概念，从而了解 MATLAB 脚本适用的工作类型。有许多书籍更全面地教授 MATLAB 或作为参考书。有兴趣的读者可参阅 MATLAB: An Introduction with Applications, 3rd ed., A. Gilat, Wiley, 2008, ISBN 0470108770；或 Mastering MATLAB 7, D. Hanselman 和 B. Littlefield, Prentice Hall, 2004, ISBN 0131430181。

### 9.4.1 输入/输出

MATLAB 的基本 I/O 函数是 disp 和 input。例如：

```
% This is a comment
x=input( 'Enter a number: ' );
y=input( 'Second number: ' );
```

