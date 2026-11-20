

```
ch = fgetc ( fs );
```
在一对圆括号内，以便先将读取的字符赋值给变量 ch，然后再将其与 EOF 进行比较。

编写 while 循环还有一种方法，如下所示。

```
while ( ! feof ( fs ) )
{
    ch = fgetc ( fs ) ;
    fputc ( ch, ft ) ;
}
```

在这里，feof( ) 是一个宏，如果未到达文件末尾，则返回 0。因此我们使用 ! 运算符将此 0 取反为真值。当到达文件末尾时，feof( ) 返回非零值，! 将其变为 0，由于此时条件求值为假，while 循环随即终止。

请注意，在每种情况下，打开文件的以下三种方法都是相同的，因为在每种情况下，本质上都是将字符串的基地址（指向字符串的指针）传递给 fopen( )。

```
fs = fopen ( "PR1.C", "r" ) ;
fs = fopen ( filename, "r" ) ;
fs = fopen ( argv[ 1 ], "r" ) ;
```

## 检测读/写错误

当我们对文件执行读取或写入操作时，并非每次都能成功。自然必须有一种机制来测试我们的读/写尝试是否成功。

标准库函数 feof( ) 报告文件读/写操作期间可能发生的任何错误。如果读/写成功，则返回 0；如果失败，则返回非零值。下面的程序说明了 feof( ) 的用法。

```
# include <stdio.h>
int main( )
{
    FILE *fp ;
    char ch ;
    fp = fopen ( "TRIAL", "w" ) ;
    while ( ! feof ( fp ) )
    {
        ch = fgetc ( fp ) ;
        if ( ferror() )
        {
            printf ( "Error in reading file\n" ) ;
            break ;
        }
        else
            printf ( "%c", ch ) ;
    }
    fclose ( fp ) ;
    return 0 ;
}
```

在这个程序中，**fgetc( )** 函数显然第一次就会失败，因为文件是以写入方式打开的，而 **fgetc( )** 正试图从文件中读取。一旦发生错误，**ferror( )** 就会返回非零值，并且 **if** 块将被执行。与其使用 **printf( )** 打印错误消息，不如使用标准库函数 **perror( )**，它打印编译器指定的错误消息。因此，在上面的程序中，**perror( )** 函数可以如下所示使用。

```
if ( ferror() )
{
    perror ( "TRIAL" ) ;
    break ;
}
```

请注意，发生错误时，显示的错误消息是：

TRIAL: Permission denied

这意味着我们可以在系统错误消息前加上任意自己选择的消息。在我们的程序中，我们只是用文件名代替了错误消息。

## 标准 I/O 设备

要对文件执行读取或写入操作，需要使用 fopen( ) 函数，它设置一个文件指针来引用该文件。大多数操作系统还为三个标准文件预定义了指针。要访问这些指针，无需使用 fopen( )。这些标准文件指针如图 20.1 所示。

| 标准文件指针 | 说明 |
|---|---|
| stdin | 标准输入设备（键盘） |
| stdout | 标准输出设备（显示器） |
| stderr | 标准错误设备（显示器） |

图 20.1

因此，语句 ch = fgetc ( stdin ) 将从键盘而非文件中读取一个字符。我们可以使用此语句，而无需调用 fopen( ) 或 fclose( ) 函数。

## I/O 重定向

大多数操作系统都包含一个强大的功能，允许程序读取和写入文件，即使该功能未在程序中实现。这是通过称为“重定向”的过程完成的。

通常，C 程序从标准输入设备（假设为键盘）接收输入，并将输出发送到标准输出设备（假设为 VDU）。换句话说，操作系统对输入应来自何处、输出应发往何处做出某些假设。重定向允许我们更改这些假设。

例如，使用重定向，程序通常发送到 VDU 的输出可以发送到磁盘或打印机，而无需在程序中真正为此做准备。这通常比在程序中提供一个单独的函数来写入磁盘或打印机更方便、更灵活。同样，重定向可用于将信息直接从磁盘文件读入程序，而不是从键盘接收输入。

要使用重定向功能，需从命令提示符执行程序，在适当位置插入重定向符号。让我们借助一个程序来理解此过程。

