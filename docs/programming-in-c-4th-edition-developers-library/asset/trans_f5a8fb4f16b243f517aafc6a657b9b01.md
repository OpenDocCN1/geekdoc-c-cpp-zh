
系统会为您创建文件。在读取模式下，如果文件不存在，将发生错误。

因为程序可以同时打开许多不同的文件，当您想要对文件执行某些 I/O 操作时，需要一种方法在程序中识别特定文件。这是通过文件指针来完成的。

标准库中名为 fopen() 的函数用于在系统上打开文件，并返回一个唯一的文件指针，以便随后识别该文件。该函数接受两个参数：第一个是指定要打开的文件名的字符串；第二个也是字符串，指示文件打开的模式。该函数返回一个文件指针，其他库函数使用它来识别特定文件。

如果出于某些原因无法打开文件，该函数将返回值 NULL，该值定义在头文件 <stdio.h> 中。2 此文件中还定义了名为 FILE 的类型。要在程序中存储 fopen() 函数返回的结果，必须定义类型为“指向 FILE 的指针”的变量。

2. NULL“官方”定义在头文件 <stddef.h> 中；不过，它很可能也在 <stdio.h> 中定义。

如果考虑前面的说明，以下语句

```
#include <stdio.h>

FILE *inputFile;

inputFile = fopen ("data", "r");
```

的效果是以读取模式打开名为 data 的文件。（写入模式由字符串 "w" 指定，追加模式由字符串 "a" 指定。）fopen() 调用返回打开文件的标识符，该标识符赋给 FILE 指针变量 inputFile。随后将此变量与定义的值 NULL 进行测试，如下所示：

```
if ( inputFile == NULL )
    printf ("*** data could not be opened.\n");
else
    // read the data from the file
```

这会告诉您打开是否成功。

您应始终检查 fopen() 调用的结果，以确保其成功。使用 NULL 指针可能会产生不可预测的结果。

通常，在 fopen() 调用中，返回的 FILE 指针变量的赋值与对 NULL 指针的测试会合并为一条语句，如下所示：

```
if ( (inputFile = fopen ("data", "r")) == NULL )
    printf ( "*** data could not be opened.\n" );
```

fopen() 函数还支持另外三种模式，称为更新模式（"r+"、"w+" 和 "a+"）。所有三种更新模式都允许对文件执行读取和写入操作。读取更新（"r+"）以读取和写入模式打开现有文件。写入更新（"w+"）类似于写入模式（如果文件已存在，其内容将被销毁；如果不存在，则会创建它，但同样允许读取和写入。追加更新（"a+"）打开现有文件，如果不存在则创建一个新文件。读取操作可以在文件中的任何位置进行，但写入操作只能将数据添加到末尾。

在 Windows 等区分文本文件和二进制文件的操作系统下，要读取或写入二进制文件，必须在模式字符串末尾添加 b。如果忘记这样做，即使程序仍能运行，也会得到奇怪的结果。这是因为在这些系统中，回车/换行符对在读取或写入文本文件时会转换为回车字符。此外，在输入时，如果文件包含 Ctrl+Z 字符且未以二进制文件打开，则会导致文件结束条件。因此，

```
inputFile = fopen ("data", "rb");
```

以读取模式打开二进制文件 data。

## getc() 和 putc() 函数

getc() 函数使您能够从文件中读取单个字符。该函数的行为与先前描述的 getchar() 函数完全相同。唯一的区别是 getc() 接受一个参数：一个 FILE 指针，用于标识要从中读取字符的文件。因此，如果像先前所示调用 fopen()，随后执行语句

```
c = getc (inputFile);
```

的效果是从文件 data 中读取单个字符。只需对 getc() 函数进行更多调用，即可从文件中读取后续字符。

当到达文件末尾时，getc() 函数返回值 EOF，与 getchar() 函数一样，getc() 返回的值应存储在 int 类型的变量中。

如您所料，putc() 函数相当于 putchar() 函数，只是它接受两个参数而不是一个。putc() 的第一个参数是要写入文件的字符。第二个参数是 FILE 指针。因此，调用

```
putc ('\n', outputFile);
```

将换行符写入由 FILE 指针 outputFile 标识的文件。当然，要使此调用成功，标识的文件必须先以写入或追加模式（或任何更新模式）打开。

## fclose() 函数

可对文件执行的一种必须提及的操作是关闭文件。从某种意义上说，fclose() 函数与 fopen() 函数的作用相反：它告诉系统您不再需要访问该文件。关闭文件后，系统会执行一些必要的清理工作（例如将内存缓冲区中可能保留的所有数据写入文件），然后将特定文件标识符与文件分离。文件关闭后，除非重新打开，否则无法再读取或写入。

完成对文件的操作后，养成关闭文件的好习惯。当程序正常终止时，系统会自动为您关闭任何打开的文件。通常，在完成文件使用后立即关闭它是更好的编程实践。如果程序需要处理大量文件，这会很有帮助，因为程序可以同时保持打开的文件数量存在实际限制。您的系统可能对同时打开的文件数量有各种限制。这可能仅在您的程序中处理多个文件时才成为问题。

顺便说一句，fclose() 函数的参数是要关闭的文件的 FILE 指针。因此，调用

```
fclose (inputFile);
```

关闭与 FILE 指针 inputFile 关联的文件。

有了 fopen()、putc()、getc() 和 fclose() 函数，您现在可以编写一个将一个文件复制到另一个文件的程序了。程序 15.5 提示用户输入要复制的文件名和生成的副本文件名。该程序基于程序 15.4。您可能希望参考该程序进行比较。

假设以下三行文本已预先输入到文件 copym 中：

单击此处查看代码图像

```
This is a test of the file copy program
that we have just developed using the
fopen, fclose, getc, and putc functions.
```

## 程序 15.5 复制文件

单击此处查看代码图像

```
// Program to copy one file to another

#include <stdio.h>

int main (void)
{
    char  inName[64], outName[64];
    FILE  *in, *out;
    int   c;

    // get file names from user

    printf ("Enter name of file to be copied: ");
    scanf ("%63s", inName);
    printf ("Enter name of output file: ");
    scanf ("%63s", outName);

    // open input and output files

    if  ( (in = fopen (inName, "r")) == NULL ) {
        printf ("Can't open %s for reading.\n", inName);
        return 1;
    }

    if  ( (out = fopen (outName, "w")) == NULL ) {
        printf ("Can't open %s for writing.\n", outName);
        return 2;
    }

    // copy in to out

    while  ( (c = getc (in)) != EOF )
        putc (c, out);

    // Close open files

    fclose (in);
    fclose (out);

    printf ("File has been copied.\n");
}
