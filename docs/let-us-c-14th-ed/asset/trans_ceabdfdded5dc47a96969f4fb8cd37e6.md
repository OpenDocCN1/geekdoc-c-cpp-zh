

```
ch = fgetc ( fp ) ;
if ( ch == EOF )
    break ;
noc++ ;
if ( ch == ' ' )
    nob++ ;
if ( ch == '\n' )
    nol++ ;
if ( ch == '\t' )
    not++ ;
}
fclose ( fp ) ;
printf ( "Number of characters = %d\n", noc ) ;
printf ( "Number of blanks = %d\n", nob ) ;
printf ( "Number of tabs = %d\n", not ) ;
printf ( "Number of lines = %d\n", nol ) ;
return 0 ;
}
```

以下是示例运行...

```
Number of characters = 125
Number of blanks = 25
Number of tabs = 13
Number of lines = 22
```

上述统计结果适用于我磁盘中的文件“PR1.C”。你可以提供任何其他文件名并获得不同的结果。我相信该程序不言自明。

在这个程序中，我们同样是先以读取方式打开文件，然后逐字符读取。现在让我们尝试一个需要以写入方式打开文件的程序。

## 文件复制程序

我们已经使用过函数 **fgetc()**，它从文件中读取字符。与之对应的是一个名为 **fputc()** 的函数，它将字符写入文件。作为这些字符 I/O 函数的实际用途，我们可以将一个文件的内容复制到另一个文件中，如下面的程序所示。该程序读取一个文件的内容，并将其逐字符复制到另一个文件中。

```
#include <stdio.h>
#include <stdlib.h>
int main()
{
    FILE *fs, *ft;
    char ch;
    fs = fopen ("pr1.c", "r") ;
    if (fs == NULL)
    {
        puts ("Cannot open source file") ;
        exit (1) ;
    }
    ft = fopen ("pr2.c", "w") ;
    if (ft == NULL)
    {
        puts ("Cannot open target file") ;
        fclose (fs) ;
        exit (2) ;
    }
    while (1)
    {
        ch = fgetc (fs) ;
        if (ch == EOF)
            break ;
        else
            fputc (ch, ft) ;
    }
    fclose (fs) ;
    fclose (ft) ;
    return 0 ;
}
```

我希望程序中的大部分内容都能轻松理解，因为之前的章节已经讨论过。新的只有函数 **fputc()**。让我们看看它是如何工作的。

## 向文件写入

fputc() 函数与 putch() 函数类似，两者都输出字符。但是，putch() 函数始终向显示器写入，而 fputc() 向文件写入。哪个文件？由 ft 表示的文件。写入过程将持续，直到源文件中的所有字符都写入目标文件，随后 while 循环终止。

请注意，我们的示例文件复制程序只能复制文本文件。要复制扩展名为 .EXE 或 .JPG 的文件，我们需要以二进制模式打开文件，这一主题将在后续章节中详细讨论。

## 文件打开模式

在我们的第一个文件 I/O 程序中，我们以读取 ("r") 模式打开了文件。但是，"r" 只是我们可以打开文件的几种模式之一。以下是可以打开文件的所有可能模式列表。还提到了 fopen() 在以每种模式打开文件时执行的任务。

- "r" 搜索文件。如果文件成功打开，fopen() 将其加载到内存并设置一个指向文件中第一个字符的指针。如果无法打开文件，fopen() 返回 NULL。

  可能的操作 – 从文件读取。

- "w" 搜索文件。如果文件存在，其内容将被覆盖。如果文件不存在，将创建一个新文件。如果无法打开文件，则返回 NULL。

  可能的操作 – 向文件写入。

- "a" 搜索文件。如果文件成功打开，fopen() 将其加载到内存并设置一个指向文件中最后一个字符的指针。如果文件不存在，将创建一个新文件。如果无法打开文件，则返回 NULL。

  可能的操作 - 在文件末尾添加新内容。

- "r+" 搜索文件。如果成功打开，fopen() 将其加载到内存并设置一个指向文件中第一个字符的指针。如果无法打开文件，则返回 NULL。

  可能的操作 - 读取现有内容，写入新内容，修改文件的现有内容。

