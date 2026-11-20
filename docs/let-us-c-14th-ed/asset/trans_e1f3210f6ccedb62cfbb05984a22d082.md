

诗的第一行和一个 "\n" 使用两次 fputs( ) 调用，写入文件的内容是

Shining and bright, they are forever,\r\n

当使用 fgets( ) 将同一行读回数组 s[ ] 时，数组包含

Shining and bright, they are forever,\r\n\0

因此，写入时 \n 到 \r\n 的转换以及读取时 \r\n 到 \n 的转换是标准库函数的特性，而非操作系统的特性。因此操作系统将 \r 和 \n 视为独立字符。在我们的诗中有四行，因此存在四个字符的差异（105 - 101）。

## 文件中的记录 I/O

到目前为止，我们只处理过字符和字符串的读写。如果我们想要从文件中读取或写入数字怎么办？此外，如果我们希望读写字符、字符串和数字的组合怎么办？为此，我们首先需要将这些不同类型的数据组织在一个结构体中，然后使用 fprintf( ) 和 fscanf( ) 库函数从文件读写数据。下面的程序说明了使用结构体编写员工记录的方法：

```
/* Writes records to a file using structure */
#include <stdio.h>
#include <conio.h>
int main( )
{
    FILE *fp ;
    char another = 'Y' ;
    struct emp
    {
        char name[ 40 ] ;
        int age ;
        float bs ;
    };
    struct emp e ;
    fp = fopen ( "EMPLOYEE.DAT", "w" ) ;
    if ( fp == NULL )
    {
        puts ( "Cannot open file" ) ;
        exit ( 1 ) ;
    }

    while ( another == 'Y' )
    {
        printf ( "\nEnter name, age and basic salary : " ) ;
        scanf ( " %s %d %f", e.name, &e.age, &e.bs ) ;
        fprintf ( fp, "%s %d %f\n", e.name, e.age, e.bs ) ;

        printf ( "Add another record (Y/N) " ) ;
        fflush ( stdin ) ;
        another = getche() ;
    }

    fclose ( fp ) ;
    return 0 ;
}
```

以下是程序的输出...

```
Enter name, age and basic salary: Sunil 34 1250.50
Add another record (Y/N) Y
Enter name, age and basic salary: Sameer 21 1300.50
Add another record (Y/N) Y
Enter name, age and basic salary: Rahul 34 1400.55
Add another record (Y/N) N
```

在这个程序中，我们只是使用 scanf( ) 将数据读入结构体变量，然后使用 fprintf( ) 将其写入磁盘文件。用户可以输入任意多条记录。当用户对问题“添加另一条记录 (Y/N)”输入 'N' 时，过程结束。

这个程序的关键是 fprintf( ) 函数，它将结构体变量中的值写入文件。该函数与 printf( ) 类似，只是第一个参数包含一个 FILE 指针。与 printf( ) 一样，我们可以使用 fprintf( ) 以多种方式格式化数据。事实上，printf( ) 函数的所有格式约定也都适用于 fprintf( )。

你可能在想我们为什么使用 fflush() 函数。原因是为了消除 scanf() 的一个特性。在为一名员工输入数据后，我们会按下回车键。scanf() 的作用是将姓名、年龄和薪水分配给相应的变量，并将回车键留在键盘缓冲区中未读取。所以，当需要为问题“另一名员工 (Y/N)”输入 Y 或 N 时，getch() 会从缓冲区读取回车键，以为用户输入了回车键。为了避免这个问题，我们使用 fflush() 函数。它旨在移除或“冲出”缓冲区中剩余的任何数据。传递给 fflush() 的参数必须是我们要冲出的缓冲区。这里我们使用了 'stdin'，即与标准输入设备——键盘相关的缓冲区。

现在让我们编写一个程序，读取上面程序创建的员工记录。具体做法如下...

```
/* Read records from a file using structure */
#include <stdio.h>
#include <stdlib.h>
int main( )
{
    FILE *fp ;
    struct emp
    {
        char name[ 40 ] ;
        int age ;
        float bs ;
    };
    struct emp e ;
    fp = fopen ( "EMPLOYEE.DAT", "r" ) ;
    if ( fp == NULL )
    {
        puts ( "Cannot open file" ) ;
        exit ( 1 ) ;
    }
    while ( fscanf ( fp, "%s %d %f", e.name, &e.age, &e.bs ) != EOF )
        printf ( "%s %d %f\n", e.name, e.age, e.bs ) ;
    fclose ( fp ) ;
    return 0 ;
}
```