### 重定向输出

让我们看看如何将程序的输出从屏幕重定向到文件。我们先来看下面所示的简单程序。

```
/* File name: util.c */
#include <stdio.h>
int main()
{
    char ch ;
    while (( ch = getc ( stdin ) ) != EOF )
        putc ( ch, stdout ) ;
    return 0 ;
}
```

编译此程序后，我们将得到一个可执行文件 UTIL.EXE。通常，执行此文件时，putc( ) 函数会将我们输入的内容打印到屏幕上，直到我们输入 Ctrl-Z，此时程序将终止，如下面的示例运行所示。Ctrl-Z 字符通常称为文件结束字符。

```
C>UTIL.EXE
perhaps I had a wicked childhood,
perhaps I had a miserable youth,
but somewhere in my wicked miserable past,
there must have been a moment of truth ^Z
C>
```

现在让我们看看以不同方式调用此程序（使用重定向）时会发生什么：

```
C>UTIL.EXE > POEM.TXT
C>
```

这里我们将输出重定向到文件 POEM.TXT。我们能证明输出确实进入了文件 POEM.TXT 吗？可以，通过使用 TYPE 命令，如下所示：

```
C>TYPE POEM.TXT
perhaps I had a wicked childhood,
perhaps I had a miserable youth,
but somewhere in my wicked miserable past,
there must have been a moment of truth
C>
```

重定向运算符 '>' 会将任何原本要发送到屏幕的输出写入运算符后面跟随的文件名所指定的文件中。

请注意，要重定向到文件的数据不需要由用户在键盘上输入；程序本身可以生成它。任何通常发送到屏幕的输出都可以重定向到磁盘文件。例如，考虑下面用于在屏幕上生成 ASCII 表的程序：

```
/* File name: ascii.c*/
#include <stdio.h>
int main()
{
    int ch ;
    for ( ch = 0 ; ch <= 255 ; ch++ )
    printf ( "%d %c\n", ch, ch ) ;
    return 0 ;
}
```

编译此程序，然后在命令提示符下使用重定向运算符执行，

```
C>ASCII.EXE > TABLE.TXT
```

输出将写入文件。每当您想将输出捕获到文件中，而不是在屏幕上显示时，此功能都很有用。

### 重定向输入

我们还可以将输入重定向到程序，使程序从文件而非键盘读取字符。现在让我们看看如何实现这一点。

要重定向输入，我们需要一个包含要显示内容的文件。假设我们使用一个名为 NEWPOEM.TXT 的文件，其中包含以下行：

```
Let's start at the very beginning,
A very good place to start!
```

我们假设使用某个文本编辑器将这些行放入了文件 NEWPOEM.TXT。现在，我们在文件前使用输入重定向运算符 '<'，如下所示。

```
C>UTIL.EXE < NEWPOEM.TXT
Let's start at the very beginning,
A very good place to start!
C>
```

这些行将打印到屏幕上，无需我们做任何额外工作。使用重定向，我们使程序 UTIL.C 执行了 TYPE 命令的工作。

### 同时双向重定向

输入和输出的重定向可以一起使用；程序的输入可以通过重定向来自文件，同时其输出可以重定向到文件。这样的程序称为过滤器。下面的命令演示了此过程：

```
C>UTIL.EXE < NEWPOEM.TXT > POETRY.TXT
```

在这种情况下，我们的程序从文件 NEWPOEM.TXT 接收重定向的输入，而不是将输出发送到屏幕，而是将其重定向到文件 POETRY.TXT。

使用这种多重重定向时，不要尝试将输出发送到正在从中接收输入的同一文件。这是因为输出文件在写入前会被擦除。因此，在我们设法从文件接收输入之前，该文件已被擦除。

重定向可以成为开发实用程序的强大工具，用于检查或修改文件中的数据。因此，重定向用于在程序和文件之间建立关系。另一个操作系统运算符可以用于直接关联两个程序，使一个程序的输出直接输入到另一个程序中，而无需涉及文件。这称为“管道”，使用运算符 '|'（称为 pipe）完成。我们不会深入探讨此主题，但您可以在操作系统帮助中阅读相关内容。

