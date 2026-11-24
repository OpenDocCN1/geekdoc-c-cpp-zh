

## 练习题

## 概念性问题与解答

### 1. 什么是流？

流是流入或流出程序的一系列连续字节。来自物理设备或磁盘文件的输入和输出均通过流来处理。

Backward Reference: Refer Section 10.3 for a description on streams.

### 2. 什么是标准流？

当程序执行时，已经打开并可供程序使用的流称为标准流。C 语言提供以下五个标准流：

| 标准流 | 描述 | 关联文件 |
|---|---|---|
| stdin | 标准输入 | 键盘 |
| stdout | 标准输出 | 屏幕 |
| stderr | 标准错误 | 屏幕 |
| stdaux | 标准辅助 | COM1: 端口 |
| stdprn | 标准打印机 | LPT1: 端口 |

请注意，流 stdaux 和 stdprn 并不总是被定义，因为 LPT1 和 COM1 在某些操作系统下没有意义。但是，流 stdin、stdout 和 stderr 始终被定义。这些流无需打开或关闭。

### 3. 什么是流重定向？

更改已打开流的源文件或目标文件称为流重定向。流重定向可用于更改附加到标准流 stdin、stdout 或 stderr 的文件。可以使用函数 freopen 重定向流。函数 freopen 在头文件 stdio.h 中声明为：

```
FILE* freopen(const char *filename, const char *mode, FILE* stream);
```

关于函数 freopen 的重要要点如下：

- 1. 函数 freopen 打开由参数 filename 指向的字符串命名的文件，并将参数 stream 指向的流与其关联。参数 mode 的作用与函数 fopen 中相同。
- 2. 如果 filename 是空指针，函数 freopen 尝试将流的模式更改为参数 mode 指定的模式。与流关联的文件保持不变。
- 3. 函数 freopen 首先尝试关闭与流关联的文件。关闭流失败的情况被忽略。流的错误指示标志和文件结束指示标志被清除（即重置）。

### 4. 默认情况下，流 stdout 将字符写入屏幕。我能否让流 stdout 在屏幕以外的位置打印？

是的，可以通过重定向流 stdout 使其在屏幕以外的位置打印。以下代码片段说明了流 stdout 的重定向：

```
#include<stdio.h>
main()
{
freopen("abc.txt","w",stdout);
printf("Where will this gets printed?");
}
```

执行上述代码片段时，字符串“Where will this gets printed?”将被打印到文件 abc.txt 中，而不是打印到屏幕上，因为流 stdout 已被重定向。

### 5. 什么是文件句柄？

流的文件描述符也称为**文件句柄**。它是一个非负整数，可以完全描述流。流的文件句柄（即文件描述符）可以通过使用函数 fileno 来确定。函数 fileno 在头文件 stdio.h 中定义为：

```
int fileno(FILE * stream);
```

关于函数 fileno 的重要要点如下：

- 1. fileno 实际上是在头文件 stdio.h 中定义的宏：#define fileno(f) (((f)->_file)
- 2. 它返回与流关联的整数文件句柄。

以下代码片段说明了使用函数 fileno 检索标准流 stdin 和 stdout 的文件句柄：

```
#include<stdio.h>
#include<io.h>
main()
{
printf("File handle of the standard input stream is %d\n",fileno(stdin));
printf("File handle of the standard output stream is %d\n",fileno(stdout));
}
```

执行上述代码时输出
标准输入流的文件句柄为 0
标准输出流的文件句柄为 1

### 6. 如何恢复被重定向的流？

重定向流并将其恢复应遵循以下步骤：

- 1. 在重定向流之前，使用函数 dup 复制流的文件句柄。函数 dup 在头文件 io.h 中声明为 int dup(int handle)。它以流的句柄作为输入，为其创建一个副本句柄。
- 2. 使用函数 freopen 重定向流。
- 3. 使用重定向后的流，并在使用后使用函数 fclose 将其关闭。
- 4. 使用函数 fdopen 将原始流恢复。函数 fdopen 打开一个已使用函数 dup 复制的流。

```
#include<stdio.h>
#include<io.h>
main()
{
int dup_handle;
dup_handle=dup(fileno(stdout)); //Duplicating the file handle of the stream stdout
printf("Writing to original stdout stream\n");
printf("This will be printed on the screen\n");
freopen("abc.txt","w",stdout); //Redirecting the stream
printf("Writing to the redirected stdout stream\n");
printf("This will be printed in the file\n");
fclose(stdout);
fdopen(dup_handle, "w");    //Restoring the stream
printf("Writing back to the original stdout stream\n");
printf("This will appear again on the screen");
}
```

### 7. 文本流和二进制流有什么区别？

| 文本流 | 二进制流 |
| :--- | :--- |
| 1. 文本流会被解释<br>2. 回车和换行字符组合被转换为换行字符，反之亦然<br>3. 文本流通常用于读写标准文本文件、将输出打印到屏幕或打印机，或从键盘接收输入 | 1. 二进制流不会被解释<br>2. 不会进行字符转换<br>3. 二进制流通常用于读写二进制文件（如图形文件或字处理文件），或读写调制解调器 |

### 8. 我编写了以下语句来打开文件：

```
FILE *fp=fopen("file.dat", "r");
```

上述语句为什么不工作？

上述语句不工作是因为在调用函数 fopen 时，参数 mode 应为字符串而非字符。修正后的语句可以写为：

```
FILE *fp=fopen("file.dat","r");
```

### 9. 我编写了以下语句来打开 c:\tc\bin 目录中存在的文件 file.txt：

```
FILE* fp=fopen("c:\tc\bin\file.txt","r");
```

上述语句为什么不工作？

上述语句不工作是因为作为函数 fopen 参数的字符串字面量中出现的反斜杠字符会启动转义序列，并为其后的参数赋予特殊含义。字符串字面量中存在的字符 '\b'、'\n' 和 '\f' 被视为制表符、退格符和换页符。这些转义序列会操纵文件名。带有此被操纵文件名的文件可能不存在。因此，函数 fopen 失败并返回 NULL 指针。

可以通过以下两种方式之一来纠正上述问题：

- 1. 使用双反斜杠代替单个反斜杠以覆盖转义序列。修正后的文件名可以写为 "c:\\tc\\bin\\file.txt"。
- 2. 在 MS-DOS 中，正斜杠也被接受为目录分隔符。因此，将字符串字面量文件名中的反斜杠替换为正斜杠以消除转义序列。修正后的文件名可以写为 "c:/tc/bin/file.txt"。

### 10. 程序从键盘读取字符直到 EOF。我如何从键盘输入 EOF 以终止输入？

不同的操作系统使用不同的特殊字符来标记文件结束。DOS 和 WINDOWS 使用 Ctrl+Z 字符标记文件结束，而 UNIX 使用 Ctrl+D。因此，要从键盘输入文件结束字符，如果在 DOS 或 WINDOWS 环境下工作，请输入 Ctrl+Z 字符；如果在 UNIX 环境下工作，请输入 Ctrl+D 字符。

