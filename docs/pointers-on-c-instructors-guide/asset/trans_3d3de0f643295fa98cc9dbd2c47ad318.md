

## C 语言指针

### 教师指南

## 目录

- 第 1 章 快速入门 .................................................................... 1
- 第 2 章 基本概念 .................................................................... 7
- 第 3 章 数据 .................................................................................... 11
- 第 4 章 语句 ........................................................................... 15
- 第 5 章 运算符与表达式 ................................................... 23
- 第 6 章 指针 .............................................................................. 29
- 第 7 章 函数 ............................................................................. 37
- 第 8 章 数组 .................................................................................. 43
- 第 9 章 字符串、字符和字节 ............................................. 55
- 第 10 章 结构体与共用体 ........................................................ 69
- 第 11 章 动态内存分配 ................................................ 75
- 第 12 章 使用结构体和指针 ............................................. 79
- 第 13 章 高级指针主题 ..................................................... 87
- 第 14 章 预处理器 ................................................................ 93
- 第 15 章 输入/输出函数 ........................................................ 95
- 第 16 章 标准库 .................................................................. 119
- 第 17 章 经典抽象数据类型 ............................................... 129
- 第 18 章 运行时环境 ......................................................... 145

## 1 快速入门

### 1.1 问题

- 1. 使程序更易于阅读，进而使其日后更易于维护。

- 3. 如果命名得当，具名常量所代表的含义比仅显示其值的字面常量更容易看清。

- 4. "%d %s %g\n"

- 6. 程序员可以在需要的地方添加下标检查；在已知下标正确的地方（例如，之前已检查过），再次检查它不会产生额外开销。但省略它们的真正原因是，下标被实现为指针表达式，第 8 章将对此进行描述。

- 7. 复制的字符数会多于实际需要；不过，output_col 会被正确更新，因此下一批字符会被复制到输出数组的适当位置，替换前一操作中多余的字符。唯一潜在问题是，不受限制的 strcpy 可能会向输出数组中复制超出其容量的字符，从而破坏其他变量。

### 1.2 编程练习

- 1. 参考示例解答，学习 void 声明的正确用法和合理的代码风格。第一个程序不是开始学习坏习惯的地方。该程序在大多数系统上无需 #include 语句即可编译和运行。

```
/*
 * Print the message "Hello world!" to the standard output.
 */
#include <stdio.h>

void
main( void )
{
 printf( "Hello world!\n" );
}
```

## 解答 1.1

3. 许多学生会尝试逐行读取输入文件，这未免过于复杂。其他常见错误包括：忘记将 sum 初始化为 -1，或将其声明为整数而非字符。最后，请确保用于读取字符的变量是整数；如果它是字符变量，那么在输入包含二进制值 0377（提升为整数后为 -1，等于 EOF）的带符号字符系统上，程序将停止。请注意，溢出会导致该程序不可移植，但我们目前还不了解足够多的知识来避免此问题。

```
/*
** This program copies its standard input to the standard output, and computes
** a checksum of the characters. The checksum is printed after the input.
**/
#include <stdio.h>
#include <stdlib.h>

int
main( void )
{
    int     c;
    char    sum = -1;

    /*
    ** Read the characters one by one, and add them to the sum.
    **/
    while( ( c = getchar() ) != EOF ) {
        putchar( c );
        sum += c;
    }

    printf( "%d\n", sum );

    return EXIT_SUCCESS;
}
```

## 解答 1.3

4. 该程序的基础是一个数组，用于保存迄今找到的最长字符串，但读取每一行还需要第二个数组。缓冲区被声明为 1001 个字符长，以容纳数据及其终止 NUL 字节。唯一棘手的地方是初始化，以防止输入为空时打印垃圾内容。

