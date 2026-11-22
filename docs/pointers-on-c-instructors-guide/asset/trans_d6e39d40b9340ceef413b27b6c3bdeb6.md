

15. 字符串将左对齐。至少打印六个字符，但不超过十个。

## 15.2 编程练习

- 1. 这个程序非常简单直接。

```c
/*
 * Copy standard input to standard output, one character at a time.
 */
#include <stdio.h>
main()
{
    int      ch;
    while ( (ch = getchar() ) != EOF )
        putchar( ch );
    return EXIT_SUCCESS;
}
```

### 解答 15.1 prog1.c

- 3. 对于此情况，缓冲区无需增大，但适当增大也是合理的。此处的主要变更是使用 fgets 来确保缓冲区不会被较长的输入行溢出。

```c
/*
 * Copy standard input to standard output, one line at a time.  Lines > 256
 * bytes long are copied 256 bytes at a time.
 */
#include <stdio.h>
#define BUFSIZE 256      /* I/O buffer size */
main()
{
    char   buf[BUFSIZE];
    while( fgets( buf, BUFSIZE, stdin ) != NULL )
        fputs( buf, stdout );
    return EXIT_SUCCESS;
}
```

### 解答 15.3 prog3.c

- 4. 因为必须输入两个文件名，通过编写一个读取并打开文件的函数来简化此过程。然后必须将文件模式作为参数传递；此解答还传递一个用作提示的字符串。

```c
/*
** This program reads two file names and then copies data from the input file
** to the output file one line at a time.
*/
#include <stdio.h>
#define BUFSIZE 256      /* I/O buffer size */
/*
**
** This function prompts for a filename, reads the name, and then tries to
** open the file.  Any errors encountered are reported before the program
** terminates.  Note that the gets function strips the trailing newline off
** of the file name so we don't have to do it ourselves.
*/
FILE *
openfile( char *prompt, char *mode )
{
    char    buf[BUFSIZE];
    FILE    *file;

    printf( "%s filename? ", prompt );
    if( gets( buf ) == NULL ) {
        fprintf( stderr, "Missing %s file name.\n", prompt );
        exit( EXIT_FAILURE );
    }

    if( (file = fopen( buf, mode )) == NULL ) {
        perror( buf );
        exit( EXIT_FAILURE );
    }

    return file;
}

/*
**
** Main function.
*/
int
main()
{
    char    buf[BUFSIZE];
    FILE    *input;
    FILE    *output;
    FILE    *openfile();

    input = openfile( "Input", "r" );
    output = openfile( "Output", "w" );

    while( fgets( buf, BUFSIZE, input ) != NULL )
        fputs( buf, output );

    fclose( input );
    fclose( output );

    return EXIT_SUCCESS;
}
```

### 解答 15.4

- 5. 此处唯一的变更是，在写入之前以特定方式分析各行；以下仅展示了此变更：

```c
/*
** Same program as before, but now the sum is computed of all lines that begin
** with an integer.
*/

int value, total = 0;

while( fgets( buf, BUFSIZE, input ) != NULL ) {
    if( sscanf( buf, "%d", &value ) == 1 ) {
        total += value;
    }
    fputs( buf, output );
}

fprintf( output, "%d\n", total );
```

### 解答 15.5

- 6. 字符串回文函数的存在使得此问题变得简单。这个简短程序之所以获得两颗星，唯一的原因是想到这种方法需要开放的思维。64 位整数最多使用 20 位数字，因此 50 字符的缓冲区足以处理当代计算机能够提供的任何内容。

```c
/*
** Determine whether or not an integer value is a palindrome.
*/

/*
** Prototype for the string palindrome function from chapter 9.
*/
extern int palindrome( char *string );

int numeric_palindrome( int value )
{
    char string[ 50 ];

    /*
    ** Convert the number to a string and then check the string!
    */
    sprintf( string, "%d", value );
    return palindrome( string );
}
```

### 解答 15.6

