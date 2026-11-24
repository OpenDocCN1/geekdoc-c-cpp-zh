

```
FILE * fp;
fp = fopen("filename", "wb");
```

要以二进制写入模式打开文件，必须在双引号内写入 wb。因此 fopen 会搜索指定的文件。如果找到文件，则开始写入。显然，之前的内容将会丢失。如果找不到文件，将创建一个新文件。如果无法打开文件进行写入，将返回 NULL。

我们还可以在现有内容之后向文件追加数据。这样一来，就能保留文件的内容。但是，当以追加模式打开文件且文件不存在时，将打开一个新文件。如果文件存在，则从文件的当前末尾开始写入。无论以写入模式还是追加模式完成写入后，对于文本文件，系统会自动在文本末尾添加一个特殊字符。（对于二进制文件，不会追加任何特殊字符。）这可以作为 EOF 读回。通常它是 -1，但取决于具体实现。因此，使用 EOF 检查文本文件末尾更安全。

让我们看一个程序，使用 fprintf 将数字写入二进制文件，然后使用 fscanf 从文件中读取。该程序如示例 E16x1 所示。

```
/* Example E16x1 - writing
digits to a binary file and then reading*/
#include <stdio.h>
int main()
{
 int alpha, i;
 FILE *fp;
 fp=fopen("ss.doc", "wb");
 if(fp==NULL)
 printf("could not open file\n");
 else
 {
 for (i=0; i<=99; i++)
 {
 fprintf(fp, " %d", i);
 fclose(fp);
 /*now read the contents*/
 fp=fopen("ss.doc", "rb");
 for (i=0; i<100; i++)
 {
 fscanf(fp, " %d", &alpha);
 printf(" %d", alpha );
 }
 fclose(fp);
 }
 }
}
```

| 程序结果 |
|---|
| 0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 |
| 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 |
| 46 | 47 | 48 | 49 | 50 | 51 | 52 | 53 | 54 | 55 | 56 | 57 | 58 | 59 | 60 | 61 | 62 | 63 | 64 | 65 | 66 | 67 |
| 68 | 69 | 70 | 71 | 72 | 73 | 74 | 75 | 76 | 77 | 78 | 79 | 80 | 81 | 82 | 83 | 84 | 85 | 86 | 87 | 88 | 89 |
| 90 | 91 | 92 | 93 | 94 | 95 | 96 | 97 | 98 | 99 | | | | | | | | | | | | | |

## 该程序的作用是什么？

- (a) 文件 ss.doc 以二进制写入模式打开。如果文件打开不成功，将显示消息且程序执行将停止。如果成功，程序将进入 else 块。数字 0 到 99 将逐个生成，并使用 fprintf 函数即时写入文件。fprintf 中 %d 前应有空格，如所示，否则程序可能无法工作。

- (b) 使用 fclose 关闭文件。

- (c) 现在以二进制读取模式打开同一文件。

- (d) 接下来，使用 fscanf 逐个扫描文本，并使用简单的 printf 将其写入监视器。scanf 与 fscanf 的区别在于，在格式说明符之前指定文件指针。

- (e) 读取后，关闭文件。

程序的结果从文件 ss.doc 读取并在监视器上打印。

在所有涉及文件的程序中，都应进行类似的检查以确认文件打开是否成功。为了提高可读性，其余程序中已省略此语句。

让我们再看一个示例，使用 for 循环逐个写入整数、追加并读取。请看下面的程序：

```
/* Example E16x2 – writing, then appending
digits to a file and then reading*/
#include <stdio.h>
int main()
{
    int alpha, i;
    FILE *fp;
    fp=fopen("ss.doc", "wb");
    for (i=0; i<20; i++)
        fprintf(fp, "%d ", i);
    fclose(fp);
    fp=fopen("ss.doc", "ab");
    for (i=20; i<100; i++)
        fprintf(fp, "%d ", i);
    fclose(fp);
    /*now read the contents*/
    fp=fopen("ss.doc", "rb");
    for (i=0; i<100; i++)
    {
        fscanf(fp, "%d", &alpha);
        printf("%d", alpha);
    }
    fclose(fp);
}
```