- "w+" 搜索文件。如果文件存在，其内容将被覆盖。如果文件不存在，将创建一个新文件。如果无法打开文件，则返回 NULL。

  可能的操作 - 写入新内容，读取它们并修改文件的现有内容。

- "a+" 搜索文件。如果文件成功打开，fopen() 将其加载到内存并设置一个指向文件中第一个字符的指针。如果文件不存在，将创建一个新文件。如果无法打开文件，则返回 NULL。

  可能的操作 - 读取现有内容，将新内容追加到文件末尾。不能修改现有内容。

## 文件中的字符串（行）I/O

对于许多目的，字符 I/O 正好满足需求。但是，在某些情况下，使用读取或写入整个字符串的函数可能更高效。

从文件读取或写入字符串与读取或写入单个字符一样简单。下面是一个使用 fputs() 函数将字符串写入文件的程序。

```
/* Receives strings from keyboard and writes them to file */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
int main( )
{
    FILE *fp ;
    char s[ 80 ] ;

    fp = fopen ( "POEM.TXT", "w" ) ;
    if ( fp == NULL )
    {
        puts ( "Cannot open file" ) ;
        exit ( 1 ) ;
    }
    printf ( "\nEnter a few lines of text:\n" );
    while ( strlen ( gets ( s ) ) > 0 )
    {
        fputs ( s, fp ) ;
        fputs ( "\n", fp ) ;
    }
    fclose ( fp ) ;
    return 0 ;
}
```

以下是该程序的示例运行...

```
Enter a few lines of text:
Shining and bright, they are forever,
so true about diamonds,
more so of memories,
especially yours!
```

请注意，每个字符串都以按下 Enter 键结束。要终止程序的执行，请在行首按下 Enter 键。这将创建一个长度为零的字符串，程序将其识别为关闭文件并退出的信号。

我们设置了一个字符数组来接收字符串，然后 **fputs()** 函数将数组的内容写入磁盘。由于 **fputs()** 不会自动在字符串末尾添加换行符，我们必须显式地这样做，以便更轻松地从文件中读回字符串。

下面是一个从磁盘文件读取字符串的程序。

```
/* Reads strings from the file and displays them on screen */
#include <stdio.h>
#include <stdlib.h>
int main()
{
    FILE *fp ;
    char s[ 80 ] ;
    fp = fopen ( "POEM.TXT", "r" ) ;
    if ( fp == NULL )
    {
        puts ( "Cannot open file" );
        exit( 1 );
    }

    while ( fgets( s, 79, fp ) != NULL )
        printf( "%s", s );

    printf( "\n" );
    fclose( fp );
    return 0 ;
}
```

以下是输出...

```
Shining and bright, they are forever,
so true about diamonds,
more so of memories,
especially yours !
```

fgets() 函数接受三个参数。第一个是存储字符串的地址，第二个字符串的最大长度。该参数防止 fgets() 读取过长的字符串并导致数组溢出。第三个参数，像往常一样，是指向 FILE 结构的指针。从文件读取一行后，字符串 s 将包含行内容，后跟 '\n' 和 '\0'。因此，字符串由 fgets() 终止，我们不需要专门终止它。当文件中的所有行都已读取后，我们尝试再读取一行，在这种情况下 fgets() 返回 NULL。

## 尴尬的换行符

我们之前编写过一个统计文件中字符总数的程序。如果使用该程序统计上述诗歌（存储在文件 "POEM.TXT" 中）的字符数，它将给出 101 个字符的计数。同一文件在目录中查看时，将报告包含 105 个字符。你可以通过在命令窗口（使用 "cmd" 命令调用）中运行 DIR 命令来验证这一点。

这种差异是因为当我们尝试使用 fputs() 将 "\n" 写入文件时，fputs() 会将 \n 转换为 \r\n 组合。这里 \r 代表回车，\n 代表换行。如果使用 fgets() 读回同一行，则会发生逆向转换。因此，当我们写入

