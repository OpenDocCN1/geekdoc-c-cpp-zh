

## 双引号

尝试执行以下 shell 脚本。此 shell 脚本使用单引号：

```
VAR=ZARA
echo '$VAR owes <$1500.**>; [ as of (`date +%m/%d`) ]'
```

这将产生以下结果：

```
$VAR owes <$1500.**>; [ as of (`date +%m/%d`) ]
```

所以这不是你想要显示的内容。很明显，单引号阻止变量替换。如果你想替换变量值并使转义序列按预期工作，那么你需要将命令放在双引号中，如下所示：

```
VAR=ZARA
echo "$VAR owes <$1500.**>; [ as of (`date +%m/%d`) ]"
```

现在这将产生以下结果：

```
ZARA owes <$1500.**>; [ as of (07/02) ]
```

双引号除以下字符外，会取消所有字符的特殊含义：

- $ 用于参数替换。
- 反引号用于命令替换。
- \$ 用于启用字面量美元符号。
- \" 用于启用字面量双引号。
- \' 用于启用嵌入式双引号。
- \\ 用于启用嵌入式反斜杠。
- 其他所有 \ 字符都是字面量（非特殊）。

单引号内的任何字符都会被引用，就像每个字符前面都有一个反斜杠一样。因此，现在此 echo 命令可以正确显示。

如果要输出的字符串中出现单引号，则不应将整个字符串放在单引号内，而应使用反斜杠 (\) 在其前面，如下所示：

```
echo 'It\'s Shell Programming'
```

## 反引号

将任何 Shell 命令放在反引号之间将执行该命令

### 语法：

以下是将任何 Shell 命令放在反引号之间的简单语法：

### 示例：

```
var=`command`
```

### 示例：

以下将执行 date 命令，并将结果存储在 DATA 变量中。

```
DATE=`date`
```

```
echo "Current Date: $DATE"
```

这将产生以下结果：

```
Current Date: Thu Jul 2 05:28:45 MST 2012
```

## UNIX - SHELL 输入/输出重定向

大多数 Unix 系统命令从终端获取输入，并将生成的输出发送回终端。命令通常从称为标准输入的位置读取输入，默认情况下该位置是你的终端。同样，命令通常将其输出写入标准输出，默认情况下也是你的终端。

### 输出重定向

命令通常用于标准输出的输出可以轻松地重定向到文件。此功能称为输出重定向：

如果将 > file 附加到任何通常将其输出写入标准输出的命令，则该命令的输出将写入文件，而不是写入你的终端：

检查以下 who 命令，它将命令的完整输出重定向到 users 文件中。

```
[amrood]$ who > users
```

请注意，终端上没有输出出现。这是因为输出已从默认标准输出设备（终端）重定向到指定文件。如果你检查 users 文件，则它将包含完整内容：

```
[amrood]$ cat users
oko tty01 Sep 12 07:30
ai tty15 Sep 12 13:32
ruth   tty21  Sep 12 10:10
pat    tty24  Sep 12 13:07
steve  tty25  Sep 12 13:03
[amrood]$
```

如果命令的输出已重定向到文件，而文件已包含一些数据，则这些数据将丢失。请考虑此示例：

```
[amrood]$ echo line 1 > users
[amrood]$ cat users
line 1
[amrood]$
```

你可以使用 >> 运算符将输出追加到现有文件，如下所示：

```
[amrood]$ echo line 2 >> users
[amrood]$ cat users
line 1
line 2
[amrood]$
```

### 输入重定向

正如命令的输出可以重定向到文件一样，命令的输入也可以从文件重定向。由于大于字符 > 用于输出重定向，小于字符 < 用于将输入重定向到命令。

通常从标准输入获取输入的命令可以以这种方式从文件重定向其输入。例如，要统计上面生成的 users 文件中的行数，你可以按如下方式执行命令：

```
[amrood]$ wc -l users
2 users
[amrood]$
```

