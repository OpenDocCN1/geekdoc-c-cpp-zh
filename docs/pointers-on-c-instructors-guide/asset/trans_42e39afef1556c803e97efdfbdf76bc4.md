

```
/*
 * Read an inventory record. Takes the part number and a pointer to a Part
 * structure as arguments. Returns TRUE if the part exists and FALSE
 * otherwise.
 */
int read_part( Part_number part_number, Part *part );

/*
 * Write an inventory record. Takes the part number and a pointer to a
 * Part structure as arguments.
 */
void write_part( Part_number part_number, Part const *part );
```

### 解答 15.11e

```
/*
 * Functions to access the inventory file.
 */
#include <stdio.h>
#include <errno.h>
#include <stdlib.h>
#include "part.h"
#include "io.h"

/*
 * Stream used for the inventory file. The part_number array contains the
 * largest part number used and the number of the first deleted part. The
 * latter makes it more efficient to add new parts by avoiding the need to
 * scan the entire file to locate a previously deleted entry. These are
 * all static because all the functions that need it are in this module.
 */
static FILE *inv_file;
static Part_number part_number[ 2 ];
static enum { LAST, NEXT };

/*
 * Write the last and next part numbers to the file.
 */
static void write_part_numbers( void )
{
    fseek( inv_file, 0, SEEK_SET );
    fwrite( part_number, sizeof( Part_number ), 2, inv_file );
}

/*
 * Open the inventory file.
 */
int open_file( char const *filename )
```

### 解答 15.11f

```
{
    /* Try opening the file. */
    /*
    inv_file = fopen( filename, "r+b" );
    if( inv_file == NULL ) {
    /*
    ** It failed. If it was because the file did not exist, try to
    ** create it.
    */
    if( errno == ENOENT ) {
        inv_file = fopen( filename, "w+b" );
        if( inv_file == 0 ) {
            part_number[ LAST ] = 0;
            part_number[ NEXT ] = 1;
            write_part_numbers();
        }
    }
    }

    /*
    ** If we could not open (or create) the file, print a message.
    */
    if( inv_file == NULL ) {
    perror( filename );
    }
    else
    {
    /*
    ** File opened ok -- read the part number data.
    */
    fread( part_number, sizeof( Part_number ), 2, inv_file );
    }

    /*
    ** Return the status of whether we were able to open the file.
    */
    return inv_file != NULL;
}

/*
** Close the inventory file.
*/
void
close_file( void )
{
    fclose( inv_file );
}

/*
** Return the number of the last part on file.
*/
Part_number
last_part_number( void )
{
    return part_number[ LAST ];
}

/**
 * Return the next part number to use.
 */
Part_number
next_part_number( void )
{
    Part      part;

/**
 * If the "next" part number is in the range of existing parts, start
 * reading the file from that point to find the first deleted part.
 * Otherwise (or if no deleted parts are found), return the part number
 * immediately after the last one used up till now.
 */
while( part_number[ NEXT ] <= part_number[ LAST ] ){
    if( !read_part( part_number[ NEXT ], &part ) )
        break;
    part_number[ NEXT ] += 1;
}
write_part_numbers();
return part_number[ NEXT ];
}
```

```
/**
 * Read a part from the inventory file.
 */
int
read_part( Part_number p, Part *part )
{
/**
 * If the part number is legal, try to read the file.  Then verify that
 * the part was not deleted by checking for a nonempty description.
 */
if( p > 0 && p <= part_number[ LAST ] ){
    fseek( inv_file, p * sizeof( Part ), SEEK_SET );
    if( fread( part, sizeof( Part ), 1, inv_file ) != 1 ){
        perror( "Cannot read part" );
        exit( EXIT_FAILURE );
    }
    return *part->description != '\0';
}

return FALSE;
}
```