## 程序结果
与示例 E16x1 相同

以写入模式打开二进制文件，并将 0 到 19 的数字写入文件。然后使用 fclose 关闭文件。再次以追加模式打开同一文件，并将 20 到 99 的数字追加到文件中。关闭文件后，以读取模式打开文件。使用 scanf 读取文件内容并将其写入监视器。请记住，在 fprintf 中 %d 前留出空格，否则可能会出现问题。文件再次关闭。我们使用了相同的文件指针，因为任何时候只有一个文件在使用。如果需要同时保持多个文件打开，可能需要多个指针。

## 练习

将示例 E16x1 和 E16x2 中给出的程序重写，以文本模式打开文件。

## 从文件读取字符

在使用格式化 I/O 之后，让我们现在看看非格式化 I/O。如果我们想从文件中读取一个字符，可以使用 getc() 或 fgetc() 函数。如果 alpha 是字符变量的名称，可以写入

```
alpha = fgetc (fp);
```

这意味着读取 fp 指向的字符并将其赋值给 alpha。头文件和函数的摘要见附录 3。我们还可以转到“C”语言系统的帮助屏幕以获取更多详细信息，并搜索任何库函数的帮助。帮助屏幕提供函数的语法，并提供使用该函数或命令的示例。即使读完本书或任何其他关于“C”的书籍，我们也无法使用所有函数。因此，最好的方法是在需要使用其他函数时随时查阅帮助屏幕。

现在 fgetc() 读取 fp 指向的字符。然后递增 fp，使 fp 指向下一个字符。我们可以不断递增 fp，直到到达文件末尾，即数据结束。当以文本模式创建文件时，系统会在文本末尾插入一个特殊字符。因此，在读取文件时，当读取完最后一个字符并到达文件末尾时，文件指针会返回 EOF。以下程序从已创建的文本文件 ss.doc 中逐个字符读取，直到到达 EOF。该程序使用 do...while 语句实现。

```
/* Example E16x3 - reading characters from a file */
#include <stdio.h>
int main()
{
    int alpha;
    FILE *fp;
    fp=fopen("ss.doc", "r");
    do
    {
        alpha=fgetc(fp);
        putchar(alpha);
    } while (alpha!=EOF);
    fclose(fp);
}
```

### 程序结果
由于读取的是文件 ss.doc，如果文件未做更改，输出将与示例 E16x1 相同。如果从二进制文件读取，可能无法识别 EOF。因此，可以设置一个计数器来读取预定义数量的字符，如之前的示例所示。

## 文件复制

文件复制可以通过逐个字符读取并以写入模式或追加模式写入另一个文件来实现。这里建议从一个文件读取并写入两个不同的文件，一个以写入模式，另一个以追加模式。这意味着我们需要以如下方式打开 3 个文件：

- FILE * fp, *fw, *fa;

我们可以像上面那样分配三个文件指针。然后打开三个文件。文件指针可以使用任何名称，文件指针的数量可以与要使用的文件数量相同。程序如下：

```
/*Example E16x4 – reading from file ss.doc,
writing to file ws and appending
to file as, all at a time*/
#include <stdio.h>
int main()
{
 int alpha;
 FILE *fr,*fw, *fa;
 fr=fopen("ss.doc","r");
 fw=fopen("ws.doc","w");
 fa=fopen("as.doc","a");
 do
 {
 alpha=fgetc(fr);
 fputc(alpha, fw);
 fputc(alpha, fa);
 putchar(alpha);
 }while(alpha!=EOF);
 fclose (fr);
 fclose (fw);
 fclose (fa);
}
```

打开三个文件后，alpha 获取字符，该字符使用 fputc 写入两个文件，同时也显示在屏幕上。此过程持续进行，直到从源文件 ss.doc 中向 alpha 接收到 EOF。