```
/*
** Reads lines of input from the standard input and prints the longest line that
** was found to the standard output.  It is assumed that no line will exceed
** 1000 characters.
*/

#include <stdio.h>
#include <stdlib.h>

#define MAX_LEN     1001   /* Buffer size for longest line */

int
main( void )
{
    char    input[ MAX_LEN ];
    int     len;
    char    longest[ MAX_LEN ];
    int     longest_len;

    /**
     * Initialize length of the longest line found so far.
     */
    longest_len = -1;

    /**
     * Read input lines, one by one.
     */
    while( gets( input ) != NULL ) {
        /**
         * Get length of this line.  If it is longer than the previous
         * longest line, save this line.
         */
        len = strlen( input );
        if( len > longest_len ) {
            longest_len = len;
            strcpy( longest, input );
        }
    }

    /**
     * If we saved any line at all from the input, print it now.
     */
    if( longest_len >= 0 )
        puts( longest );

    return EXIT_SUCCESS;
}
```

## 解答 1.4

longest.c

### 6. 语句

```
/**
 * Make sure we have an even number of inputs ...
 */
if( num % 2 != 0 ){
    puts( "Last column number is not paired." );
```

这些语句从 read_column_numbers 函数中移除，rearrange 函数按如下方式修改。请注意，nchars 的计算被移至检查起始列是否在输入字符串范围内的测试之后。

```
/*
** Process a line of input by concatenating the characters from the indicated
** columns. The output line is then NUL terminated.
*/
void
rearrange( char *output, char const *input, int const n_columns,
           int const columns[] )
{
    int             col;        /* subscript for columns array */
    int             output_col; /* output column counter */
    int             len;        /* length of input line */

    len = strlen( input );
    output_col = 0;

    /*
    ** Process each pair of column numbers.
    */
    for( col = 0; col < n_columns; col += 2 ) {
        int         nchars;

        /*
        ** If the input line isn't this long or the output array is
        ** full, we're done.
        */
        if( columns[col] >= len || output_col == MAX_INPUT - 1 )
            break;

        /*
        ** Compute how many characters to copy.
        */
        if( col + 1 < n_columns )
            nchars = columns[col + 1] - columns[col] + 1;
        else
            nchars = len - columns[col + 1];

        /*
        ** If there isn't room in the output array, only copy what will
        ** fit.
        */
        if( output_col + nchars > MAX_INPUT - 1 )
            nchars = MAX_INPUT - output_col - 1;

        /*
        ** Copy the relevant data.
        */
        strncpy( output + output_col, input + columns[col], nchars );
        output_col += nchars;
    }
    output[output_col] = '\0';
}
```

## 解答 1.6

### 2.1 问题

- 1. 外部注释在第一个内嵌注释结束处结束。这会导致变量 `i` 在函数其余部分未定义；短语 `End of commented-out code` 将成为语法错误，而最终的闭合 `/*` 将是非法的。

- 2. 优点：
  - a. 当你想要修改一个函数时，很容易确定它位于哪个文件中。
  - b. 你可以安全地使用更长的函数名称。取决于你特定系统的限制，内部名称必须在前 31 个字符或更多字符中彼此不同，而外部名称必须在前六个字符中彼此不同。

### 缺点：

- a. 取决于你的编辑器功能有多强大，在大文件中定位特定代码可能比在小文件中更困难。
- b. 取决于你的操作系统、使用的编辑器类型以及文件大小，编辑大文件可能比编辑小文件更耗时。
- c. 如果你在编辑器中出错，很容易丢失整个程序。
- d. 即使只更改一个函数，也必须重新编译整个程序，这比仅重新编译修改后的函数耗时更长。
- e. 如果通用函数与特定于该问题的所有代码混在一起，则从程序中重用这些通用函数会更加困难。

- 3. `"\"\\Blunder\\?\\?\\?\""`

请注意，最后一对问号无需转义，因为下一个字符不构成三字符组。

- 5. 预处理器将注释替换为一个空格，这会导致生成的语句非法。

- 6. 没有问题。与 C 关键字或最后两个标识符之间均无冲突，因为它们在字符大小写上均有所不同。

