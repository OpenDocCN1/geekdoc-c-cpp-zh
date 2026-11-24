

| 行 | Prog 10-3.c | abc.txt |
|---|---|---|
| 1 | //Read the content of a file | 如果你把废纸篓存档五十年，你就拥有一个公共图书馆 |
| 2 | #include<stdio.h> | 输出窗口 |
| 3 | #include<conio.h> | 如果你把你的废纸篓存档五十年，你就拥有一个公共图书馆 |
| 4 | #include<stdlib.h> | 备注： |
| 5 | main() | • 函数 exit 的原型可在头文件 stdlib.h 中找到 |
| 6 | { FILE *fp; | • 函数 fopen 以读取模式打开数据文件 abc.txt |
| 7 | char ch; | • 由于未提供路径信息且仅给出文件名，因此假设数据文件位于当前工作目录中 |
| 8 | fp=fopen("abc.txt","r"); | • 如果数据文件存在，则成功打开它并将一个流与其关联。该流的指针被赋给变量 fp |
| 9 | if(fp==NULL) | • 如果未找到数据文件，函数 fopen 失败并返回一个 NULL 指针 |
| 10 | { | • 第 10 行的 if 语句检查文件是否成功打开 |
| 11 | printf("Unable to read the file\n"); | • 如果文件成功打开，else 体中的 while 循环将读取并打印所有字符，直到遇到文件结束符（即 EOF 字符） |
| 12 | getch(); | • 需要注意的是，表达式 ch=fgetc(fp) 必须加括号，因为逻辑非运算符（即 !）的优先级高于赋值运算符（即 =） |
| 13 | exit(0); | • 宏 getc 也可以用来替代函数 fgetc |
| 14 | } | • 在第 22 行，函数 fclose 关闭流并将其与文件分离 |
| 15 | else | |
| 16 | { | |
| 17 | while((ch=fgetc(fp))!=EOF) | |
| 18 | { | |
| 19 | printf("%c",ch); | |
| 20 | } | |
| 21 | fclose(fp); | |
| 22 | } | |
| 23 | } | |

程序 10-3 | 读取文件内容并在屏幕上显示的程序

## 10.4.4 字符输出

函数 fputc 和宏 putc 用于向流写入一个字符。函数 fputc 在头文件 stdio.h 中声明如下：

```
int fputc(int c, FILE * stream);
```

关于 fputc 和 putc 的使用要点如下：

- 1. 函数 fputc 将参数 c 指定的字符写入参数 stream 所指向的输出流，位置由该流关联的文件位置指示器指示。
- 2. 文件位置指示器会相应地前移。
- 3. 函数 fputc 首先将字符 c 转换为 unsigned char 类型，并将其写入流 stream。
- 4. 函数 fputc 返回写入的字符。如果发生写入错误，则设置流的错误指示器，并且函数 fputc 返回 EOF。
- 5. 宏 putc 与函数 fputc 类似，只不过它是以宏的形式实现的。宏 putc 在头文件 stdio.h 中定义为：
  `#define putc(c,f) (((f)->_level < 0) ? (unsigned char)(*(f)->_ptr++ = (c)) : putc((c),f))`
- 6. 宏 putchar 用于向流 stdout 输出一个字符。它在头文件 stdio.h 中定义为：
  `#define putchar putc(c), stdout`

程序 10-4 中的代码段演示了如何使用函数 fputc 将字符串写入文件。

