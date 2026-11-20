

```
fp = fopen ( "EMP.DAT", "rb" );
while ( fread ( &e, sizeof ( e ), 1, fp ) == 1 )
	printf ( "%s %d %f %s", e.name, e.age, e.bs );
fclose ( fp );
return 0 ;
}
```

请注意，我们以 "rb" 和 "wb" 模式打开了二进制文件 'EMP.DAT'。以文本模式打开文件时，可以使用 "r" 或 "rt"，但由于文本模式是默认模式，我们通常省略 't'。

要读取/写入文本模式文件中的记录，我们分别使用了 **fscanf()** 和 **fprintf()**。它们的工作方式与 **scanf()** 和 **printf()** 相同，只是多了一个第一个参数 **fp**。该参数指示它们应操作的文件。

要读取/写入二进制模式文件中的记录，我们分别使用了 **fread()** 和 **fwrite()**。让我们来理解以下调用：

```
fwrite ( &e, sizeof ( e ), 1, fp );
```

假设 e 的地址是 400，e 的大小是 48 字节。那么上述调用的意思是——从地址 400 开始，一次性将接下来的 48 字节写入由 fp 指向的文件中。

同样，调用，

```
fread ( &e, sizeof ( e ), 1, fp );
```

其意思是——从由 **fp** 指向的文件中，读取一次 48 字节，并将其存储在从地址 400 开始的地址中。

基于文本文件的记录 I/O 有两个缺点：

- (a) 数字将占用更多字节，因为每个数字都存储为字符串。
- (b) 如果结构体中的字段数量增加（例如，添加地址、房租补贴等），使用 **fprintf()** 写入结构体或使用 **fscanf()** 读取结构体将变得繁琐。

## 修改记录

我们知道如何从二进制模式文件读取或写入记录。但如果要修改现有记录怎么办？好吧，当我们打开一个文件时，**fopen()** 返回一个指向结构体的指针。该结构体包含一个指针，指向文件中的第一条记录。fread() 总是从指针当前所在位置读取一条记录。同样，fwrite() 总是在指针当前所在位置写入一条记录。使用 fread() 或 fwrite() 函数后，指针会移动到下一条记录的开头。关闭文件时，指针会被禁用。

rewind() 函数将指针放置在文件开头，无论它当前位于何处。fseek() 函数允许我们将指针从一条记录移动到另一条记录。以下代码中使用了这些函数来修改文件中的现有记录。

```
int resize ;
resize = sizeof ( struct emp ) ;
printf ( "\nEnter name of employee to modify: " ) ;
scanf ( "%s", empname ) ;
rewind ( fp ) ;
while ( fread ( &e, resize, 1, fp ) == 1 )
{
    if ( strcmp ( e.name, empname ) == 0 )
    {
        printf ( "\nEnter new name, age & bs " ) ;
        scanf ( "%s %d %f", &e.name, &e.age, &e.bs ) ;
        fseek ( fp, -resize, SEEK_CUR ) ;
        fwrite ( &e, resize, 1, fp ) ;
        break ;
    }
}
```

要将指针从当前位置移动到前一条记录，我们使用了以下函数，

```
fseek ( fp, -resize, SEEK_CUR );
```

-resize 将指针从当前位置向后移动 resize 个字节。SEEK_CUR 是在 "stdio.h" 中定义的一个宏。

同样，如果我们希望将指针放置在文件最后一条记录之后，可以使用

```
fseek ( fp, 0, SEEK_END );
```

事实上，-resize 或 0 只是偏移量，告诉编译器应从参考位置移动指针多少个字节。参考位置可以是 SEEK_END、SEEK_CUR 或 SEEK_SET。SEEK_END 表示从文件末尾移动指针，SEEK_CUR 表示相对于当前位置移动指针，SEEK_SET 表示相对于文件开头移动指针。

一旦指针被正确定位，我们就写入了一条新记录，该记录会覆盖现有记录。

如果我们想知道指针当前的位置，可以使用 ftell() 函数。它以 long int 形式返回该位置，该位置是相对于文件开头的偏移量。ftell() 的示例调用如下所示。

```
long int position ;
position = ftell ( fp ) ;
```

## 低级文件 I/O