这里它生成 2 行的输出。你可以通过将 wc 命令的标准输入从 users 文件重定向来统计文件中的行数：

```
[amrood]$ wc < users
2
[amrood]$
```

请注意，wc 命令的两种形式产生的输出有所不同。在第一种情况下，文件名 users 与行计数一起列出；在第二种情况下，则不列出。

在第一种情况下，wc 知道它正在从文件 users 读取输入。在第二种情况下，它只知道它正在从标准输入读取输入，因此不显示文件名。

### 这里文档

这里文档用于将输入重定向到交互式 shell 脚本或程序中。

我们可以在 shell 脚本中运行交互式程序，而无需用户操作，方法是为交互式程序或交互式 shell 脚本提供所需的输入。

这里文档的一般形式为：

```
command << delimiter
document
delimiter
```

在这里，shell 将 << 运算符解释为读取输入的指令，直到找到包含指定分隔符的行。然后，直到包含分隔符的行之前的所有输入行都将馈送到命令的标准输入中。

分隔符告诉 shell 这里文档已完成。如果没有它，shell 将继续无限期读取输入。分隔符必须是一个单词，且不能包含空格或制表符。

以下是 wc -l 命令的输入，用于统计总行数：

```
[amrood]$ wc -l << EOF
This is a simple lookup program
for good (and bad) restaurants
in Cape Town.
EOF
3
[amrood]$
```

你可以使用这里文档在脚本中打印多行，如下所示：

```
#!/bin/sh
cat << EOF
This is a simple lookup program
for good (and bad) restaurants
in Cape Town.
EOF
```

这将产生以下结果：

```
This is a simple lookup program
for good (and bad) restaurants
in Cape Town.
```

以下脚本运行 vi 文本编辑器的会话，并将输入保存到文件 test.txt 中。

```
#!/bin/sh
filename=test.txt
vi $filename <<EndOfCommands
i
This file was created automatically from
a shell script
^[
ZZ
EndOfCommands
```

如果你使用 vim 作为 vi 运行此脚本，则可能会看到类似以下的输出：

```
[amrood]$ sh test.sh
Vim: Warning: Input is not from a terminal
[amrood]$
```

运行脚本后，你应该看到以下内容已添加到文件 test.txt 中：

```
[amrood]$ cat test.txt
This file was created automatically from
a shell script
[amrood]$
```

### 丢弃输出

有时你需要执行命令，但不希望将输出显示到屏幕上。在这种情况下，你可以通过将输出重定向到文件 /dev/null 来丢弃输出：

```
[amrood]$ command > /dev/null
```

这里 command 是你要执行的命令的名称。文件 /dev/null 是一个特殊文件，会自动丢弃其所有输入。

要丢弃命令的输出和错误输出，请使用标准重定向将 STDERR 重定向到 STDOUT：

```
[amrood]$ command > /dev/null 2>&1
```

这里 2 表示 STDERR，1 表示 STDOUT。你可以通过将 STDIN 重定向到 STDERR 来在 STDERR 上显示消息，如下所示：

```
[amrood]$ echo message 1>&2
```

### 重定向命令

以下是可用于重定向的完整命令列表：

| Command | Description |
|---|---|
| pgm > file | pgm 的输出被重定向到文件 |
| pgm < file | 程序 pgm 从文件读取其输入。 |
| pgm >> file | pgm 的输出被追加到文件。 |
| n > file | 描述符 n 的流的输出被重定向到文件。 |
| n >> file | 描述符 n 的流的输出被追加到文件。 |
| n >& m | 将流 n 的输出与流 m 合并。 |
| n <& m | 将流 n 的输入与流 m 合并。 |
| << tag | 标准输入来自此处，直到行首的下一个 tag。 |
| \| | 将一个程序或进程的输出获取并发送到另一个。 |

请注意，文件描述符 0 通常是标准输入 (STDIN)，1 是标准输出 (STDOUT)，2 是标准错误输出 (STDERR)。