以下是程序的输出...

```
Sunil 34 1250.500000
Sameer 21 1300.500000
Rahul 34 1400.500000
```

## 文本文件和二进制文件

本章目前为止编写的所有程序都针对文本文件。其中一些程序在二进制文件上可能无法正确工作。文本文件仅包含文本信息，如字母、数字和特殊符号。实际上，这些字符的 ASCII 码存储在文本文件中。文本文件的一个好例子是任何 C 程序，例如 PR1.C。

相比之下，二进制文件仅仅是一组字节。这组字节可能是 C 程序的编译版本（例如 PR1.EXE），或者是存储在 MP3 文件中的音乐数据，或是存储在 JPG 文件中的图片。判断文件是文本文件还是二进制文件的一个非常简单的方法是用记事本打开该文件。如果打开文件后能看懂显示的内容，那么它是文本文件；否则，它是二进制文件。

如在解释文件复制程序时所提到的，该程序无法成功复制二进制文件。我们可以改进同一个程序，使其能够复制文本文件和二进制文件，如下所示。

```
#include <stdio.h>
#include <stdlib.h>
int main( )
{
    FILE *fs, *ft ;
    int ch ;
    fs = fopen( "pr1.exe", "rb" ) ;
    if ( fs == NULL )
    {
        puts( "Cannot open source file" ) ;
        exit( 1 ) ;
    }
    ft = fopen( "newpr1.exe", "wb" ) ;
    if ( ft == NULL )
    {
        puts ( "Cannot open target file" ) ;
        fclose ( fs ) ;
        exit ( 2 ) ;
    }

    while ( 1 )
    {
        ch = fgetc ( fs ) ;

        if ( ch == EOF )
            break ;
        else
            fputc ( ch, ft ) ;
    }

    fclose ( fs ) ;
    fclose ( ft ) ;
    return 0 ;
}
```

使用这个程序，我们可以轻松复制文本文件和二进制文件。请注意，这里我们分别以“rb”和“wb”模式打开了源文件和目标文件。以文本模式打开文件时，可以使用“r”或“rt”，但由于文本模式是默认模式，我们通常省略“t”。

从编程角度来看，文本模式和二进制模式文件主要有两个不同之处。即：

- (a) 换行符的处理
- (b) 数字的存储

让我们来探讨这三个差异。

## 文本模式与二进制模式：换行符

我们已经看到，在文本模式下，换行符在写入磁盘之前会被转换为回车-换行组合。同样，当 C 程序读取文件时，磁盘上的回车-换行组合会被转换回换行符。但是，如果以二进制模式（而非文本模式）打开文件，则不会进行这些转换。

## 文本模式与二进制模式：数字的存储

fprintf( ) 函数是用于在磁盘文件中存储数字的唯一可用函数。理解 fprintf( ) 如何在磁盘上存储数值数据非常重要。文本和字符按预期每字符一个字节存储。数字是否像在内存中一样存储，即整数占 4 字节，浮点数占 4 字节，等等？不是。

数字是作为字符串存储的。因此，12579 即使在内存中占用 4 字节，使用 fprintf( ) 传输到磁盘时也会占用 5 字节，每个字符 1 字节。同样，浮点数 1234.56 在磁盘上会占用 7 字节。因此，位数更多的数字需要更多的磁盘空间。

因此，如果要在磁盘文件中存储大量数值数据，使用文本模式可能效率低下。解决方案是以二进制模式打开文件，并使用那些（在下一节中讨论的）fread( ) 和 fwrite( ) 函数，它们以二进制格式存储数字。这意味着每个数字在磁盘上占用的字节数与在内存中相同。

## 再探记录 I/O

前一节中我们编写的记录 I/O 程序有两个缺点：

- (a) 数字（基本薪水）将占用更多字节，因为文件以文本模式打开。这是因为以文本模式打开文件时，每个数字都作为字符串存储。

- (b) 如果结构体中的字段数量增加（例如，添加地址、房租津贴等），使用 fprintf( ) 写入结构体或使用 fscanf( ) 读取结构体会变得非常笨拙。

现在让我们看一种更高效的读写记录（结构体）的方法。这使用了两个函数 fread( ) 和 fwrite( )。我们将编写两个程序，第一个将记录写入文件，第二个从文件读取这些记录并在屏幕上显示它们。

