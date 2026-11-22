

- b. -25, b = -24
- c. 9, a = 9
- d. 1
- e. 4
- f. -5
- g. 40
- h. -4
- i. 1
- j. 10, b = 10
- k. 0
- l. 2
- m. -19
- n. -17
- o. 24
- p. 0
- q. 1
- r. 10
- s. 12, a = 12
- t. 4, b = 4
- u. -4, b = -4

- v. 4, a = 4
- w. 1, d = 1
- x. 3, a = 3, b = 3, c = 3
- y. -27, c = -15, e = -27
- z. -65
- aa. -1
- bb. 1
- cc. 1
- dd. 1
- ee. 0
- ff. 1
- gg. 0
- hh. -25590
- ii. 1
- jj. 1, a = 11
- kk. 0, b = -24
- ll. 1, b = -24
- mm. 17, c = 3
- nn. 5, a = 5
- oo. 80, a = 80, d = 2

- 11. a. a + b / c
- b. ( a + b ) / c
- c. a * b % 6
- d. a * ( b % 6 )
- e. a + b == 6
- f. ! ( a >= '0' && a <= '9' )
- g. ( a & 0x2E ) == ( b | 1 ) && ~ c > 0
- h. ( a << b ) - 3 < b << a + 3
- i. ~ a ++
- j. ( a == 2 || a == 4 ) && ( b == 2 || b == 4 )
- k. a & b ^ ( a | b )
- l. a + ( b + c )

12. 在补码机器上，声明一个有符号整数，为其赋一个负值，将其右移一位，然后打印结果。如果结果为负，则使用了算术右移；如果为正，则表示使用了逻辑右移。

## 5.2 编程练习

- 2. 由于编程练习 1 中所述的原因，此程序不可移植到基于 EBCDIC 的系统。但是，请注意使用单独的函数来执行字符回绕，与大小写无关。

```c
/*
** Encrypt the text on the standard input by rotating the alphabetic characters
** 13 positions through the alphabet.  (Note: this program decrypts as well.)
*/
#include <stdio.h>

/*
** Encrypt a single character.  The base argument is either an upper or
** lower case A, depending on the case of the ch argument.
*/
int
encrypt( int ch, int base )
{
    ch -= base;
    ch += 13;
    ch %= 26;
    return ch + base;
}

/*
** Main program.
*/
main( void )
{
    int  ch;

    while( ( ch = getchar() ) != EOF ) {
        if( ch >= 'A'  && ch <= 'Z' )
            ch = encrypt( ch, 'A' );
        else if( ch >= 'a'  && ch <= 'z' )
            ch = encrypt( ch, 'a' );
        putchar( ch );
    }
}
```

解决方案 5.2 crypt.c

- 4. 借助位运算符讨论中提供的提示，这并不困难。请注意单独的函数用于将定位特定位的算法隔离在一个位置。完整的实现还应包含一个定义函数原型的头文件。

```c
/*
** Prototypes for a suite of functions that implement an array of bits in a
** character array.
*/
/*
 **
 ** Set a specific bit
 */
void set_bit( char bit_array[], unsigned bit_number );

/*
 **
 ** Clear a specific bit
 */
void clear_bit( char bit_array[], unsigned bit_number );

/*
 **
 ** Assign a value to a bit
 */
void assign_bit( char bit_array[], unsigned bit_number,
                 int value );

/*
 **
 ** Test a specific bit
 */
int test_bit( char bit_array[], unsigned bit_number );
```

解决方案 5.4a bitarray.h

```c
/*
 **
 ** Implements an array of bits in a character array.
 */
#include <limits.h>
#include "bitarray.h"

/*
 ** Prototypes for internal functions
 */
unsigned character_offset( unsigned bit_number );
unsigned bit_offset( unsigned bit_number );

/*
 ** Set a specific bit
 */
void set_bit( char bit_array[], unsigned bit_number )
{
    bit_array[ character_offset( bit_number ) ] |=
        1 << bit_offset( bit_number );
}

/*
 ** Clear a specific bit
 */
void clear_bit( char bit_array[], unsigned bit_number )
{
    bit_array[ character_offset( bit_number ) ] &=
        ~ ( 1 << bit_offset( bit_number ) );
}

/**
 * Assign a value to a bit
 */
void
assign_bit( char bit_array[], unsigned bit_number, int value )
{
    if ( value == 0 )
        set_bit( bit_array, bit_number );
    else
        clear_bit( bit_array, bit_number );
}

/**
 * Test a specific bit
 */
int
test_bit( char bit_array[], unsigned bit_number )
{
    return (
        bit_array[ character_offset( bit_number ) ]
        & 1 << bit_offset( bit_number )
    ) != 0;
}

/**
 * Compute the character that will contain the desired bit
 */
unsigned
character_offset( unsigned bit_number )
{
    return bit_number / CHAR_BIT;
}

/**
 * Compute the bit number within the desired character
 */
unsigned
bit_offset( unsigned bit_number )
{
    return bit_number % CHAR_BIT;
}
```

