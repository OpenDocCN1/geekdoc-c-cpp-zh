
for fig in $(cat my_figs); do ps2pdf ${fig}.eps; done
```

Here cat 是打印文件内容的标准命令。大多数 shell 使用反引号达到相同目的（‘cat my_figs’）；bash 也支持这种语法，以保持向后兼容。

**示例 14.14** Shell 中的花括号引用块

Command lists enclosed in braces are treated by bash as a single unit. They can be used, for example, to redirect the output of a sequence of commands:

```
{ date; ls; } >> file_list
```

与圆括号列表不同，花括号括起来的命令由当前 shell 执行。从编程语言的角度来看，圆括号和花括号的行为与 C 语言中“相反”：圆括号在 bash 中引入嵌套动态作用域，而花括号仅用于分组。特别是，在圆括号命令列表中赋予新值的变量，在列表执行完毕后会恢复到之前的值。

**示例 14.15** 基于模式的列表生成

When not surrounded by white space, braces perform pattern-based list generation, in a manner similar to filename expansion, but without the connection to the file system. For example, echo abc{12,34,56}xyz prints abc12xyz abc34xyz abc56xyz. Also, as we have seen, braces serve to delimit variable names when the opening brace is preceded by a dollar sign.

在示例 14.6 中，我们使用方括号来括起条件表达式。双方括号起到类似的目的，但具有更像 C 语言的表达式语法，且不进行文件名扩展。双圆括号用于括起算术计算，同样采用 C 类语法。

The interpolation of commands in $() or backquotes, patterns in {}, and arithmetic expressions in $(()) are all considered forms of expansion, analogous to filename expansion and variable expansion. The splitting of strings into words is also considered a form of expansion, as is the replacement, in certain contexts, of tilde (~) characters with the name of the user’s home directory. All told, these give us seven different kinds of expansion in bash.

$() 或反引号中的命令插值、{} 中的模式，以及 $(()) 中的算术表达式，都被视为扩展的一种，类似于文件名扩展和变量扩展。将字符串拆分为单词也被视为一种扩展，在某些上下文中，将波浪号（~）字符替换为用户主目录的名称也是如此。总而言之，bash 中共有七种不同的扩展类型。

All of the various bracketing constructs have rules governing which kinds of expansion are performed within. The rules are intended to be as intuitive as possible, but they are not uniform across constructs. Filename expansion, for example, does not occur within [[]]–bracketed conditions. Similarly, a double-quote character may appear inside a double-quoted string if escaped with a backslash, but a single-quote character may not appear inside a single-quoted string.

各种括号结构都有规则，规定在其中执行哪些类型的扩展。这些规则旨在尽可能直观，但在不同结构之间并不统一。例如，文件名扩展不会在 [[]]–括起来的条件中发生。同样，双引号字符可以通过反斜杠转义出现在双引号字符串中，但单引号字符不能出现在单引号字符串中。

## 函数

**示例 14.16** 用户定义的 shell 函数

Users can define functions in bash that then work like built-in commands. Many users, for example, define ll as a shortcut for ls -l, which lists files in the current directory in “long format”:

```
function ll () {
    ls -l "$@"
}
```

用户可以在 bash 中定义函数，然后像内置命令一样工作。例如，许多用户将 ll 定义为 ls -l 的快捷方式，后者以“长格式”列出当前目录中的文件：

Within the function, $1 represents the first parameter, $2 represents the second, and so on. In the definition of ll, $0 represents the entire parameter list. Functions can be arbitrarily complex. In particular, bash supports both local variables and recursion. Shells in the csh family provide a more primitive alias mechanism that works via macro expansion.

在函数中，$1 表示第一个参数，$2 表示第二个参数，依此类推。在 ll 的定义中，$0 表示整个参数列表。函数可以任意复杂。特别是，bash 支持局部变量和递归。csh 家族的 shell 提供了一种更原始的别名机制，通过宏扩展工作。

**示例 14.17** 脚本文件中的 #! 约定

### #! 约定

As noted above, shell commands can be read from a script file. To execute them in the current shell, one uses the “dot” command:

```
. my_script
```

如上所述，shell 命令可以从脚本文件中读取。要在当前 shell 中执行它们，可以使用“点”命令：

where my_script is the name of the file. Many operating systems, including most versions of Unix, allow one to turn a script file into an executable program, so that users can simply type

```
my_script
```

其中 my_script 是文件名。许多操作系统（包括大多数 Unix 版本）允许将脚本文件转换为可执行程序，因此用户只需键入：

Two steps are required. First, the file must be marked executable in the eyes of the operating system. On Unix one types chmod +x my_script. Second, the file must be self-descriptive in a way that allows the operating system to tell which shell (or other interpreter) will understand the contents. Under Unix, the file must begin with the characters #!, followed by the name of the shell. The typical bash script thus begins with

```
#!/bin/bash
```

需要两个步骤。首先，文件必须在操作系统眼中被标记为可执行。在 Unix 上，输入 chmod +x my_script。其次，文件必须以一种方式自我描述，以便操作系统能够判断哪个 shell（或其他解释器）能够理解其内容。在 Unix 下，文件必须以字符 #! 开头，后跟 shell 的名称。因此，典型的 bash 脚本以如下内容开头：

Specifying the full path name is a safety feature: it anticipates the possibility that the user may have a search path for commands on which some other program named bash appears before the shell. (Unfortunately, the requirement for full path names makes #! lines nonportable, since shells and other interpreters may be installed in different places on different machines.)

指定完整路径名是一种安全功能：它预料到用户可能有一个命令搜索路径，其中某个名为 bash 的其他程序出现在 shell 之前。（不幸的是，要求完整路径名使得 #! 行不可移植，因为 shell 和其他解释器可能安装在不同机器的不同位置。）

## 检查你的理解

- 1. 给出“脚本语言”的一个合理的一句话定义。
- 2. 列出脚本语言与传统“系统”语言的主要区别。
- 3. 现代脚本语言源自哪两个主要的祖先集合？
- 4. 什么 IBM 产品通常被认为是第一种通用脚本语言？
- 5. 服务器端 Web 脚本最流行的语言是什么？

- 6. Perl 中的上下文概念与强制转换有何不同？
- 7. 什么是 globbing？什么是通配符？
- 8. Unix 中的管道是什么？什么是重定向？
- 9. 描述提供给每个 Unix 进程的三个标准 I/O 流。
- 10. 解释 #! 约定在 Unix shell 脚本中的意义。

## 设计与实现

## 14.4 魔数

When the Unix kernel is asked to execute a file (via the execve system call), it checks the first few bytes of the file for a “magic number” that indicates the file’s type. Some values correspond to directly executable object file formats. Under Linux, for example, the first four bytes of an object file are 0x7f454c46 (“ELF” in ASCII). Under Mac OS X they are 0xfeedface. If the first two bytes are 0x2321 (#! in ASCII), the kernel assumes that the file is a script, and reads subsequent characters to find the name of the interpreter.

当 Unix 内核被要求执行一个文件（通过 execve 系统调用）时，它会检查文件的前几个字节，查找指示文件类型的“魔数”。某些值对应于可直接执行的目标文件格式。例如，在 Linux 下，目标文件的前四个字节是 0x7f454c46（ASCII 中的“ELF”）。在 Mac OS X 下，它们是 0xfeedface。如果前两个字节是 0x2321（ASCII 中的 #!），内核假设该文件是脚本，并读取后续字符以找到解释器的名称。

The #! convention in Unix is the main reason that most scripting languages use # as the opening comment delimiter. Early versions of sh used the no-op command (:) as a way to introduce comments. Joy’s C shell introduced #, whereupon some versions of sh were modified to launch csh when asked to execute a script that appeared to begin with a C shell launch. This mechanism evolved into the more general mechanism used in many (though not all) variants of Unix today.

Unix 中的 #! 约定是大多数脚本语言使用 # 作为注释开始分隔符的主要原因。早期版本的 sh 使用无操作命令 (:) 来引入注释。Joy 的 C shell 引入了 #，随后一些 sh 版本被修改为，当被要求执行看起来以 C shell 启动开头的脚本时，启动 csh。这种机制演变成了今天许多（但并非所有）Unix 变体中使用的更通用机制。

## 14.2.2 文本处理与报告生成

Shell languages tend to be heavily string-oriented. Commands are strings, parsed into lists of words. Variables are string-valued. Variable expansion mechanisms allow the user to extract prefixes, suffixes, or arbitrary substrings. Concatenation is indicated by simple juxtaposition. There are elaborate quoting conventions. Few more conventional languages have similar support for strings.

Shell 语言倾向于高度面向字符串。命令是字符串，被解析为单词列表。变量是字符串值。变量扩展机制允许用户提取前缀、后缀或任意子字符串。连接通过简单的并置表示。存在复杂的引用约定。很少有更传统的语言对字符串有类似的支持。

At the same time, shell languages are clearly not intended for the sort of text manipulation commonly performed in editors like emacs or vim. Search and substitution, in particular, are missing, and many other tasks that editors accomplish with a single keystroke—insertion, deletion, replacement, bracket matching, forward and backward motion—would be awkward to implement, or simply make no sense, in the context of the shell. For repetitive text manipulation it is natural to want to automate the editing process. Tools to accomplish this task constitute the second principal class of ancestors for modern scripting languages.

与此同时，Shell 语言显然不是为了执行 emacs 或 vim 等编辑器中常见的那种文本操作而设计的。特别是，搜索和替换功能缺失，许多编辑器通过单个按键即可完成的其他任务——插入、删除、替换、括号匹配、前后移动——在 Shell 的上下文中实现起来会很别扭，或者根本没有意义。对于重复的文本操作，自然希望自动化编辑过程。完成此任务的工具构成了现代脚本语言的第二大祖先类别。

```
# label (target for branch):
:
top
/<h[123]>/.*<\/(h[123])>/ {
    h       ;# match whole heading
    s/.*(<\h[123]>).*\s\1/ ;# save copy of pattern space
    s/.*(<\h[123]>).*\s\1/ ;# delete text after closing tag
    p       ;# delete text before opening tag
    g       ;# retrieve saved pattern space
    s/<\h[123]>>// ;# delete opening tag
    s/<\/\h[123]>>// ;# delete closing tag
    b top   ;# branch to top of script
}       ;# match opening tag (only)
/<h[123]>/ {       ;# match opening tag (only)
    h       ;# extend search to next line
    b top   ;# branch to top of script
}       ;# if no match at all, delete
d
```

图 14.1 用于从 HTML 文件中提取标题的 sed 脚本。该脚本假设开始和结束标签匹配正确，且标题不嵌套。

## Sed

**示例 14.18**
使用 sed 提取 HTML 标题

As a simple text processing example, consider the problem of extracting all headers from a web page (an HTML file). These are strings delimited by <h1> ... </h1>, <h2> ... </h2>, and <h3> ... </h3> tags. Accomplishing this task in an editor like emacs, vim, or even Microsoft Word is straightforward but tedious: one must search for an opening tag, delete preceding text, search for a closing tag, remember the current position (as the starting point for the next deletion), and repeat. A program to perform these tasks in sed, the Unix “stream editor,” appears in Figure 14.1. The code consists of a label and three commands, the first two of which are compound. The first compound command prints the first header, if any, found in the portion of the input currently being examined (what sed calls the pattern space). The second compound command appends a new line to the pattern space whenever it already contains a header-opening tag. Both compound commands, and several of the subcommands, use regular expression patterns, delimited by slashes. We will discuss these patterns further in Section 14.4.2. The third command (the lone d) simply deletes the pattern space. Because each compound command ends with a branch back to the top of the script, the second command will execute only if the first does not, and the delete will execute only if neither compound does.

作为一个简单的文本处理示例，考虑从网页（HTML 文件）中提取所有标题的问题。这些是由 <h1> ... </h1>、<h2> ... </h2> 和 <h3> ... </h3> 标签界定的字符串。在 emacs、vim 甚至 Microsoft Word 等编辑器中完成此任务虽然简单但很乏味：必须搜索开始标签、删除前面的文本、搜索结束标签、记住当前位置（作为下一次删除的起点），并重复。图 14.1 中给出了在 sed（Unix“流编辑器”）中执行这些任务的程序。代码由一个标签和三个命令组成，前两个是复合命令。第一个复合命令打印当前正在检查的输入部分（即 sed 所谓的模式空间）中找到的第一个标题（如果有的话）。第二个复合命令在模式空间已包含标题开始标签时，向其追加一行新内容。这两个复合命令以及几个子命令都使用由斜杠界定的正则表达式模式。我们将在 14.4.2 节进一步讨论这些模式。第三个命令（孤零零的 d）只是删除模式空间。因为每个复合命令都以返回脚本顶部的分支结尾，所以第二个命令仅在第一个命令不执行时才会执行，删除操作仅在两个复合命令都不执行时才会执行。

**示例 14.19**
sed 中的单行脚本

The editor heritage of sed is clear in this example. Commands are generally one character long, and there are no variables—no state of any kind beyond the program counter and text that is being edited. These limitations make sed best suited to “one-line programs,” typically entered verbatim from the keyboard with the –e command-line switch. The following, for example, will read from standard input, delete blank lines, and (implicitly) print the nonblank lines to standard output:

sed 的编辑器血统在此示例中很明显。命令通常只有一个字符长，没有变量——除了程序计数器和正在编辑的文本之外，没有任何状态。这些限制使 sed 最适合“单行程序”，通常通过键盘原样输入，并使用 -e 命令行开关。例如，以下命令将从标准输入读取，删除空行，并（隐式地）将非空行打印到标准输出：
