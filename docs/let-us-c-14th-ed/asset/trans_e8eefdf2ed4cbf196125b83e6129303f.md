

请注意，缓冲区是在栈中创建的，栈的大小是有限的。因此，当使用大缓冲区时，必须将其设为全局变量，否则会发生栈溢出。

## Windows 下的 I/O

如前所述，C 语言中的 I/O 是使用特定操作系统的 C 编译器随附库中提供的函数来执行的。Windows 允许多个应用程序同时使用同一屏幕。因此，有可能一个应用程序写入控制台的内容会被另一个应用程序发送到控制台的输出所覆盖。为避免此类情况，Windows 已完全放弃控制台 I/O 函数。它使用单独的机制将输出发送到表示应用程序的窗口。

虽然在 Windows 下不使用控制台 I/O 函数，但 fprintf( )、fscanf( )、fread( )、fwrite( )、sprintf( )、sscanf( ) 等函数在 Windows 下的工作方式完全相同。

## 摘要

- (a) 文件 I/O 可以按字符、按行、按记录或按块的方式进行。

- (b) 对文件可执行的不同操作包括——创建新文件、打开现有文件、从文件读取、向文件写入、移动到文件中的特定位置（查找）以及关闭文件。

- (c) 文件 I/O 使用缓冲区来提高效率。

- (d) 文件可以是文本文件或二进制文件，具体取决于其内容。

- (e) 库函数在向文件写入/从文件读取时，会将 \n 转换为 \r\n 或反之。

- (f) 许多库函数在将数字写入文件之前会先将其转换为数字字符串，从而占用更多磁盘空间。可以使用 fread( ) 和 fwrite( ) 函数来避免这种情况。

- (g) 在底层文件 I/O 中，我们可以自行管理缓冲区。

## 练习

### [A] 指出以下程序中的错误（如果有）：

```c
(a) #include <stdio.h>
void openfile ( char *, FILE ** ) ;
int main()
{
    FILE *fp ;
    fopen ( "Myfile.txt", fp ) ;
    if ( fp == NULL )
    printf ( "Unable to open file...\n" ) ;
    return 0 ;
}
void openfile ( char *fn, FILE **f)
{
    *f = fopen ( fn, "r" ) ;
}
```

```c
(b) #include <stdio.h>
#include <stdlib.h>
int main()
{
    FILE *fp ;
    char c ;
    fp = fopen ( "TRY.C", "r" ) ;
    if ( fp == NULL )
    {
        puts ( "Cannot open file\n" ) ;
        exit( ) ;
    }
    while ( ( c = getc ( fp ) ) != EOF )
    putch ( c ) ;
    fclose ( fp ) ;
    return 0 ;
}
```

```c
(c) #include <stdio.h>
int main()
{
    char fname[] = "c:\\students.dat" ;
    FILE *fp ;
    fp = fopen ( fname, "tr" ) ;
    if ( fp == NULL )
    printf ( "Unable to open file...\n" ) ;
    return 0 ;
}
```

```c
(d) #include <stdio.h>
int main()
{
FILE *fp ;
char str[ 80 ] ;
fp = fopen ( "TRY.C", "r" ) ;
while ( fgets ( str, 80, fp ) != EOF )
fputs ( str ) ;
fclose ( fp ) ;
return 0 ;
}
```

```c
(e) #include <stdio.h>
int main()
{
unsigned char ch ;
FILE *fp ;
fp = fopen ( "trial", "r" ) ;
while ( ( ch = getc ( fp ) ) != EOF )
printf ( "%c", ch ) ;
fclose ( fp ) ;
return 0 ;
}
```

```c
(f) #include <stdio.h>
int main()
{
FILE *fp ;
char names[ 20 ] ;
int i ;
fp = fopen ( "students.dat", "wb" ) ;
for ( i = 0 ; i < 10 ; i++ )
{
puts ( "\nEnter name: " ) ;
gets ( name ) ;
fwrite ( name, sizeof ( name ), 1, fp ) ;
}
close ( fp ) ;
return 0 ;
}
```

```c
(g) #include <stdio.h>
int main( )
{
    FILE *fp ;
    char name[ 20 ] = "Ajay" ;
    int i ;
    fp = fopen ( "students.dat", "r" ) ;
    for ( i = 0 ; i < 10 ; i++ )
        fwrite ( name, sizeof ( name ), 1, fp ) ;
    close ( fp ) ;
    return 0 ;
}
```

```c
(h) #include <fcntl.h>
#include <stdio.h>
int main( )
{
    int fp ;
    fp = open ( "pr22.c", "r" ) ;
    if ( fp == -1 )
        puts ( "cannot open file\n" ) ;
    else
        close ( fp ) ;
    return 0 ;
}
```