```
/**
 * Write a part to the inventory file.  Update the "last part number" if
 * this part is after the old "last" part.
 */
void
write_part( Part_number p, Part const *part )
{
    /*
     * Make sure the part number is legal (a brand new part may have the
     * ** next number past "part_number[ LAST ]").
     */
    if( p > 0 && p <= part_number[ LAST ] + 1 ){
        fseek( inv_file, p * sizeof( Part ), SEEK_SET );
        if( fwrite( part, sizeof( Part ), 1, inv_file ) != 1 ){
            perror( "Cannot write part" );
            exit( EXIT_FAILURE );
        }
    }

    /*
     * Update the part number status.  If the part number is larger
     * than part_number[ LAST ], we just created a new part.
     */
    if( p > part_number[ LAST ] ){
        part_number[ LAST ] = p;
        write_part_numbers();
    }

    /*
     * If the description is empty, this part is being deleted.
     */
    if( part->description[ 0 ] == '\0' && p < part_number[ NEXT ] ){
        part_number[ NEXT ] = p;
        write_part_numbers();
    }
}
```

## 16.1 问题

- 2. 所需的仅仅是彼此之间没有明显关系的数字。

- 4. 要绝对确定并不容易。某些实现提供一个 `sleep` 函数，它会使程序暂停一段时间；如果在 `sleep` 期间 `clock` 的值继续增加，那么它测量的是流逝时间。如果没有该函数，尝试从标准输入读取但十秒钟内不输入任何内容。如果在此期间 `clock` 继续增加，那么它要么测量的是流逝时间，要么你机器上的操作系统在管理其 I/O 设备方面并不出色。另一种替代方案是启动另一个程序；如果在第二个程序运行时第一个程序中的 `clock` 增加，那么它测量的是流逝时间。

- 6. 主要问题是 `longjmp` 在调用 `setjmp` 的函数返回后被调用。这意味着保存在跳转缓冲区中的状态信息不再有效，因此结果是不可预测的。与这相比，主函数未检查是否给出了正确数量的命令行参数属于次要问题。执行时会发生什么？这取决于具体的机器。有些机器会因来自不再活跃的 `set_buffer` 函数的非法返回地址而中止。其他机器会在某处进入无限循环。还有其他机器，特别是不将函数参数与返回地址一起存储在栈上的 RISC 机器，会进入无限循环。

- 7. 结果当然取决于具体实现。运行 Sun OS 4.1.4 的 Sun Sparc II 在整数除以零时会引发 `SIGFPE` 信号，但在浮点除以零时不会。运行在 Intel Pentium 处理器上的 Borland C++ 4.0 版本在浮点除以零时会引发 `SIGFPE` 信号，但在整数除以零时不会。

不同实现的行为差异很大，很大程度上取决于 CPU 如何（或是否）检测此类错误。在没有 CPU 厂商合作的情况下，这种行为无法标准化。这个故事的寓意是，尽管标准做出了最大努力，信号处理本质上是不可移植的。

- 8. 是的，这会导致数组按降序排列。

## 16.2 编程练习

- 1. 该程序使用 `div` 函数来获取整数除法的商和余数。在没有执行整数除法的硬件指令的机器上，这比执行 / 和 % 操作要快得多。

```
/*
** For a given input age, compute the smallest radix in the range 2 - 36 for
** which the age appears as a number less than or equal to 29.
*/
#include <stdio.h>
#include <stdlib.h>
int
main( int ac, char **av )
{
    int        age;
    int        radix;
    div_t      result;
    if( ac != 2 ){
        fputs( "Usage: age_radix your-age\n", stderr );
        exit( EXIT_FAILURE );
    }
    /*
    ** Get the age argument.
    */
    age = atoi( av[ 1 ] );
    /*
    ** Find the smallest radix that does the job.
    */
    for( radix = 2; radix <= 36; radix += 1 ){
        result = div( age, radix );
        if( result.quot <= 2 && result.rem <= 9 )
            break;
    }
    /*
    ** Print the results.
    */
    if( radix <= 36 ){
        printf( "Use radix %d when telling your age: "
                "%d in base %d is %d%d\n",
                radix, age, radix, result.quot, result.rem );
        return EXIT_SUCCESS;
    }
    else {
        printf( "Sorry, even in base 36 your age "
                "is greater than 29!\n" );
    }
}
```

