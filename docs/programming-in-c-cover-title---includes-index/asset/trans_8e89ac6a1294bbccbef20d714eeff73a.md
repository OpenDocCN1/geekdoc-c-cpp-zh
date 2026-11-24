

## 程序 10-6 | 将一个文件的内容追加到另一个文件末尾的程序

| 5 | main() | |
|---|---|---|
| 6 | { | |
| 7 | FILE *fp1, *fp2; | 通过实践学习。我仍在学习。 |
| 8 | char ch; | |
| 9 | fp1=fopen("abc.txt","r"); | |
| 10 | fp2=fopen("new.txt","a"); | |
| 11 | if(fp1==NULL || fp2==NULL) | 备注： |
| 12 | { | • 函数 fopen 以读取模式打开数据文件 abc.txt，并以追加模式打开数据文件 new.txt |
| 13 | printf("Problem in reading or writing a file\n"); | • 由于只提到了文件名，因此假设它们位于当前工作目录中 |
| 14 | printf("Unable to continue\n"); | • while 循环读取 fp1 所指向流关联的数据文件（即 abc.txt）的内容，并将其追加到 fp2 所指向流关联的数据文件（即 new.txt） |
| 15 | getch(); | |
| 16 | exit(1); | |
| 17 | } | |
| 18 | else | |
| 19 | { | |
| 20 | while((ch=fgetc(fp1))!=EOF) | |
| 21 | { | |
| 22 | fputc(ch,fp2); | |
| 23 | } | |
| 24 | fcloseall(); | |
| 25 | } | |
| 26 | } | |

## 10.4.5 文件位置指示器

打开文件时，会将一个流与其关联。关联流的文件位置指示器指示流当前在文件中的读取或写入位置。

关于文件位置指示器的重要要点如下：

- 1. 文件位置指示器表示为长整数，用于计算从文件开头开始的字节数。

- 2. 文件位置指示器的初始值取决于打开文件的模式。如果以读取模式或写入模式打开文件，文件位置指示器位于文件开头，值为零。如果以追加模式打开文件，文件位置指示器的初始值由实现定义。

- 3. 对文件关联的流进行的每次成功 I/O 操作都会推进文件中的文件位置指示器。每次读取或写入一个字符时，文件位置指示器都会递增。

- 4. 可以使用函数 ftell 和 fgetpos 确定流的文件位置指示器的当前位置（即值）。

  - a. 函数 ftell：函数 ftell 在头文件 stdio.h 中声明为：

  ```
  long int ftell(FILE *stream);
  ```

  关于函数 ftell 的重要要点如下：

    - i. 对函数 ftell 的成功调用返回参数 stream 所指向流的文件位置指示器的当前值。

    - ii. 失败时，函数 ftell 返回 -1L。

  - b. 函数 fgetpos：函数 fgetpos 在头文件 stdio.h 中声明为：

  ```
  int fgetpos(FILE *stream, fpos_t *pos);
  ```

  关于函数 fgetpos 的重要要点如下：

    - i. 函数 fgetpos 将参数 stream 所指向流的文件位置指示器的当前值存储在参数 pos 所指向的对象中。

    - ii. fpos_t 是在头文件 stdio.h 中定义的 typedef 名称，如下：

    ```
    typedef long fpos_t;
    ```

    - iii. 成功时，函数 fgetpos 返回零。失败时，它返回非零值。

程序 10-7 中的代码片段说明了使用函数 ftell 和 fgetpos 来确定文件位置指示器的值。