- 7. 将成员数限制在最多 10 人，使得使用 `fgets` 和 `sscanf` 完成此任务成为可能（虽然繁琐）。假设每个年龄最多三位数字（加一个分隔空格），40 字符的缓冲区就足够了。然而，问题规格并未说明年龄将由恰好一个空白字符分隔，因此此解答改用 512 字符的缓冲区。如果你了解输入的性质（例如，它是由最大行大小为 512 字节的编辑器创建的），那么这种方法是可行的。否则，这很危险，你应该动态分配一个缓冲区，每当发现一行过长时就可对其进行扩展。

```c
/*
** Compute the average age of family members.  Each line of input is for one
** family; it contains the ages of all family members.
*/

#include <stdio.h>
#include <stdlib.h>

#define BUFFER_SIZE  512     /* size of input buffer */

int
main()
{
    char   buffer[ BUFFER_SIZE ];

    /* Get the input one line at a time. */
    while( fgets( buffer, BUFFER_SIZE, stdin ) != NULL ) {
        int   age[ 10 ];
        int   members;
        int   sum;
        int   i;

        /* Decode the ages, remembering how many there were. */
        members = sscanf( buffer, "%d %d %d %d %d %d %d %d %d",
                          age, age + 1, age + 2, age + 3, age + 4, age + 5, age + 6,
                          age + 7, age + 8, age + 9 );

        if( members == 0 )
            continue;

        /* Compute the average and print the results. */
        sum = 0;
        for( i = 0; i < members; i++ )
            sum += age[ i ];
        printf( "%5.2f: %s", (double)sum / members, buffer );
    }
}
```

### 解答 15.7 ages.c

- 8. 虽然问题陈述中未明确说明，但一个重要的考虑是：当被转储的文件不包含 16 字节的整数倍时该如何处理。一种简单的方法是直接将缺失的字节报告为零。以下解答在内存缓冲区中构建每个输出行；这样更容易仅打印部分最后一行中出现的数据，同时仍保持正确的格式。如果在与格式相关的数字中使用定义名称而非字面常量，那么当有人想要更改格式（这在所难免）时，该程序将更容易修改。

```c
/*
** Print an hexadecimal dump of the specified file. If no filename argument is
** given, print a dump of the standard input instead.
*/
#include <stdio.h>
#include <stdlib.h>
#include <memory.h>
#include <ctype.h>
#define BUFFER_SIZE 64
/*
** Function to dump the contents of a stream.
*/
void
dump( FILE *stream )
{
    long offset;
    unsigned char data[ 16 ];
    int len;
    char buffer[ BUFFER_SIZE ];
    /* Initialize the buffer that will be used for output. */
    memset( buffer, ' ', BUFFER_SIZE - 1 );
    buffer[ 45 ] = '*';
    buffer[ 62 ] = '*';
    buffer[ BUFFER_SIZE - 1 ] = '\0';
    offset = 0;
    while( ( len = fread( data, 1, 16, stream ) ) > 0 ){
        char  *hex_ptr;
        char  *char_ptr;
        int   i;

        /*
        ** Start building the output buffer with the offset.
        */
        sprintf( buffer, "%06X ", offset );

        /*
        ** Prepare pointers to the hex and character portions of the
        ** buffer and initialize them to spaces.
        */
        hex_ptr = buffer + 8;
        char_ptr = buffer + 46;
        memset( hex_ptr, ' ', 35 );
        memset( char_ptr, ' ', 16 );

        /*
        ** Now translate the data to both of the output forms and store
        ** it in the buffer.
        */
        for( i = 0; i < len; i += 1 ) {
            /*
            ** Convert the next character to hex. Must overwrite
            ** the NUL that sprintf inserts with a space.
            */
            sprintf( hex_ptr, "%02X", data[ i ] );
            hex_ptr += 2;
            *hex_ptr = ' ';

            /*
            ** Leave a space between each group of 4 values in the
            ** hex portion of the line.
            */
            if( i % 4 == 3 )
                hex_ptr++;

            /*
            ** If the character is printable, put it in the char
            ** portion of the line, else put a dot in.
            */
            if( isprint( data[ i ] ) || data[ i ] == ' ' )
                *char_ptr++ = data[ i ];
            else
                *char_ptr++ = '.';
        }

        /*
        ** Print the line and then update the offset for the next time
        ** through the loop.
        */
    }
}
```