## 解决方案 5.4b

bitarray.c

- 5. 此程序使用 limits.h 文件来确定整数中有多少位。如果可移植性不是问题，这可以硬编码。

```c
/*
** Store a value in an arbitrary field in an integer.
**/
#include <limits.h>

#define INT_BITS   ( CHAR_BIT * sizeof( int ) )

int
store_bit_field( int original_value, int value_to_store, unsigned starting_bit,
                 unsigned ending_bit )
{
    unsigned mask;

    /* Validate the bit parameters. If an error is found, do nothing. This
    ** is not great error handling.
    */
    if( starting_bit < INT_BITS && ending_bit < INT_BITS &&
        starting_bit >= ending_bit ){

        /*
        ** Construct the mask, which is unsigned to ensure that we get a
        ** logical, not arithmetic shift.
        */
        mask = (unsigned)-1;
        mask >>= INT_BITS - ( starting_bit - ending_bit + 1 );
        mask <<= ending_bit;

        /*
        ** Clear the field in the original value.
        */
        original_value &= ~mask;

        /*
        ** Shift the value to store to the right position
        */
        value_to_store <<= ending_bit;

        /*
        ** Mask excess bits off of the value, and store it.
        */
        original_value |= value_to_store & mask;
    }
    return original_value;
}
```

## 6.1 问题

- 2. 它们很少被使用，因为你无法预先知道编译器会将变量放在哪里。

- 3. 该值是整数，因此编译器不会生成解引用它的指令。

- 5. 即使 `offset` 与下一个表达式中的字面量具有相同的值，计算第一个表达式也更耗时，因为将 `offset` 缩放到整数大小的乘法必须在运行时完成。这是因为变量可能包含任何值，编译器无法预先知道该值实际上可能是什么。另一方面，字面量三可以通过在编译时乘法将其缩放为整数，该乘法的结果在运行时直接添加到 `p`。换句话说，第二个表达式可以通过简单地向 `p` 添加 12 来实现（在四字节整数的机器上），不需要运行时乘法。

- 7. 许多表达式不是合法的左值。

| | 整数 | | 指向整数的指针 |
| | 右值 | 左值地址 | 右值 | 左值地址 |
| a. | 1008 | 1016 | 1008 | 1016 |
| b. | 1037 | 非法 | 1040 | 非法 |
| c. | 996 | 非法 | 984 | 非法 |
| d. | 12 | 非法 | 3 | 非法 |
| e. | -24 | 非法 | -6 | 非法 |
| f. | 1056 | 非法 | 1056 | 非法 |
| g. | 1036 | 非法 | 1036 | 非法 |
| h. | 1080 | 非法 | 1080 | 非法 |
| i. | 非法 | 非法 | 非法 | 非法 |
| j. | 非法 | 非法 | 1000 | 1064 |
| k. | 非法 | 非法 | 1045 | 非法 |
| l. | 非法 | 非法 | 1052 | 1070 |
| m. | 非法 | 非法 | 1076 | 非法 |
| n. | 非法 | 非法 | 1056 | 1076 |
| o. | 非法 | 非法 | 非法 | 非法 |
| p. | 非法 | 非法 | 52 | 非法 |
| q. | 非法 | 非法 | -80 | 非法 |
| r. | 非法 | 非法 | 非法 | 非法 |
| s. | 0 | 非法 | 0 | 非法 |
| t | 非法 | 非法 | 非法 | 非法 |
| u | 非法 | 非法 | 1 | 非法 |
| v | 非法 | 非法 | 1080 | 1020 |
| w | 1076 | 非法 | 1076 | 非法 |
| x | 1077 | 非法 | 1080 | 非法 |
| y | 非法 | 非法 | 1080 | 1072 |
| z | 非法 | 非法 | 1080 | 非法 |
| aa | 非法 | 非法 | 1056 | 1076 |
| bb | 非法 | 非法 | 1081 | 非法 |
| cc | 非法 | 非法 | 1072 | 1084 |
| dd | 非法 | 非法 | 1021 | 非法 |

## 6.2 编程练习

- 1. 该程序需要两个嵌套循环：外层循环逐个选择第一个字符串中的每个字符，内层循环将该字符与第二个字符串中的每个字符进行检查。循环也可以反过来嵌套。

```c
/*
** Find the first occurrence in 'str' of any of the characters in 'chars' and
** return a pointer to that location.  If none are found, or if 'str' or 'chars'
** are NULL pointers, a NULL pointer is returned.
**/

#define NULL  0

char *
find_char( char const *str, char const *chars )
{
    char    *cp;

/*
** Check arguments for NULL
*/
    if( str != NULL && chars != NULL ){

        /*
        ** Look at 'str' one character at a time.
        */
        for( ; *str != '\0'; str++ ){

            /*
            ** Look through 'chars' one at a time for a
            ** match with *str.
            */
            for( cp = chars; *cp != '\0'; cp++ )
                if( *str == *cp )
                    return str;
        }
    }
}

