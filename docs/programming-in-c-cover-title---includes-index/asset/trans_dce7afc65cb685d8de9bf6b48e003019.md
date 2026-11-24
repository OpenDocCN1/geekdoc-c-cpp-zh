
程序 10-8 中的代码片段说明了在更新流上使用函数 fseek。

| 行 | Prog 10-8.c | abc.txt（程序执行前） |
| :--- | :--- | :--- |
| 1 | //Use of the function fseek on an update stream | 我将在上午 10:00 提交议会选举提名文件。 |
| 2 | #include<stdio.h> | |
| 3 | #include<conio.h> | |
| 4 | #include<stdlib.h> | |
| 5 | main() | |
| 6 | { | 输出窗口<br>我将在上午 10:00 提交议会选举提名文件。<br>abc.txt（程序执行后）<br>我将在上午 10:00 提交议会选举提名文件。 |
| 7 | { | 备注： |
| 8 | FILE *fp; | • 文件 abc.txt 以 "r+" 模式打开，即更新模式 |
| 9 | char ch; | • 指针 fp 所指向的流在 C 程序中显示的内容将为 |
| 10 | fp=fopen("abc.txt","r+"); | |
| 11 | if(fp==NULL) | |
| 12 | { | |
| 13 | printf("Unable to open the file\n"); | |
| 14 | printf("Unable to continue\n"); | |
| 15 | getch(); | |
| 16 | exit(); | |
| 17 | } | |
| 18 | else | |
| 19 | { | |
| 20 | fseek(fp, -10L, SEEK_END); | |
| 21 | fputc('T', fp); | |
| 22 | fseek(fp, 0L, SEEK_SET); | |
| 23 | while((ch=fgetc(fp))!=EOF) | |
| 24 | putchar(ch); | |
| 25 | } | |
| 26 | fclose(fp); | |
| | } | |

程序 10-8 | 说明函数 fseek 用法的程序

### b. 函数 fsetpos

函数 fsetpos 在头文件 stdio.h 中声明如下：

```
int fsetpos(FILE *stream, fpos_t *pos);
```

关于函数 fsetpos 的重要要点如下：

- i. 函数 fsetpos 根据参数 pos 所指向对象的值，设置参数 stream 所指向流的文件位置指示器。
- ii. 对函数 fsetpos 的成功调用会清除流的文件结束指示器，并撤销函数 ungetc 对流的任何影响。
- iii. 成功时（即文件位置指示器成功移动），函数 fsetpos 返回零值。失败时，返回非零值。

程序 10-9 中的代码片段说明了在更新流上使用函数 fsetpos。

| 行 | Prog 10-9.c | abc.txt（程序执行前） | 备注 |
| :--- | :--- | :--- | :--- |
| 1 | //Use of the function fsetpos on an update stream | 携带文件编号 18 | |
| 2 | #include<stdio.h> | 输出窗口 | |
| 3 | #include<conio.h> | 携带文件编号 25 | |
| 4 | #include<stdlib.h> | | |
| 5 | main() | abc.txt（程序执行后） | |
| 6 | { | 携带文件编号 25 | |
| 7 | FILE *fp; | | |
| 8 | char ch; | | |
| 9 | fpos_t location; | | |
| 10 | fp=fopen("abc.txt","r+"); | | 文件 abc.txt 以 "r+" 模式打开，即更新模式。指针 fp 所指向流的文件位置指示器的初始值将为零。 |
| 11 | if(fp==NULL) | | |
| 12 | { | | |
| 13 | printf("Unable to open the file\n"); | | |
| 14 | printf("Unable to continue\n"); | | |
| 15 | getch(); | | |
| 16 | exit(1); | | |
| 17 | } | | |
| 18 | else | | |
| 19 | { | | |
| 20 | fsetpos(fp,location); | | 第 20 行的函数 fsetpos 将指针 fp 所指向流的文件位置指示器的当前值存储在其第二个参数所指向的对象中（即对象 location）。因此，执行第 20 行的语句后，location 的值将为 0。 |
| 21 | location=18; | | 第 21 行的表达式操作对象 location 的值并将其设为 18。 |
| 22 | fsetpos(fp,location); | | 第 22 行的函数 fsetpos 根据其第二个参数所指向对象的值，设置指针 fp 所指向流的文件位置指示器的位置（即起始位置后的第 18 个字符）。 |
| 23 | fputs("25",fp); | | 函数 fputs 在指针 fp 所指向流的文件位置指示器所指示的位置写入字符串 "25"。因此，字符串 "25" 覆盖了字符串 "18"。到目前为止，"25" 已写入指针 fp 所指向的流，而未物理写入文件 abc.txt。 |
| 24 | location=0; | | |
| 25 | fsetpos(fp,location); | | 第 25 行对函数 fsetpos 的调用会刷新流的内容，并将文件位置指示器设置到文件开头。 |
| 26 | while((ch=getc(fp))!=EOF) | | while 循环打印文件的内容。 |
| 27 | putchar(ch); | | |
| 28 | } | | |
| 29 | fclose(fp); | | |
| 30 | } | | |

程序 10-9 | 说明函数 fsetpos 用法的程序

### c. **函数 rewind**

函数 rewind 在头文件 stdio.h 中声明如下：

```
void rewind(FILE *stream);
```

关于函数 rewind 的重要要点如下：

- i. 函数 rewind 将流 stream 的文件位置指示器设置到文件开头。
- ii. 它等同于 (void) fseek(stream, 0L, SEEK_SET)；不同之处在于，流的错误指示器也会被清除。
- iii. 函数 rewind 不返回任何值。

## 10.4.6 文件结束和错误

就像字符串由空字符（即 ‘\0’）终止，行由换行字符（即 ‘\n’）终止一样，文件由一种称为 **文件结束字符** 的特殊字符终止。

不同的操作系统使用不同的特殊字符来标记文件的结束。例如，DOS 和 WINDOWS 使用 Ctrl+Z 字符来标记文件结束，而 UNIX 操作系统使用 Ctrl+D 字符。

C 提供了多个库函数（如 fgetc 等）用于从文件读取字符。在读取过程中，当这些函数遇到文件结束时，它们返回 **EOF** 字符，与操作系统用于标记文件结束的字符无关。EOF 通常称为 **文件结束字符**，是头文件 stdio.h 中定义的一个宏。关于 EOF 的重要要点如下：

- 1. EOF 是一个文件结束指示器。它表示已到达文件结束，无法再从与文件关联的流中读取更多数据。它是头文件 stdio.h 中定义的一个宏（符号常量）：
   #define EOF (-1)
- 2. EOF 的实际值是一个系统相关的负数，但 EOF 最常见的选择是 -1。可以保证 EOF 值与任何有效字符代码都不相等，因为有效字符的 ASCII 值范围是 0 到 255。
- 3. 文件访问和 I/O 函数在执行操作时遇到错误时，也会返回 EOF 字符。

### 如果 EOF 同时用于指示文件结束和错误，如何确定是到达了文件结束还是发生了错误？

C 语言通过提供函数 feof 和 ferror 来回答这个问题。可以使用函数 feof 和 ferror 来区分是遇到了文件结束还是发生了错误：

- 1. **函数 feof**：函数 feof 在头文件 stdio.h 中声明如下：

```
int feof(FILE *stream);
```

关于函数 feof 的重要要点如下：

- a. 函数 feof 测试指针 stream 所指向流的文件结束指示器标志。