| 行 | Prog 10-4.c | 输出窗口 |
|---|---|---|
| 1 | //Write a string to a file | 输入要写入文件的字符串：UNIX 有其弱点，但其文件系统不是其中之一。 |
| 2 | #include<stdio.h> | |
| 3 | #include<conio.h> | |
| 4 | #include<stdlib.h> | |
| 5 | main() | abc.txt (程序执行后) |
| 6 | { | UNIX 有其弱点，但其文件系统不是其中之一。 |
| 7 | FILE *fp; | 备注： |
| 8 | char str[255]; | • 函数 fopen 以写入模式打开数据文件 abc.txt |
| 9 | int i=0; | • 由于未提供路径信息且仅给出文件名，因此假设文件位于当前工作目录中 |
| 10 | fp=fopen("abc.txt","w"); | • 如果数据文件存在，则会覆盖该数据文件。如果不存在，则会创建数据文件。 |
| 11 | if(fp==NULL) | • 在第 23 行，函数 fputc 将字符串 str 中的字符迭代写入 fp 所指向的流中 |
| 12 | { printf("Unable to create the file \n"); | • 请注意，至此为止，字符是写入流而非数据文件 abc.txt 的 |
| 13 | getch(); | • 在第 25 行，函数 fclose 关闭 fp 所指向的流并将其与文件分离。在此分离发生之前，流中可用的字符会被实际写入数据文件 |
| 14 | exit(0); | • 宏 putc 可以用来替代第 23 行中的 fputc |
| 15 | } | • 请注意，无需像在字符串末尾放置空字符（即 '\0'）那样，在文件末尾显式放置 EOF 字符 |
| 16 | else | |
| 17 | { | |
| 18 | printf("Enter the string that you want to write the file\n"); | |
| 19 | gets(str); | |
| 20 | while(str[i]!='\0') | |
| 21 | { | |
| 22 | fputc(str[i++],fp); | |
| 23 | } | |
| 24 | fclose(fp); | |
| 25 | } | |
| 26 | } | |
| 27 | } | |

程序 10-4 | 将字符串写入文件的程序

程序 10-5 中的代码段演示了如何使用函数 fgetc 和 fputc 将一个文件的内容复制到另一个文件。

| 行 | Prog 10-5.c | c:\\abc\\abc.txt (程序执行前) |
|---|---|---|
| 1 | //Copy content of one file to another file | 荒凉是一个文件，忍受黑暗是迎接伟大光明的准备。 |
| 2 | #include<stdio.h> | |
| 3 | #include<conio.h> | |
| 4 | #include<stdlib.h> | |
| 5 | main() | 当前工作目录：c:\\abc\\bin |
| 6 | { | c:\\abc\\new.txt (程序执行后) |
| 7 | FILE *fpt1,*fpt2; | 荒凉是一个文件，忍受黑暗是迎接伟大光明的准备。 |
| 8 | char ch; | |
| 9 | fpt1=fopen("c:\\abc\\abc.txt","r"); | |
| 10 | fpt2=fopen("c:\\new.txt","w"); | |
| 11 | if(fpt1==NULL || fpt2==NULL) | |
| 12 | { | |
| 13 | printf("Problem in reading or writing a file\n\r"); | 备注： |
| 14 | printf("Unable to continue\n\r"); | • 可以通过迭代复制文件中的所有字符，将一个文件的内容复制到另一个文件 |
| 15 | getch(); | • 假设当前工作目录是 c:\\abc\\bin |
| 16 | exit(1); | • 在第 9 行，绝对路径和文件名被传递给函数 fopen。它将以读取模式打开目录（Windows 中的文件夹）c:\\abc 中存在的数据文件 abc.txt，并将一个由 fpt1 指向的流与其关联 |
| 17 | } | • 请注意，在写入路径名时使用双斜杠，因为单斜杠会形成转义序列，例如 \\t 是一个转义序列 |
| 18 | else | • 在第 10 行，相对路径和文件名被传递给函数 fopen。它将在 c:\\abc\\bin 的父目录中查找文件 new.txt，即在 c:\\abc 中 |
| 19 | { | • 如果文件存在，则会覆盖它；否则将创建一个新文件 |
| 20 | while((ch=fgetc(fpt1))!=EOF) | • 第 20 行的 while 循环从 fpt1 所指向的流中读取字符，并将其写入 fpt2 所指向的流。所有字符都会被迭代读取和写入 |
| 21 | { | • 函数 fcloseall 关闭所有打开的流。在关闭流之前，它们会被刷新。因此，执行此函数实际上会将 fpt2 中可用的字符写入文件 new.txt |
| 22 | fputc(ch,fpt2); | |
| 23 | } | |
| 24 | fcloseall(); | |
| 25 | } | |
| 26 | } | |

程序 10-5 | 复制一个文件内容到另一个文件的程序

程序 10-6 中的代码段将一个文件的内容追加到另一个文件的末尾。

| 行 | Prog 10-6.c | abc.txt (程序执行前) |
|---|---|---|
| 1 | //Copy content of one file at the end of another file | 我仍在学习。 |
| 2 | #include<stdio.h> | |
| 3 | #include<conio.h> | new.txt (程序执行前) |
| 4 | #include<stdlib.h> | 我们通过实践学习。 |