```c
(i) #include <stdio.h>
int main( )
{
    int fp ;
    fp = fopen ( "students.dat", READ | BINARY ) ;
    if ( fp == -1 )
        puts ( "cannot open file\n" ) ;
    else
        close ( fp ) ;
    return 0 ;
}
```

## [B] 回答以下问题：

- (a) FILE 结构在以下哪个文件中定义：
  - 1. stdlib.h
  - 2. stdio.c
  - 3. io.h
  - 4. stdio.h

- (b) 如果文件包含一行“I am a boy\r\n”，则使用 fgets( ) 将该行读入数组 str [ ] 时，str [ ] 将包含什么？
  - 1. I am a boy\r\n\0
  - 2. I am a boy\r\0
  - 3. I am a boy\n\0
  - 4. I am a boy

- (c) 判断正误：
  - 1. 高级文件 I/O 函数的缺点在于程序员必须管理文件缓冲区。
  - 2. 如果以读取方式打开文件，则该文件必须存在。
  - 3. 如果以写入方式打开的文件已存在，其内容将被覆盖。
  - 4. 以追加模式打开文件时，该文件必须存在。

- (d) 以读取方式打开文件时，会执行以下哪些活动：
  - 1. 在磁盘上搜索文件是否存在。
  - 2. 将文件载入内存。
  - 3. 设置一个指向文件第一个字符的指针。
  - 4. 以上全部。

- (e) 以文本模式创建的文件是否必须始终以文本模式打开以进行后续操作？

- (f) 使用以下语句时，
  ```
  fp = fopen ( "myfile.c", "r" );
  ```
  如果发生以下情况会怎样：
  - ‘myfile.c’ 不存在于磁盘上
  - ‘myfile.c’ 存在于磁盘上

- (g) 库函数 fflush() 的用途是什么？

- (h) 使用以下语句时，
  ```
  fp = fopen ( "myfile.c", "wb" );
  ```
  如果发生以下情况会怎样：
  - ‘myfile.c’ 不存在于磁盘上
  - ‘myfile.c’ 存在于磁盘上

- (i) 一个浮点数组包含学生在考试中获得的百分比成绩。要将这些成绩存储在文件‘marks.dat’中，你会以什么模式打开文件，为什么？

## [C] 尝试以下任务：

- (a) 编写一个程序，读取文件并显示其内容，每行前显示行号。

- (b) 编写一个程序，将一个文件的内容追加到另一个文件的末尾。

- (c) 假设一个文件包含学生记录，每条记录包含学生的姓名和年龄。编写一个程序读取这些记录并按姓名排序后显示。

- (d) 编写一个程序，将一个文件的内容复制到另一个文件。在此过程中，将所有小写字符替换为其对应的大写字符。

- (e) 编写一个程序，从两个文件交替合并行并将结果写入新文件。如果一个文件的行数少于另一个文件，则较大文件的剩余行应直接复制到目标文件中。

- (f) 编写一个程序在屏幕上显示文本文件的内容。做出以下规定：
  - 在对角坐标为 (0, 1) 和 (79, 23) 的框内显示内容。在第 0 行显示正在显示内容的文件名和页码。一旦显示了一屏文件内容，就在第 24 行闪烁消息‘按任意键...’。按下键后，应显示下一页的内容，依此类推，直到文件结束。

- (g) 编写一个程序，使用以下方法对文件进行加密/解密：
  - (1) 偏移密码：在偏移密码中，源文件中的每个字符都与一个固定值进行偏移，然后写入目标文件。例如，如果从源文件读取的字符是 'A'，则通过将 'A' 偏移一个固定值（例如 128）将其转换为新字符，然后将新字符写入目标文件。
  - (2) 替换密码：在此方法中，源文件中读取的每个字符都由相应的预定义字符替换，并将该字符写入目标文件。例如，如果从源文件读取字符 'A'，并且我们决定每个 'A' 都替换为 'I'，那么每个 'A' 都将被目标文件中的 'I' 取代。同样，每个 'B' 都将替换为 '5'，依此类推。

- (h) 在文件 'CUSTOMER.DAT' 中有 100 条记录，结构如下：

```c
struct customer
{
int accno ;
char name[30] ;
float balance ;
};
```

在另一个文件 'TRANSACTIONS.DAT' 中有若干条记录，结构如下：

```c
struct trans
{
int accno ;
char trans_type ;
float amount ;
};
```

元素 trans_type 包含 D/W，表示存款或取款金额。编写一个程序来更新 'CUSTOMER.DAT' 文件，即，如果 trans_type 是 'D'，则通过将 amount 加到相应 accno 的 balance 上来更新 'CUSTOMER.DAT' 的 balance。同样，如果 trans_type 是 'W'，则从 balance 中减去 amount。但是，在减去 amount 时