| 行 | Prog 10-7.c | abc.txt（程序执行前） |
|---|---|---|
| 1 | // 使用函数 ftell 和 fgetpos 来确定 | 力量就是生命！！ |
| 2 | // 文件位置指示器的当前值 | |
| 3 | `#include<stdio.h>` | cde.txt（程序执行前） |
| 4 | `#include<conio.h>` | 弱点就是死亡 |
| 5 | `#include<stdlib.h>` | |
| 6 | main() | 输出窗口 |
| 7 | { | 最初，指示器位于 0 0 |
| 8 | FILE *fp1, *fp2; | I/O 后，指示器移动到位置 1 18 |
| 9 | char ch; | 最后，指示器位于位置 2 19 |
| 10 | long int loc1, loc2; | cde.txt（程序执行后 |
| 11 | fp1=fopen("abc.txt","r"); | 弱点就是死亡！！ |
| 12 | fp2=fopen("cde.txt","a"); | 备注： |
| 13 | if(fp1==NULL||fp2==NULL) | • 文件 abc.txt 以 |
| 14 | { | 读取模式打开，文件 cde.txt 以 |
| 15 | printf("Unable to read the file\n"); | 追加模式打开 |
| 16 | printf("Unable to continue\n"); | • 文件位置指 |
| 17 | getch(); | 示器的初始值为零 |
| 18 | exit(1); | • 流上的每次成功 |
| 19 | } | 输入输出操作都会推进 |
| 20 | else | 文件位置指示器 |
| 21 | { | • 由于在追加模式下，字 |
| 22 | loc1=ftell(fp1); | 符被添加到文件末尾，在第一次写入操作 |
| 23 | loc2=ftell(fp2); | 后（即第 26 行）文件位置指示器的值将是 |
| 24 | printf("Initially, indicators are located at %d %d\n",loc1,loc2); | 文件中先前存在的字符数加一， |
| 25 | ch=fgetc(fp1); | 即 18 |
| 26 | fputc('t',fp2); | |
| 27 | loc1=ftell(fp1); | |
| 28 | loc2=ftell(fp2); | |
| 29 | printf("After I/O, indicators move to the location %d %d\n",loc1,loc2); | |
| 30 | ch=fgetc(fp1); | |
| 31 | fputc('t',fp2); | |
| 32 | fgetpos(fp1,&loc1); | |
| 33 | fgetpos(fp2,&loc2); | |
| 34 | printf("Finally, indicators are at the location %ld %ld\n",loc1,loc2); | |
| 35 | } | |
| 36 | fcloseall(); | |
| 37 | } | |

## 程序 10-7 | 说明使用函数 ftell 和 fgetpos 的程序

- 5. 对于某些文件（例如磁盘文件），文件位置指示器的位置（即值）也可以更改，以便可以从文件的任何部分读取或写入数据。允许更改文件位置指示器值的文件称为**随机访问文件**。某些文件不允许更改文件位置指示器。此类文件称为**顺序访问文件**（例如打印机）。随机访问文件中的文件位置指示器值可以借助函数 `fseek`、`ftell` 和 `rewind` 来更改。

  - a. 函数 `fseek` 函数 `fseek` 在头文件 `stdio.h` 中声明为：

  ```
  int fseek(FILE *stream, long int offset, int whence);
  ```

  关于函数 `fseek` 的重要要点如下：

    - i. 函数 `fseek` 设置参数 stream 所指向流的文件位置指示器。

    - ii. `whence` 值指示偏移量是相对于文件开头、当前文件位置还是文件末尾。`whence` 的值必须是表 10.2 中列出的符号常量（宏）或其对应值之一。符号常量在头文件 `stdio.h` 中定义。

    | 序号 | whence | 值 | 文件位置 |
    | :--- | :--- | :--- | :--- |
    | 1. | SEEK_SET | 0 | 从文件开头查找 |
    | 2. | SEEK_CUR | 1 | 从当前位置查找 |
    | 3. | SEEK_END | 2 | 从文件末尾查找 |

    - iii. 偏移量是参数 `whence` 指示的文件位置与文件位置指示器新位置之间的字节差。如果 `offset` 的值为负数，则新位置将在 `whence` 位置之前（即向左）。如果为正数，则新位置将在 `whence` 位置之后（即向右），如果为零，则新位置与 `whence` 位置相同。

    - iv. 在将文件指示器位置设置为新位置之前，函数 `fseek` 会刷新（即写入）任何未写入的缓冲数据到文件。刷新后，文件位置指示器将更改为新位置。

    - v. 对函数 `fseek` 的成功调用会清除流的文件结束指示器，并撤销函数 `ungetc` 对流的任何影响。

    - vi. 成功时（即文件位置指示器成功移动）函数 `fseek` 返回零值。失败时，它返回非零值。

888 请参阅第 10.5 节，了解函数 ungetc 的说明。