在低级文件 I/O 中，数据不能作为单个字符、字符串或格式化数据写入。低级文件 I/O 函数中读取/写入数据只有一种方式——作为一个充满字节的缓冲区。

写入一个充满数据的缓冲区类似于 fwrite() 函数。但是，与 fwrite() 不同，程序员必须为数据设置缓冲区，在写入前将适当的值放入其中，并在写入后将其取出。因此，低级 I/O 函数中的缓冲区是程序的一部分，而不是像高级文件 I/O 函数中那样不可见。

低级文件 I/O 函数提供以下优势：

- (a) 由于这些函数与操作系统写入磁盘的方法相平行，它们比高级文件 I/O 函数更高效。
- (b) 由于需要经过的例程层数更少，低级 I/O 函数的运行速度比其高级对应物更快。

现在让我们编写一个使用低级文件输入/输出函数的程序。

## 低级文件复制程序

此前我们编写过一个程序，用于按字符逐个将一个文件的内容复制到另一个文件。我们可以重写同一个程序，从源文件读取一块字节，然后将此块写入目标文件。在此过程中，该块会被读入缓冲区，然后从缓冲区写入文件。我们将自己管理缓冲区，而不是依赖库函数来完成。这就是该程序的低级之处。下面是一个展示如何实现这一点的程序。

```
/* File-copy program which copies text, .com and .exe files */
# include <fcntl.h>
# include <sys/types.h>
# include <sys/stat.h>
# include <stdlib.h>
# include <stdio.h>

int main( )
{
    char buffer[ 512 ], source[ 128 ], target[ 128 ] ;
    int in, out, bytes ;

    printf( "\nEnter source file name. " ) ;
    gets( source ) ;

    in = open( source, O_RDONLY | O_BINARY ) ;
    if ( in == -1 )
    {
        puts( "Cannot open file" ) ; exit( 1 ) ;
    }

    printf( "\nEnter target file name. " ) ;
    gets( target ) ;
    out = open( target, O_CREAT | O_BINARY | O_WRONLY, S_IWRITE ) ;
    if ( out == -1 )
    {
        puts ( "Cannot open file" ) ;
        close ( in ) ; exit ( 2 ) ;
    }

    while ( ( bytes = read ( in, buffer, 512 ) ) > 0 )
        write ( out, buffer, bytes ) ;

    close ( in ) ; close ( out ) ;
    return 0 ;
}
```

### 声明缓冲区

你在这个程序中首先会注意到的区别是，我们声明了一个字符缓冲区，

```
char buffer[512] ;
```

这是存放从文件读取的数据的缓冲区。此缓冲区的大小对于高效运行非常重要。根据操作系统的不同，某些大小的缓冲区处理效率比其他大小更高。

### 打开文件

在我们的程序中打开了两个文件，一个是用于读取信息的源文件，另一个是用于写入从源文件读取的信息的目标文件。

与高级文件 I/O 一样，在访问文件之前必须先打开它。这是通过以下语句完成的，

```
in = open ( source, O_RDONLY | O_BINARY );
```

像往常一样，我们需要向 open() 提供文件名以及要以何种模式打开文件。可能的文件打开模式如下所示。

- O_APPEND - 以追加模式打开文件
- O_CREAT - 创建一个新文件用于写入（如果文件已存在则无效）
- O_RDONLY - 仅以读取模式打开文件
- O_RDWR - 创建一个用于读取和写入的文件
- O_WRONLY - 创建一个仅用于写入的文件
- O_BINARY - 以二进制模式打开文件
- O_TEXT - 以文本模式打开文件

这些 'O-flag' 在文件 "fcntl.h" 中定义。因此，在使用低级文件 I/O 时，必须在程序中包含此文件。当两个或多个 O-flag 一起使用时，它们使用按位 OR 运算符 ( | ) 组合。第 21 章详细讨论了按位运算符。

我们程序中用于打开文件的另一个语句是，

```
out = open ( target, O_CREAT | O_BINARY | O_WRONLY, S_IWRITE );
```

请注意，由于目标文件在打开时不存在，我们使用了 O_CREAT 标志，并且由于我们想要写入文件，我们使用了 O_WRONLY。最后，由于我们想要以二进制模式打开文件，我们使用了 O_BINARY。

