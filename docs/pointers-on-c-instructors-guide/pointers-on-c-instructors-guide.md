# C 指针 教师指南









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

### 解答 1.1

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

### 解答 1.3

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

### 解答 1.4

longest.c

## 6. 语句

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

### 解答 1.6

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





### 2.2 编程练习

- 9. The answer will vary from system to system, but on a UNIX system `cc main.c list.c report.c` is one command that does the job.

- 10. The answer will vary from system to system, but on a UNIX system you would add `-lparse` to the end of the command.

- 1. The sole purpose of this exercise is to make use of separate compilation, so the hardest thing about this program is accepting that it is as trivial as it sounds. The main program may also be implemented with a loop.

```
/*
** Main program to test the increment and negate functions.
*/
#include <stdio.h>

main( void )
{
    printf( "%d %d\n", increment( 10 ), negate( 10 ) );
    printf( "%d %d\n", increment( 0 ), negate( 0 ) );
    printf( "%d %d\n", increment( -10 ), negate( -10 ) );
}
```

Solution 2.1a main.c

```
/*
** A function to increment a value and return it.
*/
int
increment( int value )
{
    return value + 1;
}
```

Solution 2.1b increment.c

```
/*
** A function to negate a value and return it.
*/
int
negate( int value )
{
    return -value;
}
```

Solution 2.1c negate.c

## 3 数据

### 3.1 问题

Note to instructor: The first few questions ask the students to investigate some behaviors on their own implementation. The answers given describe what the Standard says about each situation; this is far more detailed than students are likely to discover on their own. You may wish to use some of the material in these answers in your presentation.

- 1. Depends; look in `<limits.h>` for the definitions. The location of this include file may vary; on UNIX systems it is typically found in the directory `/usr/include`. For Borland compilers, look in the `include` directory found where the compiler was installed.

- 2. Depends; look in `<float.h>` for the definitions. See above for the location of this file.

- 3. Many compilers will give a warning message. The Standard defines the runtime behavior roughly this way: if the value to be assigned is small enough to fit in the shorter variable, its value is preserved; otherwise, it is implementation dependent. The carefully worded description implies that the implementation may simply discard the high-order bits that don't fit, which on most machines gives the most efficient object code. This is obviously not portable.

- 4. When you compile it, you may get a warning message. The runtime behavior is defined in much the same manner as for integers: If the value fits in the smaller variable, it works; otherwise it is implementation dependent. With floating-point values, though, a value "doesn't fit" only if its exponent is larger than the shorter type can hold. If the exponent fits, there is still the mantissa, which might have more significance than the shorter type can maintain. In this case, the value is replaced with nearest value that can be represented in the shorter variable; it is implementation dependent whether this rounds, truncates, or does something else.

- 5. `enum Change { PENNY = 1, NICKEL = 5, DIME = 10, QUARTER = 25, HALF_DOLLAR = 50, DOLLAR = 100 };`

  Though the problem did not require it, this declaration gives each symbol a value indicating its actual worth. This would facilitate arithmetic on these values.

- 6. Depends on the implementation; consult the documentation.

- 7. It is needed only for characters, and even then only on machines where the default character is unsigned. It is allowed in other contexts (e.g., `signed int`) only for consistency.

- 12. There is no difference.

- 13. The left declaration still does what it previously did, but the statements on the right are in error; you cannot assign to a constant variable.

- 14. True, except when a nested block declares another variable with the same name, which hides the earlier variable and makes it inaccessible from within the nested block.

- 15. False. The only automatic variables are those with block scope, and these cannot ever be accessed by name from other blocks.

- 16. No, that changes its storage class, but not its scope; the answer is still false.

- 17. None is needed.

- 18. No; it still has internal linkage, so every function that comes later in the file may access it.

- 19. `extern int x;`

- 20. Yes; now there is no declaration that will enable you to access x from a different source file.

- 21. Inside: the variable is automatic, it is reinitialized each time the function is called, its scope is limited to the function, it has no linkage. Outside: the variable is static, it is initialized only once before the program begins to run, it has file scope, and external linkage.

- 22. The trick to this one is to realize that function y can be put ahead of x in the file; after that, the rest is straightforward. Watch for assignment statements though; the problem specifies no executable statements in the functions.

- 23. The trick to this one is to realize that function y can be put ahead of x in the file; after that, the rest is straightforward. Watch for assignment statements though; the problem specifies no executable statements in the functions.

```
static char b = 2;

void y( void )
{
}

int a = 1;

void x( void )
{
    int c = 3;
    static float d = 4;
}
```

- 24. There is one error. The declaration of c in line 6 conflicts with the function parameter c. Some compilers have been seen to flag line 24 as an error, saying it conflicts with the declaration in line 20. This should not be an error, as the scope of y from line 20 runs out at line 22, so there is no conflict.

| Name (Line) | Storage Class | Scope | Linkage | Initial Value |
| :--- | :--- | :--- | :--- | :--- |
| w (1) | static | 1–8, 17–31 | internal | 5 |
| x (2) | static | 2–18, 23–31 | external | Note a |
| func1 (4) | – | 4–31 | external | – |
| a (4) | auto | 5–18, 23 | none | Note b |
| b, c (4) | auto | 5–11, 16–23 | none | Note b |
| d (4) | auto | 6–8, 17, 23 | none | garbage |
| e (4) | auto | 6–8, 17–23 | none | 1 |
| d (9) | auto | 9–11, 16 | none | garbage |
| e, w (9) | auto | 9–16 | none | garbage |
| b, c, d (12) | auto | 12–15 | none | garbage |
| y (12) | static | 13–15 | none | 2 |
| a, d, x (19) | register | 19–22 | none | garbage |
| y (19) | static | 20–22 | external | Note a |
| y (24) | static | 24–31 | internal | zero |
| func2 (26) | – | 26–31 | external | – |
| a (26) | auto | 27–31 | none | Note b |
| y (28) | static | 28–31 | Note c | see y (24) |
| z (29) | static | 29–31 | none | zero |

Note a:
If the variable is not initialized in any other declaration, it will have an initial value of zero.

Note b:
The initial value of a function parameter is the argument that was passed when the function was called.

Note c:
The extern keyword doesn't change the linkage of y that was declared in line 24.

### 4.1 问题

- 2. Trick question! There is no “assignment statement” in C. Assignments are done with an expression statement that uses the assignment operator, as in:

```
x = y + z;
```

- 3. Yes, it is legal. This is useful if you need to introduce a temporary variable for the enclosed statements, but wish to restrict access to the variable to only those statements.

- 5. The integers starting at 0 and ending with 9. The value 10 is not printed.

- 6. When there are no initialization or adjustment expressions.

- 7. Despite the indentation, the call to putchar is not in the loop because there are no braces. As a result, the input is not printed, only the checksum. Note that the only thing printed by putchar is the end of file indicator; on most systems, this is not a valid character.

- 8. When the body of the loop must be executed once even if the condition is initially false.

- 10. Either a for or a while may be used, but not a do.

```
int n_blank;
int counter;

scanf( "%d", &n_blank );
for( counter = 0; counter < n_blank;
     counter = counter + 1 ) {
    putchar( '\n' );
}
```

- 11. if ( x < y || a >= b )

```
printf( "WRONG" );
else
    printf( "RIGHT" );
```





13. 注意：更好的解决方案是声明一个这些字符串字面量的数组，如第 8 章所讨论。

```c
switch( which_word ) {
case 1:
    printf( "who" );
    break;
case 2:
    printf( "what" );
    break;
case 3:
    printf( "when" );
    break;
case 4:
    printf( "where" );
    break;
case 5:
    printf( "why" );
    break;
default:
    printf( "don't know" );
    break;
}
```

14. while( hungry() )
    eat_hamburger();

15. do
    eat_hamburger();
while( hungry() );

16. if( precipitating )
    if( temperature < 32 )
        printf( "snowing" );
    else
        printf( "raining" );
else
    if( temperature < 60 )
        printf( "cold" );
    else
        printf( "warm" );

### 4.2 编程练习

2. 这个解决方案利用了这样一个事实：2 是唯一的偶质数。除此之外，它相当简单。

```c
/*
** Compute and print all the prime numbers from 1 to 100.
*/
#include <stdio.h>

int
main()
{
    int     number;
    int     divisor;

    /*
    ** One and two are easy.
    */
    printf( "1\n2\n" ) ;

    /*
    ** No other even numbers are prime; look at the remaining odd ones.
    */
    for( number = 3; number <= 100; number = number + 2 ){
        /*
        ** See if any divisor from 3 up to the number evenly divides the
        ** number.
        */
        for( divisor = 3; divisor < number; divisor = divisor + 2 ){
            if( number % divisor == 0 )
                break;
        }

        /*
        ** If the loop above stopped because the divisor got too big,
        ** we've got a prime.
        */
        if( divisor >= number )
            printf( "%d\n", number );
    }
}
```

3. 程序应查找根本不是三角形的数字：负数和不连线的线段，例如 25、1 和 1。如果它们是尖锐的，还会查找退化三角形，例如 10、6 和 4，这些三角形没有面积，因此实际上只是一条线。程序应使用浮点数，因为三角形的边长没有必须为整数的理由。在尝试分类之前对三个数字进行排序，可以大大简化逻辑。

```c
/**
 * Classify the type of a triangle given the lengths of its sides.
 */
#include <stdio.h>
int
main()
{
    float   a;
    float   b;
    float   c;
    float   temp;

/* Prompt for and read the data. */
/*
printf( "Enter the lengths of the three sides of the triangle: " );
scanf( "%f %f %f", &a, &b, &c );

/*
 * Rearrange the values so that a is the longest and c is the shortest.
 */
if( a < b ) {
    temp = a;
    a = b;
    b = temp;
}

if( a < c ) {
    temp = a;
    a = c;
    c = temp;
}

if( b < c ) {
    temp = b;
    b = c;
    c = temp;
}

/*
 * Now see what kind of triangle it is. Note that if any of the sides
 ** is <= 0 (and we really only have to check the shortest one for this),
 ** or if the two shorter sides together are shorter than the longest
 ** side, it isn't a triangle at all.
 */
if( c <= 0 || b + c < a )
    printf( "Not a triangle.\n" );
else if( a == b && b == c )
    printf( "Equilateral.\n" );
else if( a == b || b == c )
    printf( "Isosceles.\n" );
else
    printf( "Scalene.\n" );
    return EXIT_SUCCESS;
}
```

### 解决方案 4.3 triangle.c

5. 如果使用 gets，LINE_SIZE 只需为 128，因为换行符已被去除。如果他们逐字符读取输入并存储换行符，则必须为 129。将 previous_line 数组初始化为输入的第一行，避免了否则需要的对第一行的特殊情况处理。

```c
/*
 * Print one line from each set of duplicate lines in the standard input.
 */
#include <stdio.h>
#define TRUE 1
#define FALSE 0
#define LINE_SIZE 129
main()
{
 char input[LINE_SIZE], previous_line[LINE_SIZE];
 int printed_from_group = FALSE;
 if( gets( previous_line ) != NULL ){
 while( gets( input ) != NULL){
 if( strcmp( input, previous_line ) != 0 ){
 if( printed_from_group == FALSE );
 strcpy( previous_line, input );
 }
 else if( !printed_from_group ){
 printed_from_group = TRUE;
 printf( "%s\n", input );
 }
 }
 }
}
```

### 解决方案 4.5 pr_dup.c

6. 必须逐字符查找以到达起始位置，以确保它没有超过字符串的末尾。

```c
/*
 ** Extract the specified substring from the string in src.
 */
int
substr( char dst[], char src[], int start, int len )
{
    int    srcindex;
    int    dstindex;

    dstindex = 0;

    if( start >= 0 && len > 0 ){
        /*
         ** Advance srcindex to right spot to begin, but stop if we reach
         ** the terminating NULL byte.
         */
        for( srcindex = 0;
             srcindex < start && src[srcindex] != '\0';
             srcindex += 1 )
            ;

        /*
         ** Copy the desired number of characters, but stop at the NULL if
         ** we reach it first.
         */
        while( len > 0 && src[srcindex] != '\0' ){
            dst[dstindex] = src[srcindex];
            dstindex += 1;
            srcindex += 1;
            len -= 1;
        }
    }

    /*
     ** Null-terminate the destination.
     */
    dst[dstindex] = '\0';
    return dstindex;
}
```

- 7. 注意那些检查空格但不检查制表符的解决方案。

  这个解决方案使用指针实现，但也可以轻松使用下标来完成。使用 ++ 使代码更紧凑，但更难阅读。其方法是在字符串中保留两个指针：一个用于获取字符，另一个用于写入字符。当遇到空白字符时，源指针前进，但目标指针不前进。该过程持续到源中到达 NULL 字节。然后终止目标字符串。

  注意，覆盖字符串是可以的，因为目标字符串永远不会比原来更长。

```c
/*
** Shrink runs of white space in the given string to a single space.
*/
#define NUL '\0'

void
deblank( char *string )
{
    char    *dest;
    char    *src;
    int     ch;

/*
** Set source and destination pointers to beginning of the string, then
** move to 2nd character in string.
*/
    src = string;
    dest = string++;

/*
** Examine each character from the source string.
*/
    while( ( ch = *src++ ) != NUL ){
        if( is_white( ch ) ) {
/*
** We found white space. If we're at the beginning of
** the string OR the previous char in the dest is not
** white space, store a blank.
*/
        if( src == string || !is_white( dest[-1] ) )
            *dest++ = ' ';
        }
    else {
        /*
        ** Not white space: just store it.
        */
        *dest++ = ch;
        }
    }
    *dest = NUL;
}

int
is_white( int ch )
{
    return ch == ' ' || ch == '\t' || ch == '\v' || ch == '\f' || ch == '\n'
        || ch == '\r';
}
```

### 5.1 问题

- 1. 强制转换应用于除法的结果，并且因为两个操作数都是整数，所以执行截断整数除法。因此值为 2.0。如果要执行浮点除法，请改用此表达式：

```c
(float)25 / 10
```

同样的规则适用于其他整数表达式。

- 3. 它们在编程设备控制器时经常用于设置或测试特定位置中的特定位。如果有人想出其他好答案，请发邮件给我 kar@cs.rit.edu！

- 5. 注意括号实际上不是必需的，因为 && 运算符的更高优先级已经给出了这个结果。

```c
leap_year = year % 400 == 0 ||
( year % 100 != 0 && year % 4 == 0 );
```

- 7. 它打印 "在范围内"。这是因为 1 <= a 为真且求值为 1；然后表达式测试 1 < 10，这也是真的。

这是合法的，但不像表面上那样工作。这是新程序员的一个潜在陷阱，但来自其他语言的人通常不会犯这个错误，因为在其他语言中这是不合法的。

- 8. for( a = f1( x );
     b = f2( x + a ), c = f3( a, b ), c > 0;
     a = f1( ++x ) ) {
     statements
     }

- 9. 不，如果数组包含非零值且恰好总和为零，则会失败。

- 10. a. -25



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

### 5.2 编程练习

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

### 解决方案 5.4b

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

### 6.1 问题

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

### 6.2 编程练习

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



} 
 } 
 return NULL; 
 }

### 解决方案 6.1

findchar.c

内层循环也可以这样写：

```
for( cp = chars; *cp != '\0' ; ) 
 if( *str == *cp++ ) 
 return str;
```

- 2. 为了清晰起见，此解决方案包含两个函数。由于它只被调用一次，match 函数也可以写成内联。

```
/*
 ** If the string "substr" appears in "str", delete it.
 */
 #define NULLL 0 /* null pointer */
 #define NULL '\0' /* null byte */
 #define TRUE 1
 #define FALSE 0

 /*
 ** See if the substring beginning at 'str' matches the string 'want'. If
 ** so, return a pointer to the first character in 'str' after the match.
 */
 char *
 match( char *str, char *want )
 {
 /*
 ** Keep looking while there are more characters in 'want'. We fall out
 ** of the loop if we get a match.
 */
 while( *want != NULL )
 if( *str++ != *want++ )
 return NULL;

 return str;
 }

 int
 del_substr( char *str, char const *substr )
 {
 char *next;

 /*
 ** Look through the string for the first occurrence of the substring.
 */
while( *str != NULL ){
    next = match( str, substr );
    if( next != NULL )
        break;
    str++;
}

/*
** If we reached the end of the string, then the substring was not
** found.
*/
if( *str == NULL )
    return FALSE;

/*
** Delete the substring by copying the bytes after it over the bytes of
** the substring itself.
*/
while( *str++ = *next++ )
    ;
return TRUE;
```

Solution 6.2 delsubst.c

- 4. 此解决方案使用提示来消除数组中的所有偶数。

```
/*
** Sieve of Eratosthenes -- compute prime numbers using an array.
*/
#include <stdio.h>
#define SIZE 1000
#define TRUE 1
#define FALSE 0
int
main()
{
    char   sieve[ SIZE ];   /* the sieve */
    char  *sp;              /* pointer to access the sieve */
    int    number;          /* number we're computing */
    /*
    ** Set the entire sieve to TRUE.
    */
    for( sp = sieve; sp < &sieve[ SIZE ]; )
        *sp++ = TRUE;

/** Process each number from 3 to as many as the sieve holds. (Note: the
** loop is terminated from inside.)
*/
for( number = 3 ; number += 2 ) {
    /**
    * Set the pointer to the proper element in the sieve, and stop
    * the loop if we've gone too far.
    */
    sp = &sieve[ 0 ] + ( number - 3 ) / 2;
    if( sp >= &sieve[ SIZE ] )
        break;

    /**
    * Now advance the pointer by multiples of the number and set
    * each subsequent entry FALSE.
    */
    while( sp += number, sp < &sieve[ SIZE ] )
        *sp = FALSE;
}

/**
* Go through the entire sieve now and print the numbers corresponding
* to the locations that remain TRUE.
*/
printf( "2\n" );
for( number = 3, sp = &sieve[ 0 ];
    sp < &sieve[ SIZE ];
    number += 2, sp++ )
    if( *sp )
        printf( "%d\n", number );
}
return EXIT_SUCCESS;
}
```

### 解决方案 6.4

- 5. 此程序也只计算奇数，因此位数组的大小仅为原本的一半。请注意在 SIZE 的声明中使用 CHAR_BIT 以获取每个字符的位数。在此声明中加一，可确保即使所需位数不能被 CHAR_BIT 整除，数组中也有足够的字符。最初将整个数组设置为 TRUE 的循环本可以逐位完成，但逐字节完成更快。如果将数组声明为整数，速度会更快，但是在调用位数组函数时，您将不得不将参数强制转换为字符指针。

```
/*
** Sieve of Eratosthenes -- compute prime numbers using a bit array.
*/
#include <stdio.h>
#include <stdlib.h>
```

### 解决方案 6.5

```c
#include <limits.h>
#include "bitarray.h"

/*
**
** An optimization that was not described in the problem statement: 2 is
** the only even number that is prime, so to save space and time the bit
** array only represents the odd values.
*/

/*
** MAX_VALUE is the largest number in our "list".
**
** MAX_BIT_NUMBER is the bit number corresponding to MAX_VALUE, considering
** that we only keep bits to represent the odd numbers starting with 3.
**
** SIZE is the number of characters needed to get enough bits.
*/
#define MAX_VALUE 10000
#define MAX_BIT_NUMBER ( ( MAX_VALUE - 3 ) / 2 )
#define SIZE ( MAX_BIT_NUMBER / CHAR_BIT + 1 )

int
main()
{
    char sieve[ SIZE ]; /* the sieve */
    int number; /* number we're computing */
    int bit_number; /* corresponding bit in the sieve */
    char *sp; /* for initializing the array */

    /*
    **
    ** Set the entire sieve to TRUE.
    */
    for( sp = sieve; sp < &sieve[ SIZE ]; )
        *sp++ = 0xff;

    /*
    ** Process each number from 3 to as many as the sieve holds.
    */
    for( number = 3; number <= MAX_VALUE; number += 2 ){
        /*
        ** Compute bit number corresponding to this number.
        */
        bit_number = ( number - 3 ) / 2;

        /*
        ** An optimization that was not described in the problem
        ** statement: If the bit for this value was already cleared by
        ** an earlier number, then skip it -- all of its multiples will
        ** have been cleared, too.
        */
        if( !test_bit( sieve, bit_number ) )
            continue;

/*
 ** Now advance the pointer by multiples of the number and set
 ** each subsequent entry FALSE.  Note that we advance by
 ** "number" rather than "number / 2" in order to skip the even
 ** numbers that aren't represented in the bit array.
 */
while ( ( bit_number += number ) <= MAX_BIT_NUMBER )
    clear_bit( sieve, bit_number );
}

/*
 ** Go through the entire sieve now, and print the numbers corresponding
 ** to the locations that remain TRUE.
 */
printf( "2\n" );
for ( bit_number = 0, number = 3;
      number <= MAX_VALUE;
      bit_number += 1, number += 2 )
    if ( test_bit( sieve, bit_number ) )
        printf( "%d\n", number );

return EXIT_SUCCESS;
}
```

Solution 6.5 sieve2.c

- 6. 对程序所需的更改很小：不打印素数，而是对其进行计数。

```
/*
 ** Go through the entire sieve now and count how many primes there are
 ** per thousand numbers.
 */
n_primes = 1;
limit = 1000;

for ( bit_number = 0, number = 3;
      number <= MAX_VALUE;
      bit_number += 1, number += 2 ) {
    if ( number > limit ) {
        printf( "%d-%d: %d\n", limit - 1000, limit, n_primes );
        n_primes = 0;
        limit += 1000;
    }
    if ( test_bit( sieve, bit_number ) )
        n_primes += 1;
}
printf( "%d-%d: %d\n", limit - 1000, limit, n_primes );
```

Solution 6.6 s3_frag.c

统计小于 1,000,000 的素数得出以下结果：

| 数字范围 | 每千个数字的平均素数个数 |
|---|---|
| 0–100,000 | 95.92 |
| 100,000–200,000 | 83.92 |
| 200,000–300,000 | 80.13 |
| 300,000–400,000 | 78.63 |
| 400,000–500,000 | 77.78 |
| 500,000–600,000 | 75.6 |
| 600,000–700,000 | 74.45 |
| 700,000–800,000 | 74.08 |
| 800,000–900,000 | 73.23 |
| 900,000–1,000,000 | 72.24 |

每千个数字的素数个数在减少，但减少得越来越慢。这一趋势至少持续到十亿：

| 数字范围 | 每千个数字的平均素数个数 |
|---|---|
| 1,000,000–2,000,000 | 70.435 |
| 2,000,000–3,000,000 | 67.883 |
| 3,000,000–4,000,000 | 66.33 |
| 4,000,000–5,000,000 | 65.367 |
| 5,000,000–6,000,000 | 64.336 |
| 6,000,000–7,000,000 | 63.799 |
| 7,000,000–8,000,000 | 63.129 |
| 8,000,000–9,000,000 | 62.712 |
| 9,000,000–10,000,000 | 62.09 |
| 10,000,000–20,000,000 | 60.603 |
| 20,000,000–30,000,000 | 58.725 |
| 30,000,000–40,000,000 | 57.579 |
| 40,000,000–50,000,000 | 56.748 |
| 50,000,000–60,000,000 | 56.098 |
| 60,000,000–70,000,000 | 55.595 |
| 70,000,000–80,000,000 | 55.132 |
| 80,000,000–90,000,000 | 54.757 |
| 90,000,000–100,000,000 | 54.45 |
| 100,000,000–200,000,000 | 53.175 |
| 200,000,000–300,000,000 | 51.734 |
| 300,000,000–400,000,000 | 50.84 |
| 400,000,000–500,000,000 | 50.195 |
| 500,000,000–600,000,000 | 49.688 |
| 600,000,000–700,000,000 | 49.292 |
| 700,000,000–800,000,000 | 48.932 |
| 800,000,000–900,000,000 | 48.63 |
| 900,000,000–1,000,000,000 | 48.383 |

计算如此大的素数需要一个 62.5 兆字节的位数组。除非您的系统有这么多内存，否则当操作系统频繁交换内存页面时，程序性能会下降。可以通过反复运行外层循环来提高速度，每次只修改能放入物理内存的数组部分。





### 7.1 问题

- 2. 一个优点是它允许你偷懒；需要编写的代码更少。其他后果，例如能够用错误数量或类型的参数调用函数，都是缺点。

- 3. 该值将转换为函数指定的类型。标准指出，这与将该值赋给该类型的变量相同。

- 4. 这不被允许；编译器应给出错误消息。

- 5. 返回的值被解释为整数。

- 6. 参数值被解释为形式参数的类型，而不是其实际类型。

- 9. a. 在多个源文件中使用 #include 比复制原型更容易。
- b. 原型本身只有一个副本。
- c. 在定义函数的文件中 #include 原型可确保它们匹配。

- 10. 该序列确实与斐波那契数相关：每个计数是前两个计数之和加一。以下是请求的值，以及一些额外的计数，以显示递归函数实际上有多糟糕。

| 斐波那契(n) | 调用次数 |
| --- | --- |
| 1 | 1 |
| 2 | 1 |
| 3 | 3 |
| 4 | 5 |
| 5 | 9 |
| 6 | 15 |
| 7 | 25 |
| 8 | 41 |
| 9 | 67 |
| 10 | 109 |
| 11 | 177 |
| 15 | 1,219 |
| 20 | 13,529 |
| 25 | 150,049 |
| 30 | 1,664,079 |
| 40 | 204,668,309 |
| 50 | 25,172,538,049 |
| 75 | 4,222,970,155,995,099 |
| 100 | 708,449,896,358,523,830,149 |

### 7.2 编程练习

- 2. 另一个简单的递归练习。

```
/*
** Return the greatest common divisor of the arguments m and n (recursively).
*/
int
gcd( int m, int n )
{
	int	r;

	if( m <= 0 || n <= 0 )
		return 0;

	r = m % n;
	return r > 0 ? gcd( n , r ) : n;
}
```

然而，这是尾递归，因此这里是一个迭代解决方案：

```
/*
** Return the greatest common divisor of the arguments m and n (iteratively).
*/
int
gcd( int m, int n )
{
	int	r;

	if( m <= 0 || n <= 0 )
		return 0;

	do {
		r = m % n;
		m = n;
		n = r;
	} while( r > 0 );
	return m;
}
```

### 解答 7.2b

4. 这个问题很有趣，因为参数列表是自终止的，该问题不需要任何命名参数，但 `stdarg` 宏需要。要注意完全没有参数的极限情况。

```
/*
** Return the largest value from the argument list. The list is terminated by a
** negative value.
*/
#include <stdarg.h>
int
max_list( int first_arg, ... )
{
	va_list var_arg;
	int max = 0;
	/* Get the first arg if there is one and save it as the max.
	*/
	if( first_arg > 0 ) {
		int this_arg;
		max = first_arg;
		/* Get the remaining arguments and save each one if it is
		** greater than the current max.
		*/
		va_start( var_arg, first_arg );
		while( ( this_arg = va_arg( var_arg, int ) ) >= 0 )
			if( this_arg > max )
				max = this_arg;
		va_end( var_arg );
	}
	return max;
}
```

### 解答 7.4

5. 即使是精简版，这也很雄心勃勃，主要是因为涉及解析格式字符串的概念。此解决方案选择忽略未定义的格式代码。switch 语句中的测试会处理以 % 结尾的格式字符串。

```
/*
 ** Bare-bones printf function: handles the %d, %f, %s, and %c format codes.
 */
#include <stdarg.h>

void
printf( char *format, ... )
{
    va_list arg;
    char    ch;
    char    *str;

    va_start( arg, format );

    /*
     ** Get the format characters one by one.
     */
    while( ( ch = *format++ ) != '\0' ) {
        if( ch != '%' ) {
            /*
             ** Not a format code -- print the character verbatim.
             */
            putchar( ch );
            continue;
        }

        /*
         ** We got a % -- now get the format code and use it to format
         ** the next argument.
         */
        switch( *format != '\0' ? *format++ : '\0' ) {
        case 'd':
            print_integer( va_arg( arg, int ) );
            break;

        case 'f':
            print_float( va_arg( arg, float ) );
            break;

        case 'c':
            putchar( va_arg( arg, int ) );
            break;

        case 's':
            str = va_arg( arg, char * );
            while( *str != '\0' )
                putchar( *str++ );
            break;
        }
    }
}
```

6. 能够灵活选择如何打印具有多个合法输出的值，这很方便！此解决方案使用递归辅助函数来完成工作。大小表是针对 32 位机器的，对于整数更大的机器需要扩展。要求调用者提供足够大的缓冲区并不为过，因为输出的最大可能长度很容易计算。

```
/*
 * Convert a numeric value to words.
 */
static char *digits[] = {
    "", "ONE ", "TWO ", "THREE ", "FOUR ", "FIVE ", "SIX ", "SEVEN ",
    "EIGHT ", "NINE ", "TEN ", "ELEVEN ", "TWELVE ", "THIRTEEN ",
    "FOURTEEN ", "FIFTEEN ", "SIXTEEN ", "SEVENTEEN ", "EIGHTEEN ",
    "NINETEEN "
};

static char *tens[] = {
    "", "", "TWENTY ", "THIRTY ", "FORTY ", "FIFTY ", "SIXTY ", "SEVENTY ",
    "EIGHTY ", "NINETY "
};

static char *magnitudes[] = {
    "", "THOUSAND ", "MILLION ", "BILLION "
};

/*
 * Convert the last 3-digit group of amount to words. Amount is the value
 * to be converted, buffer is where to put the words, and magnitude is the
 * name of the 3-digit group we're working on.
 */
static void
do_one_group( unsigned int amount, char *buffer, char **magnitude )
{
    int     value;

/*
 * Get all the digits beyond the last three. If we have any value
 * there, process those digits first. Note that they are in the next
 * magnitude
 */
    value = amount / 1000;
    if ( value > 0 )
        do_one_group( value, buffer, magnitude + 1 );

/*
 * Now process this group of digits. Any hundreds?
 */
    amount %= 1000;
    value = amount / 100;
    if ( value > 0 ) {
        strcat( buffer, digits[ value ] );
        strcat( buffer, "HUNDRED " );
    }
/*
** Now do the rest of the value. If less than 20, treat it as a single
** digit to get the teens names.
*/
    value = amount % 100;
    if( value >= 20 ) {
/*
** Greater than 20. Do a tens name and leave the units to be
** printed next.
*/
        strcat( buffer, tens[ value / 10 ] );
        value %= 10;
    }
    if( value > 0 )
        strcat( buffer, digits[ value ] );
/*
** If we had any value in this group at all, print the magnitude.
*/
    if( amount > 0 )
        strcat( buffer, *magnitude );
}

void
written_amount( unsigned int amount, char *buffer )
{
    if( amount == 0 ) {
/*
** Special case for zero.
*/
        strcpy( buffer, "ZERO " );
    }
    else {
/*
** Store an empty string in the buffer, then begin.
*/
        *buffer = '\0';
        do_one_group( amount, buffer, magnitudes );
    }
}
```

### 8.1 问题

- 2. 不，第二个与 array[i] + j 相同，因为运算符的优先级。

- 3. 该赋值是非法的，因为它试图计算的指针位于数组左端之外；出于此原因应避免使用此技术。尽管如此，它在大多数机器上仍然有效。

- 4. 
```
char    buffer[SIZE];
char    *front, *rear;
...
front = buffer;
rear = buffer + strlen( buffer ) - 1;
while( front < rear ){
    if( *front != *rear )
        break;
    front++;
    rear--;
}
if( front >= rear ){
    printf( "It is a palindrome\n" );
}
```

- 这个问题有点像陷阱！如果你试图这样搞花哨：
```
if ( *front++ != *rear-- )
    break;
```

- 程序可能会失败，因为循环结束后的测试不再有效。这是围绕“经验丰富的 C 程序员对指针循环几乎不会有困难”这一说法的讨论的一个好例子。

- 6. 这取决于机器。面向 80x86 家族的 Borland C++ 产生的结果与文中所示的 68000 代码类似。有些 RISC 机器使用 try1 比使用 try5 产生更好的代码；这是因为 RISC 架构不实现 *x++ 表达式所利用的花哨寻址模式。





7. 这完全取决于所使用的特定机器和编译器。

```c
int coin_values[] = { 1, 5, 10, 25, 50, 100 };
```

10. 对于双字节元素，四行中的每一行占用四个字节。

| 表达式 | 值 |
| --- | --- |
| array | 1000 |
| array + 2 | 1008 |
| array[3] | 1012 |
| array[2] - 1 | 1006 |
| array[1] [2] | 1008 |
| array[2] [0] | 1008 |

11. 这个练习很枯燥，但并不真正困难。

| 表达式 | 值 | x 的类型 |
| --- | --- | --- |
| array | 1000 | int (*x)[2][3][6]; |
| array + 2 | 1288 | int (*x)[2][3][6]; |
| array[3] | 1432 | int (*x)[2][3][6]; |
| array[2] - 1 | 1216 | int (*x)[3][6]; |
| array[1] [2] | 1360 | int (*x)[6]; |
| array[1] [0] + 1 | 1168 | int (*x)[6]; |
| array[1] [0] [2] | 1192 | int *x; |
| array[0] [1] [0] + 2 | 1080 | int *x; |
| array[3] [1] [2] [5] | 无法确定 | int x; |
| sarray[3] [1] [2] [5] | 1572 | int *x; |

| 表达式 | 下标表达式 |
| --- | --- |
| *array | array[0] |
| *( array + 2 ) | array[2] |
| *( array + 1 ) + 4 | array[1] + 4 |
| *( *( array + 1 ) + 4 ) | array[1][4] |
| *( *( *( array + 3 ) + 4 ) + 1 ) + 2 | array[3][1][2] |
| *( *( *array + 1 ) + 2 ) | array[0][1][2] |
| *( **array + 2 ) | array[0][0][2] |
| *( *array + 1 ) | array[0][1][0] |
| ***array | array[0][0][0] |

14. 如果 i 被声明为指向整数的指针，则没有错误。

15. 第二种更合理。如果 which 超出范围，将其用作下标可能会导致程序崩溃。

16. 存在几个差异。作为参数，array1 实际上是一个指针变量；它指向作为实际参数传递的数组，其值可以由函数更改。此函数中未为该数组分配空间，并且无法保证实际传递的参数具有十个元素。

另一方面，array2 是一个指针常量，因此其值不能更改。它指向此函数中为十个整数分配的空间。

18. 有两种方法：

```c
void function( int array[][2][5] );
```

```c
void function( int (*array)[2][5] );
```

第二个和第三个大小不能省略，否则编译器将不知道每个维度有多大。第一个大小可以省略，因为下标计算不依赖于它。

从技术上讲，还有数百万种其他方法——只需为第一个大小给出任意整数。该值被忽略，因此它们都有相同的效果。不过，这并不十分有用。

- 19. 只需向其追加一个空字符串。然后可以这样检查表的末尾：

```c
for( kwp = keyword_table; **kwp != '\0'; kwp++ )
```

### 8.2 编程练习

- 1. 关键在于初始化应静态完成，而非使用赋值语句。这意味着数组必须位于静态内存中，尽管问题并未明确说明这一点。

此外，问题故意避免指定任何下标为零的位置。这只是测试学生是否记得下标从零开始。

下面的解决方案利用不完全初始化来避免显式输入每个值。

```c
unsigned char char_values[3][6][4][5] = {
{ /* 0 */
{ /* 0,0 */
{ 0 },
}
},
{ /* 1 */
{ /* 1,0 */
{ 0 }
},
{ /* 1,1 */
{ 0 },
{ 0 }, }
},
{ /* 1,2 */
{ 0 },
{ 0 },
{ 0, 0, 0, 'A' },
{ 0, 0, 0, 0, 'X' }
},
{ /* 1,3 */
{ 0 },
{ 0 },
{ 0, 0, 0, 0363 }
},
{ /* 1,4 */
{ 0 },
{ 0 },
{ 0, 0, 0, '\n' }
},
{ /* 2 */
{ /* 2,0 */
{ 0 }
},
{ /* 2,1 */
{ 0 },
{ 0, 0, 0320 }
},
{ /* 2,2 */
{ 0 },
{ 0, '0' },
{ 0, 0, '\'', },
{ 0, '\121' }
},
{ /* 2,3 */
{ 0 }
},
{ /* 2,4 */
{ 0 },
{ 0 },
{ 0 },
{ 0, '3', 3 }
},
{ /* 2,5 */
{ 0 },
{ 0 },
{ 0 },
{ 0, 0, 0, 0, '}' }
}
},
};
```

### 解决方案 8.1 arr_init.c

3. 这个问题很简单，因为参数必须是特定大小。测试零或一很简单，尽管可能不太明显。

```c
/*
** Test a 10 by 10 matrix to see if it is an identity matrix.
*/

#define FALSE 0
#define TRUE 1

int
identity_matrix( int matrix[10][10] )
{
    int row;
    int column;

    /**
     * Go through each of the matrix elements.
     */
    for( row = 0; row < 10; row += 1 ) {
        for( column = 0; column < 10; column += 1 ) {
            /**
             * If the row number is equal to the column number, the
             * value should be 1, else 0.
             */
            if( matrix[ row ][ column ] != ( row == column ) )
                return FALSE;
        }
    }
    return TRUE;
}
```

### 解决方案 8.3 identity1.c

4. 数组元素的存储顺序允许指向整数的指针顺序遍历元素。单独的计数器跟踪行和列，使用提供的 size 参数。请注意，无法检查矩阵是否实际为第二个参数指示的大小。

```c
/**
 * Test a square matrix to see if it is an identity matrix.
 */
#define FALSE 0
#define TRUE 1

int identity_matrix( int *matrix, int size )
{
    int row;
    int column;

    /**
     * Go through each of the matrix elements.
     */
    for( row = 0; row < size; row += 1 ) {
        for( column = 0; column < size; column += 1 ) {
            /**
             * If the row number is equal to the column number, the
             * value should be 1, else 0.
             */
            if( *matrix++ != ( row == column ) )
                return FALSE;
        }
    }
    return TRUE;
}
```

解决方案 8.4 继续 ...

### 解决方案 8.4 identity2.c

6. 如果你有某种方法让学生以电子方式提交他们的程序，那么为编写小于某个阈值的程序给予奖励分数，会给学生强大的动力去编写紧凑的代码。

```c
/*
 ** Compute an array offset from a set of subscripts and dimension information.
 */
#include <stdarg.h>
#define reg register

int
array_offset( reg int *arrayinfo, ... )
{
    reg int ndim,
    reg int offset,
    reg int hi, lo;
    reg int i;
    int s[10];
    va_list subscripts;

    /* Check the number of dimensions. */
    /*
    ndim = *arrayinfo++;
    if( ndim >= 1 && ndim <= 10 ){

    /*
     ** Copy the subscript values to an array.
     */
    va_start( subscripts, arrayinfo );
    for( i = 0; i < ndim; i++ )
    s[i] = va_arg( subscripts, int );
    va_end( subscripts );

    /*
     ** Compute the offset one dimension at a time.
     */
    offset = 0;
    for( i = 0; ndim; ndim--, i++ ){
    /*
     ** Get the limits for the next subscript.
     */
    lo = *arrayinfo++;
    hi = *arrayinfo++;

    /*
     ** Note that it is not necessary to test for hi < lo
     ** because if this is true, then at least one of the
     ** tests below will fail.
     */
    if( s[i] < lo || s[i] > hi )
        return -1;

    /*
     ** Compute the offset.
     */
    offset *= hi - lo + 1;
    offset += s[i] - lo;

    return offset;
}
return -1;
}
```

### 解决方案 8.6 subscr1.c

7. 这个函数与前一个非常相似，只是下标必须从右到左处理。

```c
/*
 ** Compute an array offset from a set of subscripts and dimension information.
 */

#include <stdarg.h>
#define reg register

int
array_offset2( reg int *arrayinfo, ... )
{
    reg int ndim;
    reg int hi;
    reg int offset;
    reg int lo;
    reg int *sp;
    int s[10];
    va_list subscripts;

    /*
     ** Check number of dimensions
     */
    ndim = *arrayinfo++;
    if( ndim >= 1 && ndim <= 10 ){

        /*
         ** Copy subscripts to array
         */
    va_start( subscripts, arrayinfo );
    for( offset = 0; offset < ndim; offset += 1 )
        s[offset] = va_arg( subscripts, int );
    va_end( subscripts );

    /**
    ** Compute offset, starting with last subscript and working back
    ** towards the first.
    */
    offset = 0;
    arrayinfo += ndim * 2;
    sp = s + ndim;
    while( ndim-- >= 1 ) {
    /**
    ** Get the limits for the next subscript.
    */
    hi = *--arrayinfo;
    lo = *--arrayinfo;

    /**
    ** Note that it is not necessary to test for hi < lo
    ** because if this is true, then at least one of the
    ** tests below will fail.
    */
    if( *--sp > hi || *sp < lo ) {
        return -1;
    }

    /**
    ** Compute the offset.
    */
    offset *= hi - lo + 1;
    offset += *sp - lo;
    }
    return offset;
}
return -1;
}
```

### 解决方案 8.7 subscr2.c

8. 有 92 个有效解。使程序简单的关键是将功能分离到不同的函数中。冲突搜索仅限于有皇后的那些行，如注释所述。这样做消除了大约 3/8 的工作量。

```c
/*
** Solve the Eight Queens Problem.
*/
#include <stdio.h>
#define TRUE 1
```

### 解决方案 8.8





```c
#define FALSE 0

/*
 ** The chessboard. If an element is TRUE, there is a queen on that square;
 ** if FALSE, no queen.
 */
int board[8][8];

/*
 ** print_board
 **
 ** Print out a valid solution.
 */
void
print_board()
{
    int     row;
    int     column;
    static int  n_solutions;

    n_solutions += 1;
    printf( "Solution #%d:\n", n_solutions );

    for( row = 0; row < 8; row++ ) {
        for( column = 0; column < 8; column++ ) {
            if ( board[ row ][ column ] )
                printf( " Q" );
            else    printf( " +" );
        }
        putchar( '\n' );
    }
    putchar( '\n' );
}

/*
 ** conflicts
 **
 ** Check the board for conflicts with the queen that was just placed.
 ** NOTE: because the queens are placed in the rows in order, there is no
 ** need to look at rows below the current one as there are no queens there!
 */
int
conflicts( int row, int column )
{
    int     i;

    for( i = 1; i < 8; i++ ) {
        /*
         ** Check up, left, and right. (Don't have to check down; no
         ** queens in those rows yet!)
         */
        if( row - i >= 0 && board[ row - i ][ column ] )
            return TRUE;
        if( column - i >= 0 && board[ row ][ column - i ] )
            return TRUE;
        if( column + i < 8 && board[ row ][ column + i ] )
            return TRUE;

        /**
        ** Check the diagonals: up and left, up and right. (Don't have
        ** to check down; no queens there yet!)
        */
        if( row - i >= 0 && column - i >= 0
            && board[ row - i ][ column - i ] )
            return TRUE;
        if( row - i >= 0 && column + i < 8
            && board[ row - i ][ column + i ] )
            return TRUE;
    }

    /**
    ** If we get this far, there were no conflicts!
    */
    return FALSE;
}

/**
** place_queen
**
** Try to place a queen in each column of the given row.
*/
void
place_queen( int row )
{
    int      column;
/**
** Try each column, one by one.
*/
    for( column = 0; column < 8; column++ ){
        board[ row ][ column ] = TRUE;
    }
/**
** See if this queen can attack any of the others (don't need to
** check this for the first queen!).
*/
    if( row == 0 || !conflicts( row, column ) )
        /**
        ** No conflicts -- if we're not yet done, place the next
        ** queen recursively. If done, print the solution!
        */
        if( row < 7 )
            place_queen( row + 1 );
        else   print_board();

    /*
    ** Remove the queen from this position.
    */
    board[ row ][ column ] = FALSE;
}
int
main()
{
   place_queen( 0 );
   return EXIT_SUCCESS;
}
```

### 解答 8.8

### 8queens.c

## 字符串、字符和字节

### 9.1 问题

- 2. 这样做更合适，因为字符串的长度不可能为负数。此外，使用无符号值可以表示更长的字符串长度（在有符号数量中这些长度将为负数）。这样做不太合适，因为涉及无符号表达式的运算可能会产生意外结果。能够报告更长字符串长度的“优势”只有在极少数情况下才有价值：在具有 16 位整数的机器上，仅当字符串长度超过 32,767 个字符时才需要；在具有 32 位整数的机器上，仅当字符串长度超过 2,147,483,647 个字节时才需要（这种情况确实很少见）。

- 3. 是的，随后的连接操作可以更高效地完成，因为不需要重复查找字符串末尾的工作。

- 5. 仅当数组中的最后一个字符已经是 NUL 时才行。字符串必须以 NUL 字节结尾，而 `strcpy` 不保证会发生这种情况。但是，该语句不允许 `strncpy` 更改数组中的最后一个位置，因此如果该位置包含 NUL 字节（无论是通过赋值还是通过静态变量的默认初始化），那么结果将是一个字符串。

- 6. 首先，前者无论使用何种字符集都能工作。后者适用于 ASCII 字符集，但会在 EBCDIC 字符集中失败。其次，无论是否更改了区域设置，前者都能正常工作；后者可能不行。

- 7. 主要是消除对 `islower` 的测试：这是不必要的，因为 `toupper` 已经包含这样的测试。之后，可以通过保存正在处理的字符的副本，使循环更高效（但不更简单！），如下所示：

```
register int ch;
...
for( pstring = message; ( ch = *pstring ) != '\0'; ){
    *pstring++ = toupper( ch );
}
```

### 9.2 编程练习

1. 这是一个相当简单的程序，但包含大量相似的代码序列。第 13 章中的一个相关问题解决了这个问题。

```
/*
** Compute the percentage of characters read from the standard input that are in
** each of several character categories.
*/
#include <stdlib.h>
#include <stdio.h>
#include <ctype.h>

int     n_ctrl;
int     n_space;
int     n_digit;
int     n_lower;
int     n_upper;
int     n_punct;
int     n_nprint;
int     total;

int
main()
{
    int     ch;
    int     category;

/*  Read and process each character
*/
    while( (ch = getchar()) != EOF ){
        total += 1;

/*  Call each of the test functions with this char; if true,
** increment the associated counter.
*/
    if( iscntrl( ch ) )
        n_ctrl += 1;
    if( isspace( ch ) )
        n_space += 1;
    if( isdigit( ch ) )
        n_digit += 1;
    if( islower( ch ) )
        n_lower += 1;
    if( isupper( ch ) )
        n_upper += 1;
    if( ispunct( ch ) )
        n_punct += 1;
    if( !isprint( ch ) )
        n_nprint += 1;
}
/**
 * Print the results
 */
/* if total == 0 )
   printf( "No characters in the input!\n" );
else {
   printf( "%3.0f%% %s control characters\n",
           n_ctrl * 100.0 / total );
   printf( "%3.0f%% %s whitespace characters\n",
           n_space * 100.0 / total );
   printf( "%3.0f%% %s digit characters\n",
           n_digit * 100.0 / total );
   printf( "%3.0f%% %s lower case characters\n",
           n_lower * 100.0 / total );
   printf( "%3.0f%% %s upper case characters\n",
           n_upper * 100.0 / total );
   printf( "%3.0f%% %s punctuation characters\n",
           n_punct * 100.0 / total );
   printf( "%3.0f%% %s non-printable characters\n",
           n_nprint * 100.0 / total );
}
return EXIT_SUCCESS;
}
```

3. 为了完成本题要求，必须知道目标数组的大小。问题没有明确说明这一点，但无法避免。另外，请确保函数返回其第一个参数，这是“类似于 `strcpy`”规范所要求的。

```
/**
 * Safe string copy.
 */
#include <string.h>

char *
my_strcpy( char *dst, char const *src, int size )
{
   strncpy( dst, src, size );
   dst[ size - 1 ] = '\0';

   return dst;
}
```

4. 同样，必须知道目标数组的大小，并且必须返回第一个参数。请注意，尝试确定第一个参数中现有字符串的长度存在危险：如果它不是以 NULL 字节结尾，那么 `strlen` 将越过数组末尾查找一个。函数后面的逻辑正确地处理了这种情况，但仍有失控的 `strlen` 导致程序崩溃的可能性。出于这个原因，此解答使用了问题一中的 `my_strlen` 函数。

还要注意，`my_strlen` 返回的值被强制转换为整数；这防止减法结果被提升为无符号类型。

```
/*
** Safe string concatenation.
**
*/

#include <string.h>
#include "string_len.h"

char *
my_strcat( char *dst, char const *src, int size )
{
    int     length;

    size -= 1;
    length = size - (int)my_strlen( dst, size );
    if ( length > 0 ) {
        strncat( dst, src, length );
        dst[ size ] = '\0';
    }

    return dst;
}
```

### 解答 9.4

- 5. 此函数在调整长度参数后调用 `strncat` 来完成工作。

```
/*
** Append a string to the end of an existing one, ensuring that the destination
** buffer does not overflow.
**
*/

void
my_strncat( char *dest, char *src, int dest_len )
{
    register int  len;

/*
** Get length of existing string in destination buffer; deduct this
** length from dest_len.  The "+1" accounts for the terminating NUL byte
** that is appended.
*/
    len = strlen( dest );
    dest_len -= len + 1;

/*



```c
** If there is any room left, call strcpy to do the work.
*/
if ( dest_len > 0 )
    strcat( dest + len, src, dest_len );
}
```

### 解答 9.5 mstrncat.c

- 7. 此函数可采用编程练习 6 答案中描述的两种方法之一实现。此处仅展示第一种方法，即调用库字符串函数来完成部分工作。

```c
/*
** Find the last occurrence of a character in a string and return a pointer to
** it.
*/
#include <string.h>
#include <stdio.h>
char *
my_strrchr( char const *str, int ch )
{
    char   *prev_answer = NULL;
    for ( ;  ( str = strchr( str, ch ) ) != NULL;  str += 1 )
        prev_answer = str;
    return prev_answer;
}
```

### 解答 9.7 mstrrchr.c

- 8. 此函数也可采用上述两种方法之一实现。此处仅展示第一种方法。

```c
/*
** Find the specified occurrence of a character in a string and return a
** pointer to it.
*/
#include <string.h>
#include <stdio.h>
char *
my_strnchr( char const *str, int ch, int which )
{
    char   *answer = NULL;
    while( --which >= 0 && ( answer = strchr( str, ch ) ) != NULL )
        str = answer + 1;
    return answer;
}
```

### 解答 9.8

- 9. 字符串库中没有直接执行此任务的例程，因此必须从头编写。不过，字符串库确实提供了一些帮助。

```c
/*
 ** Count the number of characters in the first argument that also appear in the
 ** second argument.
 */
int
count_chars( char const *str, char const *chars )
{
    int     count = 0;

    while( ( str = strpbrk( str, chars ) ) != NULL ) {
        count += 1;
        str++;
    }

    return count;
}
```

### 解答 9.9

- 10. 字符串可能以空白字符开头或结尾这一事实，迫使跳过空白字符的循环必须放在前面。并非所有人都会想到这一点。

### 解答 9.10

```c
/*
 ** Determine whether or not a string is a palindrome.  Nonalphabetic characters
 ** are ignored, and the comparison is not case sensitive.
 */
#include <ctype.h>

#define TRUE  1
#define FALSE 0

int
palindrome( char *string )
{
    char    *string_end;

    string_end = string + strlen( string ) - 1;

    while( TRUE ) {
        /*
        ** Advance the beginning pointer to skip any nonletters.
        ** Retreat the ending pointer likewise.
        */
        while( !isalpha( *string ) )
            string++;

        while( !isalpha( *string_end ) )
            string_end--;

        /*
        ** If the pointers have passed each other, we're done, and it is
        ** a palindrome.
        */
        if( string_end <= string )
            return TRUE;

        /*
        ** Otherwise, compare the characters to see if they match.
        ** Converting them both to lower case before comparing makes it
        ** case insensitive.
        */
        if( tolower( *string ) != tolower( *string_end ) )
            return FALSE;

        /*
        ** These characters done -- move to the next ones.
        */
        string++;
        string_end--;
    }
}
```

- 12. 此解决方案大量使用了库函数。使用字符串函数要求数组始终是一个字符串，这就是为什么在最终循环中追加每个字符后都要将其以 NUL 终止。

```c
/*
** Convert a key word to the scrambled alphabet used with encrypt and decrypt.
*/
#include <ctype.h>
#include <string.h>

#define TRUE  1
#define FALSE 0

int
prepare_key( char *key )
{
    register char *keyp;
    register char *dup;
    register int character;

    /* Make sure the key is not empty. */
    if( *key == '\0' )
        return FALSE;

    /* First, convert the word to upper case (lower case would be just as
    good, as long as we're consistent). */
    for( keyp = key; ( character = *keyp ) != '\0'; keyp++ ) {
        if( !islower( character ) ) {
            if( !isupper( character ) )
                return FALSE;
            *keyp = tolower( character );
        }
    }

    /* Now eliminate all duplicate characters from the word. */
    for( keyp = key; ( character = *keyp ) != '\0'; ) {
        dup = ++keyp;
        while( ( dup = strchr( dup, character ) ) != NULL )
            strcpy( dup, dup + 1 );
    }

    /* Now add the remaining letters of the alphabet to the key. This makes
    use of the fact that the loop above leaves keyp pointing at the
    terminating NULL byte. */
    for( character = 'a'; character <= 'z'; character += 1 ) {
        if( strchr( key, character ) == NULL ) {
            *keyp++ = character;
            *key = '\0';
        }
    }

    return TRUE;
}
```

### 解答 9.12

- 13. 此解决方案假设字母字符的编码是连续的，因此它在 ASCII 机器上可用，但在 EBCDIC 机器上会失败。可以通过使用一个包含普通字母表的第二个数组来解决此问题；下一个程序的解决方案对此进行了说明。

```c
/*
 ** Encrypts a string of characters according to the key provided.
 */
#include <ctype.h>

void
encrypt( char *data, char const *key )
{
    register int   character;

    /*
     ** Process the data one character at a time.  This depends on the key
     ** being all lower case.
     */
    for( ;   ( character = *data ) != '\0';  data++ ) {
        if( islower( character ) )
            *data = key[ character - 'a' ];
        else if( isupper( character ) )
            *data = toupper( key[ character - 'A' ] );
    }
}
```

解答 9.13 encrypt.c

- 14. 此处展示的解决方案使用了一个字母数组，因此不局限于 ASCII 机器。

```c
/*
 ** Decrypts a string of characters according to the key provided.
 */
#include <ctype.h>
#include <string.h>

static char   alphabet[] = "abcdefghijklmnopqrstuvwxyz";

void
decrypt( char *data, char const *key )
{
    register int   character;

    /*
     ** Process the data one character at a time.  This depends on the key
     ** being all lower case.
     */
    for( ;   ( character = *data ) != '\0';  data++ ) {
        if( islower( character ) )
            *data = alphabet[ strchr( key, character ) - key ];
        else if( isupper( character ) )
            *data = toupper( alphabet[ strchr( key,
                tolower( character ) ) - key ] );
    }
}
```

### 解答 9.14

- 16. 此解决方案违反了标准。你能看出在哪里吗？

```c
/* Take a pattern string and a digit string and copy the digits into the
** pattern.
*/
#include <stdio.h>
#define TRUE 1
#define FALSE 0

int
format( char *pattern, char *digits )
{
    char    *patternp, *digitp;

    /*
    ** Check for NULL arguments.
    */
    if( pattern == NULL || digits == NULL )
        return FALSE;

    /*
    ** Find end of both strings and see if digit string is empty.
    */
    patternp = pattern + strlen( pattern ) - 1;
    digitp = digits + strlen( digits ) - 1;
    if( digitp < digits )
        return FALSE;

    /*
    ** Continue until either pattern or digits have been used up.
    */
    while( patternp >= pattern && digitp >= digits ) {
        if( *patternp == '#' ) {
            *patternp-- = *digitp--;
            continue;
        }
        patternp--;
    }

    /*
    ** If there are more characters in the pattern, replace them with
    ** blanks.
    */
    while( patternp >= pattern ) {
        if ( *patternp == '.' ) {
            /* Extend zeros out to the left of the dot. */
            char *p0;
            for( p0 = patternp + 1; *p0 == ' '; *p0++ = '0' )
                ;
            /* Put a zero to the left of the dot. */
            /* --patternp = '0'; */
            --patternp;
            continue;
        }
        *patternp-- = ' ';
    }

    /*
    ** If there are digits left over, it is an error.
    */
    return digitp < digits;
}
```

解答 9.16 format.c

从技术上讲，测试

```c
while( patternp >= pattern && digitp >= digits ) {
```

是非法的，因为当其为假时，patternp 或 digitp 指针中的一个已经跑过了对应数组的左端。另一方面，调用者有可能（虽然不太可能）以如下方式调用该函数：

```c
if ( format( p_array + 1, d_array + 1 ) ) ...
```

在这种情况下，没有违规。

这里有趣的是，使上述合法情况中的比较能够工作所需的指针运算，也会使“非法”情况能够工作。事实上，程序唯一可能失败的方式是，如果其中一个数组从位置零开始：计算指向数组开头“之前”位置的指针实际上会绕回并产生指向地址空间末尾的指针。这会导致比较失败。

在大多数系统上，这种情况不可能发生：零是空指针，因此编译器可能不会在那里放置任何数据。然而，仍然存在危险：标准允许空指针实际上具有任何值，尽管在源代码中总是用零来表示它。在这样的实现中，上述描述的问题可能会发生，并且调试起来会非常棘手。

该函数确实应该修复以消除这种依赖；此处给出的错误版本仅用于引发此讨论。

- 17. 这可能是本书中最长的单个函数。设计粗糙会使它长得多。例如，数字选择符和意义起始符的大部分处理是相同的，不应重复。





```c
/*
 ** Process a pattern string by copying digits from a digit string into it, ala
 ** the IBM 360 "edit" instruction.
 */
#define NULLL 0
#define NUL '\0'
#define DIGIT_SELECTOR '#'
#define SIGNIFICANCE_START '!'
#define TRUE 1
#define FALSE 0
#define reg register

char *
edit( reg char *pattern, reg char *digits )
{
 reg int digit;
 reg int pat_char;
 reg int fill;
 reg int significance;
 reg char *first_digit;

/*
 ** Check for missing data, and get fill character.
 */
if( pattern == NULLL || digits == NULLL || ( fill = *pattern ) == '\0' )
return NULLL;

first_digit = NULLL;
significance = FALSE;

/*
 ** Process pattern string one by one.
 */
while( ( pat_char = *++pattern ) != NUL ){
/*
 ** See what meaning the pattern character has.
 */
switch( pat_char ){
case DIGIT_SELECTOR:
case SIGNIFICANCE_START:
if( ( digit = *digits++ ) == NUL ){
*pattern = NUL;
return first_digit;
}
}

if( digit == ' ' )
digit = '0';
if ( digit != '0' || pat_char == SIGNIFICANCE_START ) {
    if ( !significance ) {
        first_digit = pattern;
        significance = TRUE;
    }
    break;
default:
    digit = pat_char;
    break;
}
/**
 * Store the proper character in the result.
 */
*pattern = significance ? digit : fill;
}
return first_digit;
}
```

### 解答 9.17

### 10.1 问题

- 1. 结构体成员可以是各种不同的类型；它们通过名称访问；相邻成员之间可能存在未使用的内存，以强制执行边界对齐要求。数组元素必须全部是相同的类型；它们通过下标访问；元素之间永远不会因为边界对齐而浪费空间。

- 3. 首先，给出所有组件的声明：

```c
struct S {
    int a;
    float b;
} x;
```

这声明 x 为一个具有两个成员 a 和 b 的结构体。此外，创建了结构体标记 S，以便在未来的声明中使用。

省略标记字段会得到：

```c
struct {
    int a;
    float b;
} z;
```

这与之前的效果相同，只是没有创建标记。虽然其他声明可以创建具有相同成员的更多结构体变量，但不可能创建任何具有与 z 相同类型的更多变量。

省略成员列表会得到：

```c
struct S y;
```

这声明了另一个与 x 具有相同类型的结构体变量 y。

省略变量列表会得到：

```c
struct S {
    int a;
    float b;
};
```

这仅定义了标记 `S`，以便在后续声明中使用。最后，还有不完整的声明

```c
struct S;
```

这告知编译器 `S` 是一个稍后定义的结构体标记。

- 4. abc 是结构体标记，而不是变量名，因此赋值语句是非法的。

- 5. abc 是类型名，而不是变量名，因此赋值语句是非法的。

- 6. 因为 x 存储在静态内存中，c 的初始化器不必给出；下面的示例省略了它。

```c
struct {
    int     a;
    char    b[10];
    float   c;
} x = { 3, "hello" };
```

- 8. 使用 16 位整数时，每个字符后浪费两个字节。使用 32 位整数时，浪费六个字节。请注意，c 之后会浪费空间，以确保结构体在最严格的边界处结束。如果不这样做，下一个分配的变量可能不会从正确的边界开始。

- 9. 以下内容均取决于具体实现：
  - a. 字段是从右到左还是从左到右分配；
  - b. 太大而无法放入字剩余位的字段是否仍然从该处开始并跨越边界到下一个字，或者从下一个字开始；
  - c. 对声明为有符号的字段是否使用有符号或无符号算术；以及
  - d. 单个字段的最大大小。

- 10. 以下两种声明中有一种是正确的，具体取决于编译器是从左到右还是从右到左分配位字段。

```c
struct FLOAT_FORMAT {
    unsigned int    sign:1;
    unsigned int    exponent:7;
    unsigned int    fraction:24;
};
```

```c
struct FLOAT_FORMAT {
    unsigned int    fraction:24;
    unsigned int    exponent:7;
    unsigned int    sign:1;
};
```

- 12. 它可以是 2 或 -2，具体取决于编译器是否使用有符号或无符号算术。

- 13. 一个联合体被当作结构体来使用。在具有 32 位整数和浮点数的机器上，第二次赋值将完全替换第一次存储的值，最后一次赋值将替换第二次存储值的前八位。因此，整数和浮点数成员将打印为乱码，但字符会正确打印。

- 14. 读取数据时必须使用与存储数据时相同的成员。

- 15. 首先，成员 s 将存储字符串的实际值，而不是指向该值的指针。这意味着该值不需要在其他地方分配，这是一个优点。但这带来了一个可怕的缺点：结构体现在包含足够存储最大可能字符串的空间，当存储整数和浮点数值时，这几乎全部被浪费。原始结构体没有这个问题，因为它只包含指向字符串值的指针，而不是值本身。

### 10.2 编程练习

- 2. 虽然问题中未提及，但正确的解决方案必须包含某种类型字段。第一个解决方案完全按照说明实现。

```c
/*
 ** Structure declaration for auto dealership sales records.
 */
struct INFO1 {
    char    cust_name[21];
    char    cust_addr[41];
    char    model[21];
    enum    { PURE_CASH, CASH_LOAN, LEASE } type;
    union
        {
        struct
            {
            float   msrp;
            float   sales_price;
            float   sales_tax;
            float   licensing_fee;
            } pure_cash;
        struct
            {
            float   msrp;
            float   sales_price;
            float   sales_tax;
            float   licensing_fee;
            float   down_payment;
            int     loan_duration;
            float   interest_rate;
            float   monthly_payment;
            char    bank[21];
            } cash_loan;
        struct
            {
            float   msrp;
            float   sales_price;
            float   down_payment;
            float   security_deposit;
            float   monthly_payment;
            float   lease_term;
            } lease;
        } info;
};
```

第二个方案将所有三种销售类型共用的字段从记录的变体部分提取出来。仍然有一些重复的字段，但没有一个是所有三种变体共有的。

```c
/*
 ** Improved structure declaration for auto dealership sales records.
 */
struct INFO2 {
    char    cust_name[21];
    char    cust_addr[41];
    char    model[21];
    float   msrp;
    float   sales_price;
    enum    { PURE_CASH, CASH_LOAN, LEASE } type;
    union   {
        struct {
            float   sales_tax;
            float   licensing_fee;
        } pure_cash;
        struct {
            float   sales_tax;
            float   licensing_fee;
            float   down_payment;
            int     loan_duration;
            float   interest_rate;
            float   monthly_payment;
            char    bank[21];
        } cash_loan;
        struct {
            float   down_payment;
            float   security_deposit;
            float   monthly_payment;
            float   lease_term;
        } lease;
    } info;
};
```

### 解答 10.2b

- 3. 正确答案取决于你使用的机器是从左到右还是从右到左分配位字段。此答案适用于前者；对于后者，位字段的顺序（但不是联合体成员的顺序）将被反转。

```c
/*
 ** Declaration of a structure to access the various parts of a machine
 ** instruction for a particular machine.
 */
typedef union
{
    unsigned short addr;
    struct {
        unsigned opcode:10;
```

### 解答 10.3





### 解答 10.3

machinst.h

### 11.1 问题

- 1. 这将因系统而异。在基于 PC 的系统上，有几个因素可能会影响结果，包括正在使用的内存模型、数据和/或栈段中的空间大小、系统上可用内存的数量等等。Unix 系统上的结果将取决于可用交换空间的数量等因素。

- 2. 有两种可能的解释。请求较小的块可能允许分配更多内存，因为最后一次分配后剩余的内存量会更小。这会使较小请求的总量变大。不过，更可能的情况是，较小请求的总量反而更小：这是因为 malloc 附加到内存上的额外空间的开销，用于跟踪每个已分配块的大小。

- 6. 是的，动态分配将使用更少的栈空间，因为数组的内存将从堆而不是栈中获取。只有当要分配的值大于指针的大小时（例如大型结构体），动态分配标量才有帮助。动态分配整数没有任何好处，因为必须用来跟踪它的指针变量占用的空间与整数本身一样大。

- 7. 可能会发生内存泄漏，但仅当第二次或第三次分配失败时才会发生，这意味着程序几乎已经耗尽内存。

### 11.2 编程练习

- 1. 这里有趣的地方在于，为了清除内存，需要声明一个非 void * 的指针。

```c
/*
 * A function that performs the same job as the library 'calloc' function.
 */
#include <stdio.h>
#include <stdio.h>

void *
calloc( size_t n_elements, size_t element_size )
{
    char    *new_memory;

    n_elements *= element_size;
    new_memory = malloc( n_elements );
    if( new_memory == NULL ){
        char    *ptr;

        ptr = new_memory;
        while( --n_elements >= 0 )
            *ptr++ = '\0';
    }

    return new_memory;
}
```

### 解答 11.1 calloc.c

- 3. 此解决方案采用的策略是在 readstring 函数中保留一个动态分配的缓冲区。如果在读取字符串时缓冲区已满，则会对其进行扩大。增量 DELTA 可以进行调整，以在最小化浪费空间和最小化重新分配次数之间取得平衡。assert 宏用于在任何内存分配失败时中止程序。为返回给调用者的字符串副本分配一块新内存——这样可以避免每次读取字符串时都从头开始动态增长数组的开销。

```c
/**
 * Read a string and return a copy of it in dynamically allocated memory. There
 ** is no limit (other than the amount of dynamic memory available) on the size
 * of the string.
 */
#include <stdlib.h>
#include <stdio.h>
#include <assert.h>
#define DELTA 256

char *
readstring()
{
    static char   *buffer = NULL;
    static int    buffer_size = 0;
    int           ch;
    int           len;
    char          *bp;

    bp = buffer;
    len = 0;

/*
 ** Get characters one at a time until a newline is read or EOF is
 ** reached.
 */
do {
    ch = getchar();
    if ( ch == '\n' || ch == EOF )
        ch = '\0';

    /*
     ** If the buffer is full, make it bigger.
     */
    if ( len >= buffer_size ) {
        buffer_size += DELTA;
        buffer = realloc( buffer, buffer_size );
        assert( buffer != NULL );
        bp = buffer + len;
    }

    *bp++ = ch;
    len += 1;
} while( ch != '\0' );

/*
 ** Make a copy of the string to return.
 */
bp = malloc( len );
assert( bp != 0 );
strcpy( bp, buffer );
return bp;
}
```

### 解答 11.3

- 4. 这个程序有许多同样出色的变体。如果列表要长得多，那么拥有一个指向列表末尾的指针将是值得的，以简化插入操作。

```c
/*
 ** Create a particular linked list of dynamically allocated nodes.
 */
#include <stdio.h>
#include <assert.h>
#include <stdio.h>

typedef struct NODE {
    int             value;
    struct NODE     *link;
} Node;

Node *
newnode( int value ){
    Node *neww;
    new = (Node *)malloc( sizeof( Node ) );
    assert( new != 0 );
    new->value = value;
    return neww;
}
main()
{
    Node *head;
    head = newnode( 5 );
    head->link = newnode( 10 );
    head->link->link = newnode( 15 );
    head->link->link->link = 0;
}
```

### 解答 11.4

linklist.c

另一个不错的方法是按逆序构建列表。

## 使用结构体和指针

### 12.1 问题

- 1. 可以。

```c
/*
** Look for the right place.
*/
while( *linkp != NULL && (*linkp)->value < value )
    linkp = &(*linkp)->link;

/*
** Allocate a new node and insert it.
*/
new = malloc( sizeof( Node ) );
if( new == NULL )
    return FALSE;

new->value = value;
new->link = *linkp;
*linkp = new;
return TRUE;
```

这个版本的程序少用了一个变量，但它有三个额外的间接寻址，因此执行速度会稍慢一些。它也更难以理解，这是其主要缺点。

- 3. 在具有相同值的其他节点之前。如果更改了比较方式，重复值将被插入到具有相同值的其他节点之后。

- 5. 每次尝试向列表中添加重复值都会导致内存泄漏：会分配一个新节点，但不会将其添加到列表中。

- 6. 可以，但效率非常低。最简单的策略是逐个从列表中取出节点，并将其插入到一个新的有序列表中。

### 12.2 编程练习

- 2. 首先，是无序列表的程序。

```c
/**
** Find a specific value in node an unordered singly linked list.
*/
#include "singly_linked_list_node.h"
#include <stdio.h>

struct NODE *
sll_find( struct NODE *first, int desired_value )
{
    for( ; first != NULL; first = first->link )
        if( first->value == desired_value )
            return first;

    return NULL;
}
```

Solution 12.2 sll_find.c

从技术上讲，搜索有序列表不需要任何更改，尽管可以通过微小更改使函数更高效。如果找到的节点值大于所需值，则无需继续搜索。这是通过将 for 循环中的测试更改为

```
first != NULL && first->value <= value
```

来实现的。

- 3. 这使得函数更加复杂，主要是因为根指针不再能以与节点指针相同的方式进行操作。

```c
/**
** Insert a value into a doubly linked list.  frontp is a pointer to the root
** pointer to the first node;  rearp is a pointer to the root pointer to the last
** node;  and value is the new value to be inserted.  Returns 0 if the value is
** already in the list, -1 if there was no memory to create a new node, 1 if the
** value was added successfully.
*/
#include <stdlib.h>
#include <stdio.h>
#include "doubly_linked_list_node.h"

int
dll_insert( Node **frontp, Node **rearp, int value )
{
    register Node **fwdp;
    register Node *next;
    register Node *newnode;

/** See if value is already in the list; return if it is. Otherwise,
** allocate a new node for the value ("newnode" will point to it), and
** "next" will point to the one after where the new node goes.
*/
fwdp = frontp;
while( (next = *fwdp) != NULL ) {
    if( next->value == value )
        return 0;
    if( next->value > value ) {
        break;
    }
    fwdp = &next->fwd;
}

newnode = (Node *)malloc( sizeof( Node ) );
if( newnode == NULL )
    return -1;
newnode->value = value;

/*
** Add the new node to the list.
*/
newnode->fwd = next;
*fwdp = newnode;

if( fwdp != frontp ) {
    if( next != NULL )
        newnode->bwd = next->bwd;
    else
        newnode->bwd = *rearp;
}
else
    newnode->bwd = NULL;

if( next != NULL )
    next->bwd = newnode;
else
    *rearp = newnode;

return 1;
}
```

Solution 12.3

### 解答 12.3

dll_insb.c

- 4. 这是一个很好的练习，用于批判性地审视问题以确定确切需要做什么。如果正确实现，该函数非常简单。

```c
/*
** Reverse the order of the nodes in a singly linked list, returning a pointer
** to the new head of the list.
*/
#include <stdio.h>
#include "singly_linked_list_node.h"
```

### 解答 12.4





```c
struct NODE *
sll_reverse( struct NODE *current )
{
    struct NODE     *previous;
    struct NODE     *next;

    for( previous = NULL; current != NULL; current = next ) {
        next = current->link;
        current->link = previous;
        previous = current;
    }

    return previous;
}
```

### 解答 12.4 sll_rev.c

- 6. 注意本程序中的间接引用链：this->bwd->fwd 和 this->fwd->bwd：如果这些表达式中的任何一个被使用超过一次，最好创建临时变量来保存这些值。

```c
/**
 * Remove a specified node from a doubly linked list.  The first argument points
 * ** to the root node for the list, and the second points to the node to be
 * * removed.  TRUE is returned if it can be removed, otherwise FALSE is returned.
 */
#include <stdio.h>
#include <assert.h>
#include "doubly_linked_list_node.h"

#define FALSE 0
#define TRUE 1

int
dll_remove( struct NODE *rootp, struct NODE *delete )
{
    register Node   *this;

    assert( delete != NULL );

    /**
     * Find the node in the list and return FALSE if it is not there.
     * Otherwise, delete it and return TRUE.
     */
    for( this = rootp->fwd; this != NULL; this = this->fwd )
        if( this == delete ) {
            break;
        }

    if( this == delete ) {
/*
 * Update fwd pointer of the previous node.
 */
if ( this->bwd == NULL )
    rootp->fwd = this->fwd;
else
    this->bwd->fwd = this->fwd;

/*
 * Update bwd pointer of the next node.
 */
if ( this->fwd == NULL )
    rootp->bwd = this->bwd;
else
    this->fwd->bwd = this->bwd;

free( this );
return TRUE;
}
else
    return FALSE;
}
```

- 7. 由于两个列表中的节点结构不同，无法为两个列表使用单一的插入函数；这很不幸，因为每种情况都需要相同的逻辑。下面解答中的声明如果被其他源文件需要，应放在头文件中。

```c
/*
 * Insert a word into a concordance list.  The arguments are a pointer to the
 * location that points to the first node in the list, and a string containing
 * the word to be inserted.  The function returns TRUE if the string begins with
 * a letter and was inserted into the list, else FALSE.
 */
#include <stdio.h>
#include <ctype.h>
#include <string.h>
#include <malloc.h>

#define TRUE  1
#define FALSE 0

/*
 * Declaration for the secondary node that holds an individual word.
 */
typedef struct WORD {
    char    *word;
    struct WORD   *next;
} Word;

/*
 ** Declaration for the primary node that heads a list of words.
 */
typedef struct LIST {
    char     letter;
    struct LIST *next;
    Word     *word_list;
} List;

int
concordance_insert( List **listp, char *the_word )
{
    int     first_char;
    List    *current_list;
    Word    *current_word;
    Word    **wordp;
    int     comparison;
    Word    *new_word;

    /*
     ** Get the first character of the word and make sure it is valid.
     */
    first_char = *the_word;
    if( !islower( first_char ) )
        return FALSE;

    /*
     ** First, find the word list that begins with the right letter. If it
     ** does not exist, create a new one and add it.
     */
    while( ( current_list = *listp ) != NULL
        &&  current_list->letter < first_char )
        listp = &current_list->next;

    /*
     ** If current_list is NULL or points to a node with a letter larger
     ** than what we want, we've got to create a new word list and insert it
     ** here in the primary list.
     */
    if( current_list == NULL || current_list->letter > first_char ) {
        List    *new_list;

        new_list = (List *)malloc( sizeof( List ) );
        if( new_list == NULL )
            return FALSE;

        new_list->letter = first_char;
        new_list->word_list = NULL;
        new_list->next = current_list;
        *listp = new_list;
        current_list = new_list;
    }

/*
** current_list now points to the node that heads the proper word list.
** Search down through it looking for our word.
*/
wordp = &current_list->word_list;
while( ( current_word = *wordp ) != NULL ){
    comparison = strcmp( current_word->word, the_word );
    if( comparison >= 0 )
        break;
    wordp = &current_word->next;
}

/*
** If current_word not NULL and comparison is 0, the word already is in
** the list.
*/
if( current_word != NULL && comparison == 0 )
    return FALSE;

/*
** Create a new node for the word.
*/
new_word = (Word *)malloc( sizeof( Word ) );
if( new_word == NULL )
    return FALSE;

new_word->word = malloc( strlen( the_word ) + 1 );
if( new_word->word == NULL )
    return FALSE;

strcpy( new_word->word, the_word );

/*
** Link the new node into the list.
*/
new_word->next = current_word;
*wordp = new_word;

return TRUE;
}
```

### 13.1 问题

- 2. 与所有指针运算一样，值1会根据指针所指向对象的大小进行缩放，在此例中是指向字符的指针。结果是`ptr`被推进以指向数组的下一个元素。

- 3. 它是指向指向指向整数的指针的指针，用法如下：

![](img/86a3d135c127222c17238ef0fdad8497_80_0.png)

表达式***arg获取整数的值。

- 5. a. p的地址。
- b. p的整个值（两个字段）。
- c. p的x字段的值。
- d. 变量a的地址。
- e. 非法，因为p不是指向结构的指针。
- f. 非法，因为p不是指向结构的指针。
- g. 存储在a中的值，即p的地址。
- h. ->的优先级高于*，因此这与*(b->a)相同，非法，因为b不是指向结构的指针。
- i. ->的优先级高于*，因此这与*(b->x)相同，非法，因为b不是指向结构的指针。
- j. 非法，因为p不是指向结构的指针。
- k. (*b)给出a的值，因此这等同于a->a，非法，因为a所指向的结构没有名为a的字段。
- l. (*b)给出a的值，因此这等同于a->x，即p的x字段的值。
- m. *b给出a的值，因此这等同于*a，即p的整个值（两个字段）。

- 6. a. 将y的值复制到x。
- b. 非法，因为a是指针但y不是。
- c. 将b的指针值复制到a。
- d. 非法，因为a是指针但*b不是。
- e. 将y的值复制到x。

- 8. 如果文件名超过15个字符（此处未超过），将溢出用于存放字符串字面量的内存。如果路径名的初始值被更改，必须记住也要更改字面量常量ten。但真正的问题是它覆盖了字符串字面量，其影响未被标准定义。解决方案是将pathname声明为数组，而非指针。

- 9. 数组仅足以容纳其初始值，因此向其中追加任何内容都会溢出内存数组，可能会覆盖其他变量。解决方案是使数组比初始值足够大，以容纳以后可能追加到它的最长文件名。潜在问题是使用strcat；如果此路径前缀打算与多个不同的文件名一起使用，用strcat追加下一个文件名不会产生所需结果。

- 10. 如果filename中的字符串超过九个字符，将溢出数组。如果路径名的长度有上限，数组应声明为至少那么大。否则，可以计算文件名的长度并用其动态获取内存。

### 13.2 编程练习

- 2. 此函数可能并不十分有用，因为亲自遍历列表与调用通用函数来做这件事几乎一样容易。另一方面，该范式足够有价值，足以证明这个练习的合理性。请注意，该函数仍需知道链接在节点结构中的位置，因此它毕竟并不那么通用。

```c
/*
 ** Traverse a singly linked list. The callback function will be called for each
 ** node in the list, and it will be passed a pointer to the current node.
 */
#include "node.h"
#include <stdio.h>
```





```c
void
sll_traverse( Node *current, void (*func)( Node *node ) ) {
    while( current != NULL ) {
        func( current );
        current = current->link;
    }
}
```

### 解答 13.2

- 3. 有些情况直接完成工作：这段代码必须移至函数中。主要难点在于制定一个通用原型，以满足所有必要函数的需求；它必须包含任何函数使用的每个参数。新函数必须使用该通用原型，现有函数必须修改以匹配它。大多数函数最终都会拥有至少一个不需要的参数。必须向 current 传递一个指针，以便相应的函数可以修改它。

```c
/*
** Modified prototypes for existing functions (the functions themselves must be
** modified to match).
*/
void    add_new_trans( Node *list, Node **current, Transaction *trans );
void    delete_trans( Node *list, Node **current, Transaction *trans );
void    search( Node *list, Node **current, Transaction *trans );
void    edit( Node *list, Node **current, Transaction *trans );

/*
**
** Definitions of the new functions that are needed.
*/
void
forward( Node *list, Node **current, Transaction *trans )
{
    *current = (*current)->next;
}

void
backward( Node *list, Node **current, Transaction *trans )
{
    *current = (*current)->prev;
}

/*
** The jump table itself.
*/
void    (*function[])( Node *list, Node **current, Transaction *trans ) = {
    add_new_trans,
    delete_trans,
    forward,
    backward,
    search,
    edit
};
#define N_TRANSACTIONS  ( sizeof( function ) / sizeof( function[ 0 ] ) )

/**
 * Invoke the proper function to perform a transaction (this is where the
 * switch statement used to be).
 */
if( transaction->type < 0 || transaction->type >= N_TRANSACTIONS )
    printf( "Illegal transaction type\n" );
else
    function[ transaction->type ]( list, &current, transaction );
```

### 解答 13.3

请注意，该解答比原始代码长得多。这主要是因为创建一个执行单行代码任务的函数带来了开销。不过，随着事务数量的增加，跳转表与独立事务函数的组合将比大型 switch 语句更易于管理。

- 4. 此函数效仿 ANSI C 库中提供的 qsort 函数。唯二的技巧是定位每个数组元素的开头以及交换两个元素。元素长度用于这两项任务。

```c
/*
 ** Sort an array of arbitrary fixed-length elements.  The caller passes a
 ** pointer to a function which compares two elements.
 */

/*
 ** Exchange two elements with each other.
 */
swap( char *i, char *j, int recsize )
{
    char    x;

    while( recsize-- > 0 ) {
        x = *i;
        *i++ = *j;
        *j++ = x;
    }
}

/*
 ** Sort the array.
 */
void sort( char *base, int nel, int recsize, int (*comp)( char *, char * ) )
{
    register    char    *i;
    register    char    *j;
    register    char    *last;

    last = base + ( nel - 1 ) * recsize;
    for( i = base; i < last; i += recsize )
        for( j = i + recsize; j <= last; j += recsize )
            if( comp( i, j ) > 0 )
                swap( i, j, recsize );
}
```

### 解答 13.4

- 5. 一个常见的错误是修改 argv 指针列表或参数本身。此解答使用 register 声明以提高效率。argtype 函数仅从一处调用，纯粹为了清晰起见而编写为独立函数。

```c
/*
** Parse the command line arguments for processing by the caller's functions.
*/
#define TRUE 1
#define FALSE 0
#define NULL 0

enum { NONE, FLAG, ARG };

/*
** Determine whether the argument is a flag or one that requires a value.
*/
argtype( register int ch, register int control )
{
    while( *control != NULL )
        if( ch == *control++ )
            return *control == '+' ? ARG : FLAG;

    return NONE;
}

/*
** Process the arguments.
*/
char **
do_args( int ac, register char **av, char *control,
    void (*do_arg)( int, char * ), void (*illegal_arg)( int ) )
{
    register char *argp;
    register int ch;
    register int skip_arg;

    while( (argp = **av) != NULL && *argp == '-' ) {
        skip_arg = FALSE;
        while( !skip_arg && ( ch = *++argp ) != NULL ) {
            switch( argtype( ch, control ) ) {
            case FLAG:
                (*do_arg) ( ch, NULL );
                break;

            case ARG:
                if ( *++argp != NULL || (argp = *++av) != NULL ) {
                    (*do_arg) ( ch, argp );
                    skip_arg = TRUE;
                    break;
                }
                (*illegal_arg) ( ch );
                return av;

            case NONE:
                (*illegal_arg) ( ch );
                break;
            }
        }
    }
    return av;
}
```

### 14.1 问题

- 2. 首先，一个选得好的名称能让读者对某个量的含义有所了解，而字面常数仅传达其值。其次，如果在单一位置定义，则多次使用的字面常数更容易更改。

- 3.
```c
#define DEBUG_PRINT( fmt, expr ) \
    printf( "File %s, line %d: %s = " \
    fmt " %n", \
    __FILE__, __LINE__, \
    #expr, expr )
```

该宏的调用方式如下：

DEBUG_PRINT( "%d", x * y + 3 );

并产生如下输出：

File main.c, line 25: x * y + 3 = -4

- 4.
  - a. 3 2 3
  - b. 5 3 5
  - c. 2 4 20
  - d. 2 4 12

- 5. 由于 putchar 被频繁调用，调用速度被视为首要重要。将其实现为宏消除了函数调用的开销。

- 8. 没有问题。它们互相包含对方，乍看之下编译器似乎会交替读取直到达到包含嵌套限制。但实际上不会发生这种情况，因为有条件编译指令。首先被包含的文件定义自己的符号，然后导致另一个文件被包含。当它再次尝试包含第一个文件时，整个文件将被跳过。

- 9. 不幸的是，sizeof 在预处理器完成工作后才求值，这意味着这行不通。另一种方法是使用 limits.h 头文件中定义的值。

### 14.2 编程练习

- 2. 如果函数需要验证恰好定义了一个 cpu 类型符号，则会更复杂。不过，它不需要，因此一个简单的 #if/#elif 序列即可完成任务。请注意，许多编译器正是为此目的预定义符号。有关详细信息，请查阅编译器的文档。

```c
/* Return a code indicating which type of cpu the program is running on. This ** depends on the proper symbol being defined when the program was compiled. */
#include "cpu_types.h"
cpu_type()
{
#if defined( VAX )
    return CPU_VAX;
#elif defined( M68000 )
    return CPU_68000;
#elif defined( M68020 )
    return CPU_68020;
#elif defined( I80386 )
    return CPU_80386;
#elif defined( X6809 )
    return CPU_6809;
#elif defined( X6502 )
    return CPU_6502;
#elif defined( U3B2 )
    return CPU_3B2;
#else
    return CPU_UNKNOWN;
#endif
```

解答 14.2

### 15.1 问题

- 3. 它失败这一事实本身就表明有问题；最可能的可能性是程序中有 bug。如果不检查，这个 bug 将不被发现，并可能在以后引起问题。此外，用于该流的 `FILE` 结构不会被释放。可用的此类结构数量有限，因此如果这种情况非常频繁，程序将耗尽它们并无法再打开任何文件。

- 5. 始终为 `NUL` 字节留出空间，因此缓冲区大小为一时，没有空间容纳来自流的任何字符。缓冲区大小为二时，字符逐个读取。

- 6. 第一个值最多可占六个字符，第二个最多一个，第三个最多四个。计算两个空格和终止 `NUL` 字节，缓冲区必须至少 14 字节长。

- 7. 这非常不安全，因为无法知道缓冲区必须有多大；字符串长度可任意，因此如果在此语句之前不检查 `a` 的长度，无论缓冲区多大都可能发生溢出。

- 8. 它会四舍五入。如果用 `%.3f` 格式打印 `3.14159`，结果为 `3.142`。

- 9. 编写一个程序，将所有可能的整数值存储在 `errno` 中，然后调用 `perror`。你必须观察输出，因为对于非合法错误代码的值，可能会产生乱码。

- 10. 因为它们会改变流的状态。C 的按值调用语义不会允许调用者的流变量被更改，如果将其副本作为参数传递的话。

- 11. 模式 `r+` 可以完成这项工作。`w` 模式会截断文件，而 `a` 模式将写入限制在文件末尾。

- 12. 它允许将特定流重新打开到新文件。例如，为了让使用 `printf` 的程序开始向另一个文件写入，程序需要重新打开 `stdout`。此函数是完成此操作的可靠方式。

- 13. 不值得。只有当程序不够快或不够小时，你才应该花时间考虑这类事情。

- 14. 结果取决于系统，但绝不会是 `3`！





15. 字符串将左对齐。至少打印六个字符，但不超过十个。

### 15.2 编程练习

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





```c
puts( buffer );
        offset += len;
}
}
/**
 * Main program. Dump the file (if there is an argument) or stdin.
 */
int
main( int ac, char **av )
{
    if( ac <= 1 )
        dump( stdin );
    else {
        FILE    *stream;

        stream = fopen( av[ 1 ], "rb" );
        if( stream == NULL ) {
            perror( av[ 1 ] );
            exit( EXIT_FAILURE );
        }
        dump( stream );
        fclose( stream );
    }

    return EXIT_SUCCESS;
}
```

### 解答 15.8 hex_dump.c

- 10. 这是一个相当大的程序；以下是一种实现方式。

```c
/*
 ** This program computes a checksum for each of the specified input files. The
 ** result is printed either to the standard output, or to a file.
 */
#include <stdio.h>
#include <stdlib.h>

#define TRUE    1
#define FALSE   0

/*
 **
 ** Output option flag
 */
char    file_output   = FALSE;

/*
 **
 ** Function prototypes
 */
char            **do_args( char ** );
unsigned short  process( FILE * );
void            print( unsigned short, char * );

/**
 **  Main function.  Parse arguments and process each file specified.
 **/
main( int ac, char **av )
{
    FILE    *f;            /* stream to read from */
    unsigned short sum;    /* checksum value */

    /**
     **  Process option arguments.  do_args returns a pointer to the first
     **  file name in the argument list.
     **/
    av = do_args( av );

    /**
     **  Process the input files.
     **/
    if( *av == NULL ) {
        /**
         **  No files were given, so read the standard input.
         **/
        if( file_output ) {
            fprintf( stderr, "-f illegal with standard input\n" );
            exit( EXIT_FAILURE );
        }
        sum = process( stdin );
        print( sum, NULL );
    }
    else {
        /**
         **  For each file given: open it, process its contents, and print
         **  the answer.
         **/
        for( ; *av != NULL; ++av ) {
            f = fopen( *av, "r" );
            if( f == NULL )
                perror( *av );
            else {
                sum = process( f );
                fclose( f );
                print( sum, *av );
            }
        }
    }

    return EXIT_SUCCESS;
}
```

```c
/**
** Process a file by reading its contents, character by character, and
** calling the appropriate summing function.
*/
unsigned short
process( FILE *f )
{
    unsigned short sum;     /* current checksum value */
    int     ch;             /* current char from the file */

    sum = 0;

    while( (ch = getc( f )) != EOF )
        sum += ch;

    return sum;
}

/*
** Print the checksum. This either goes to the standard output or to a
** file whose name is derived from the input file name.
*/
void
print( unsigned short sum, char *in_name )
{
    char    *out_name;      /* name of output file */
    FILE    *f;             /* stream for opening output file */

    if( !file_output )
        printf( "%u\n", sum );

    else {
        /*
        ** Allocate space to hold output file name.  It needs to be 5
        ** bytes longer than input name to hold ".cks" and the
        ** terminating NUL byte.
        */
        out_name = malloc( strlen( in_name ) + 5 );
        if( out_name == NULL ){
            fprintf( stderr, "malloc: out of memory\n" );
            exit( EXIT_FAILURE );
        }

        strcpy( out_name, in_name );
        strcat( out_name, ".cks" );

        f = fopen( out_name, "w" );
        if( f == NULL )
            perror( out_name );
        else {
            fprintf( f, "%u\n", sum );
            fclose( f );
        }

        free( out_name );
}
```

```c
}
}
/**
 * Process option arguments.  Return a pointer to the first nonoption
 * argument, which is the beginning of the list of file names.
 */
char **
do_args( char **av )
{
    /**
     * Look at each command line argument, one by one.
     */
    while( *++av != NULL && **av == '-' ) {
        /**
         * Look at each character in each argument, one by one.
         */
        while( *++*av != '\0' ) {
            /**
             * Record each option that was given.
             */
            switch( **av ) {
            case 'f':
                file_output = TRUE;
                break;

            default:
                fprintf( stderr, "Illegal option: %c\n", **av );
                break;
            }
        }
    }

    /**
     * Value to be returned is the pointer to the place in the argument list
     * just after the options ended.
     */
    return av;
}
```

- 11. 程序描述中未指定的细节数不胜数，因此学生的答案在许多方面可能有所不同。此处展示的解答包含三个模块：main.c 获取命令行参数并实现事务处理循环，process.c 实现解码和处理事务所需的函数，io.c 实现打开、读取、写入和关闭库存文件的函数。这些模块所需的函数原型和其他定义位于相关的头文件中。

还有一个头文件 part.h，其中包含与存储零件信息的结构体相关的定义。使用 typedef 可以帮助确保变量按其适当类型声明。如果以后需要更改变量类型，这也能让修改变得更加容易。TRUE 和 FALSE 的声明与零件本身并无直接关系，出现在 part.h 中仅是因为没有更合适的地方存放它们。较大的程序可能有足够多的全局定义，值得将其放在单独的包含文件中。

```c
/*
** Declarations for the simple inventory system.
*/

/*
** The part structure holds all the information about one part, except for
** the part number that determines where the part is stored in the file.
** Part descriptions may be at most 20 characters long.
*/
#define MAX_DESCRIPTION 20
#define DESCRIPTION_FIELD_LEN ( MAX_DESCRIPTION + 1 )

typedef unsigned long Part_number;
typedef unsigned short Quantity;
typedef double Value;

typedef struct {
    char description[ DESCRIPTION_FIELD_LEN ];
    Quantity quantity;
    Value total_value;
} Part;

/*
** Boolean constants
*/
#define TRUE 1
#define FALSE 0
```

### 解答 15.11a

main.c 中的事务循环没有循环体，因为 process_request 完成了读取和处理单个事务的所有工作。另一种常见的范式是将事务的读取和处理分离到不同的函数中；在这种情况下，主事务循环大致如下所示：

```c
while ( trans = read_request() ) != NULL )
    process_request( trans );
```

其中第一个函数返回指向包含单个事务所有信息的结构体的指针。

```c
/*
** Main program for simple inventory system. Opens the inventory file and
** performs the main transaction processing loop.
*/
#include <stdio.h>
#include <stdlib>
```

### 解答 15.11b

```c
#include "part.h"
#include "io.h"
#include "process.h"

int
main( int ac, char **av )
{
    if( ac != 2 ) {
        fprintf( stderr, "Usage: inventory inv-filename\n" );
        return EXIT_FAILURE;
    }

    if( open_file( av[ 1 ] ) ) {
        while( process_request() )
            ;

        close_file();
    }

    return EXIT_SUCCESS;
}
```

请注意 process.c 中 print_all 函数使用了显式字段宽度。这会生成一个整齐的表格，所有列都对齐。将 %*.*s 用作描述字段的格式，可以让宽度（MAX_DESCRIPTION）作为参数传递给 printf，而不是硬编码在格式字符串中。这简化了未来更改宽度的操作。

process_request 函数通过读取一行输入并尝试使用多个 sscanf 语句对其进行解码来解析事务。文件结束符被检测到并视为 end 命令的同义词进行处理。

格式相同的请求被归组在一起，由单个 sscanf 处理。每个 sscanf 都尝试解码比应有的多一个字段，以检测是否输入了额外数据。

新事务中给出的描述长度受所用格式代码的限制；如果输入的描述超过此长度，扫描将失败。遗憾的是，sscanf 与 printf 不同，没有提供将字段宽度作为参数传递的机制；其后果是描述长度必须硬编码在格式代码中，使未来的更改变得更加困难。

```c
/*
 * Functions to process a transaction.
 */

/*
 * Process one transaction. Prompts on the standard output and reads the
 * next request from the standard input and processes it. Returns FALSE if
 * the request was "end" (meaning there is no more work to do) and TRUE
 * otherwise.
 */
```





### 解决方案 15.11c

```c
int process_request( void );

/**
 * Size of the longest request we will accept. This is large enough for
 * the request type, a 20 character description, and a few long integers.
 */
#define MAX_REQUEST_LINE_LENGTH 100
```

```c
/**
 * Transaction decoding and processing for the inventory system.
 */
#include <stdio.h>
#include "part.h"
#include "io.h"
#include "process.h"

/**
 * These functions implement the various transactions. They are static
 * because they are called only by the transaction decoding function that
 * appears later in this module.
 */

/**
 * total
 */
static void
total( void )
{
    Part_number p;
    Part part;
    Value total_value;

    /**
     * Read each part and add its value to the total.
     */
    total_value = 0;
    for( p = last_part_number(); p > 0; p -= 1 )
        if( read_part( p, &part ) )
            total_value += part.total_value;

    printf( "Total value of inventory = %.2f\n", total_value );
}

/**
 * new_part
 */
static void
new_part( char const *description, Quantity quantity, Value price_each )
{
    Part part;
    Part_number part_number;

    /* Copy the arguments into the Part structure. */
    strcpy( part.description, description );
    part.quantity = quantity;
    part.total_value = quantity * price_each;

    /* Get the smallest part number that is not currently being used and
       write the information for this part. */
    part_number = next_part_number();
    write_part( part_number, &part );
    printf( "%s is part number %lu\n", description, part_number );
}

/*
   buy and sell
*/
static void
buy_sell( char request_type, Part_number part_number, Quantity quantity,
          Value price_each )
{
   Part part;

   if( !read_part( part_number, &part ) )
      fprintf( stderr, "No such part\n" );
   else {
      if( request_type == 'b' ) {
         /* Buy. */
         part.quantity += quantity;
         part.total_value += quantity * price_each;
      }
      else {
         /* Sell: make sure we've got enough to sell. If so,
            compute the profit on this sale. */
         Value unit_value;

         if( quantity > part.quantity ) {
            printf( "Sorry, only %hu in stock\n",
                    part.quantity );
            return;
         }

         unit_value = part.total_value / part.quantity;
         part.total_value -= quantity * unit_value;
         part.quantity -= quantity;
         printf( "Total profit: $%.2f\n",
                 quantity * ( price_each - unit_value ) );

         write_part( part_number, &part );
      }
   }
}

/**
 * "delete"
 */
static void
delete( Part_number part_number )
{
    Part part;

    if( !read_part( part_number, &part ) )
        fprintf( stderr, "No such part\n" );
    else {
        part.description[ 0 ] = '\0';
        write_part( part_number, &part );
    }
}

/**
 * "print"
 */
static void
print( Part_number part_number )
{
    Part part;

    if( !read_part( part_number, &part ) )
        fprintf( stderr, "No such part\n" );
    else {
        printf( "Part number: %lu\n", part_number );
        printf( "Description: %s\n", part.description );
        printf( "Quantity on hand: %hu\n", part.quantity );
        printf( "Total value: %.2f\n", part.total_value );
    }
}

/**
 * "print all"
 */
static void
print_all( void )
{
    Part_number p;
    Part part;

    printf( "Part number   Description           Quantity   Total value\n" );
    printf( "======== ============ ========== ===============\n" );
    for( p = 1; p <= last_part_number(); p += 1 )
        if ( read_part( p, &part ) )
            printf( "%11lu %-*.*s %10hu %11.2f\n",
                    p, MAX_DESCRIPTION, MAX_DESCRIPTION,
                    part.description, part.quantity,
                    part.total_value );
}

/*
** Decode and process one transaction.
*/
int process_request( void )
{
    char request[ MAX_REQUEST_LINE_LENGTH ];
    char request_type[ 10 ];
    char description[ DESCRIPTION_FIELD_LEN ];
    Part_number part_number;
    Quantity quantity;
    Value price_each;
    char left_over[ 2 ];

    /*
    ** Prompt for and read the request. If end of file is reached, return
    ** FALSE to stop the main transaction loop.
    */
    fputs( "\nNext request? ", stdout );
    if ( fgets( request, MAX_REQUEST_LINE_LENGTH, stdin ) == NULL )
        return FALSE;

    /*
    ** See what type of request it is and decode the arguments. Note the
    ** attempt to extract one extra string (left_over) from each request to
    ** ensure that the user doesn't enter too much data.
    */

    /*
    ** "end" and "total": take no arguments
    */
    if ( sscanf( request, "%10s %1s", request_type, left_over ) == 1 &&
         ( strcmp( request_type, "end" ) == 0
           || strcmp( request_type, "total" ) == 0 ) ) {
        if ( request_type[ 0 ] == 'e' )
            /*
            ** 'end' request: return FALSE to stop the main
            ** transaction loop.
            */
            return FALSE;
        else
            total();
    }
    /*
    ** "new": requires description, quantity, cost each.  It uses the next
    ** available part number.
    */
    else if ( sscanf( request, "new %20[^,],%lu,%lf %s",
                 description, &quantity, &price_each, left_over ) == 3 ) {
        new_part( description, quantity, price_each );
    }
    /*
    ** "buy" and "sell": require part-number, quantity, price each.
    */
    else if ( sscanf( request, "%10s %lu,%hu,%lf %s", request_type,
                 &part_number, &quantity, &price_each, left_over ) == 4 &&
          ( strcmp( request_type, "buy" ) == 0
           || strcmp( request_type, "sell" ) == 0 ) ) {
        buy_sell( request_type[ 0 ], part_number, quantity,
                price_each );
    }
    /*
    ** "delete" and "print": require a part number.
    */
    else if ( sscanf( request, "%10s %lu %s", request_type, &part_number,
                 left_over ) == 2 &&
          ( strcmp( request_type, "delete" ) == 0
           || strcmp( request_type, "print" ) == 0 ) ) {
        if ( request_type[ 0 ] == 'd' )
            delete( part_number );
        else
            print( part_number );
    }
    /*
    ** "print all": takes no arguments.
    */
    else if ( sscanf( request, "print %10s %s", request_type, left_over ) == 1
         && strcmp( request_type, "all" ) == 0 ) {
        print_all();
    }
    /*
    ** If nothing else worked, it must be an error.  Print an error message
    ** if the input line was not empty.
    */
    else {
        if ( sscanf( request, "%10s", request_type ) == 1 )
            fprintf( stderr, "Invalid request: %s\n", request_type );
    }

    /*
    ** Return TRUE so that the main transaction loop keeps going.
    */
    return TRUE;
}
```

### 解决方案 15.11d

将所有 I/O 函数定义在同一个模块中，既简化了从程序其他部分访问库存文件，也增强了未来的可维护性。该模块使用零件号来确定文件中零件存储的位置；在读取或写入之前，fseek 用于将文件定位到适当位置。由于不存在零件号零，文件中的该位置用于存储关于库存文件本身的信息，具体来说，当前正在使用的最大零件号和文件中最早被删除的零件号。原则上，这些值不需要在文件关闭之前才写入文件。该程序在它们变化时就将其写入，以便在程序中断或异常终止时不会丢失任何信息。

请注意，文件以二进制模式打开，因为我们正在写入二进制数据。在某些系统上，忘记这一点会导致执行行尾处理，从而损坏文件。例如，数量十二与换行符无法区分；如果它实际上被写成回车/换行符对，则生成的记录将比应有的长度更长，并会覆盖下一个零件的开头。

```c
/*
** Declarations and prototypes for I/O functions.
*/
/*
** Open the inventory file. Takes the filename as the only argument and
** returns a boolean: TRUE if successful, else FALSE.
*/
int open_file( char const *filename );
/*
** Close the inventory file.
*/
void close_file( void );
/*
** Return the number of the last part on file.
*/
Part_number last_part_number( void );
/*
** Return the next available part number.
*/
Part_number next_part_number( void );
```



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

### 16.1 问题

- 2. 所需的仅仅是彼此之间没有明显关系的数字。

- 4. 要绝对确定并不容易。某些实现提供一个 `sleep` 函数，它会使程序暂停一段时间；如果在 `sleep` 期间 `clock` 的值继续增加，那么它测量的是流逝时间。如果没有该函数，尝试从标准输入读取但十秒钟内不输入任何内容。如果在此期间 `clock` 继续增加，那么它要么测量的是流逝时间，要么你机器上的操作系统在管理其 I/O 设备方面并不出色。另一种替代方案是启动另一个程序；如果在第二个程序运行时第一个程序中的 `clock` 增加，那么它测量的是流逝时间。

- 6. 主要问题是 `longjmp` 在调用 `setjmp` 的函数返回后被调用。这意味着保存在跳转缓冲区中的状态信息不再有效，因此结果是不可预测的。与这相比，主函数未检查是否给出了正确数量的命令行参数属于次要问题。执行时会发生什么？这取决于具体的机器。有些机器会因来自不再活跃的 `set_buffer` 函数的非法返回地址而中止。其他机器会在某处进入无限循环。还有其他机器，特别是不将函数参数与返回地址一起存储在栈上的 RISC 机器，会进入无限循环。

- 7. 结果当然取决于具体实现。运行 Sun OS 4.1.4 的 Sun Sparc II 在整数除以零时会引发 `SIGFPE` 信号，但在浮点除以零时不会。运行在 Intel Pentium 处理器上的 Borland C++ 4.0 版本在浮点除以零时会引发 `SIGFPE` 信号，但在整数除以零时不会。

不同实现的行为差异很大，很大程度上取决于 CPU 如何（或是否）检测此类错误。在没有 CPU 厂商合作的情况下，这种行为无法标准化。这个故事的寓意是，尽管标准做出了最大努力，信号处理本质上是不可移植的。

- 8. 是的，这会导致数组按降序排列。

### 16.2 编程练习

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


    return EXIT_FAILURE;
}
}

### 解答 16.1 age.c

- 3. 这里最大的问题是需要进行四舍五入，以显示时针实际上更靠近哪个数字。

```c
/*
** Give the current time as a young child would.
*/
#include <time.h>
#include <stdlib.h>
#include <stdio.h>

int
main()
{
    time_t      now;
    struct tm   *tm;
    int         hour;
    int         minute;

/* Get current hour and minute.
*/
now = time( NULL );
tm = localtime( &now );
hour = tm->tm_hour;
minute = tm->tm_min;

/* Round and normalize the hour, convert the minute, and then print them.
*/
if( minute >= 30 )
    hour += 1;
hour %= 12;
if( hour == 0 )
    hour = 12;
minute += 2;
minute /= 5;
if( minute == 0 )
    minute = 12;

printf( "The big hand is on the %d, and the little hand is on the %d.\n",
        minute, hour );

return EXIT_SUCCESS;
}
```

### 解答 16.3 clock.c

- 4. 必须将月份和年份调整到适当范围，并应选择非午夜的时间以避免歧义。除此之外，该程序很简单。在 Silicon Graphics Indy 上，该程序处理的有效日期范围是 1901 年 12 月 14 日至 2038 年 1 月 18 日。这表明 time_t 被定义为有符号量的原因是，它可以表示 1970 年之前的 68 年以及 1970 年之后的 68 年。

```c
/*
 ** Read a month, day, and year from the command line and determine the day of
 ** the week for that date.
 */
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

char *month[] = { "January", "February", "March", "April", "May", "June",
                  "July", "August", "September", "October", "November", "December"
                };

char *day[] = { "Sunday", "Monday", "Tuesday", "Wednesday", "Thursday",
                "Friday", "Saturday"
              };

int
main( int ac, char **av )
{
    struct tm   tm;

    if( ac != 4 ){
        fputs( "Usage: day_of_week month day year\n", stderr );
        exit( EXIT_FAILURE );
    }

/*
 ** Store the arguments in the struct tm variable.
 */
    tm.tm_sec = 0;
    tm.tm_min = 0;
    tm.tm_hour = 12;
    tm.tm_mday = atoi( av[ 2 ] );
    tm.tm_mon = atoi( av[ 1 ] ) - 1;
    tm.tm_year = atoi( av[ 3 ] ) - 1900 ;
    tm.tm_isdst = 0;

/*
 ** Normalize it, then print the answer.
 */
    mktime( &tm );
    printf( " %s %d, %d is a %s\n", month[ tm.tm_mon ], tm.tm_mday,
            tm.tm_year + 1900, day[ tm.tm_wday ] );

    return EXIT_SUCCESS;
}
```

- 5. 该程序中最常见的错误是直接使用温度，而不是 Δr。

```c
/* Compute wind chill given the temperature in degrees Celsius and wind velocity in meters per second.
 */
#include <math.h>

#define A 10.45
#define B 10.0
#define C -1.0
#define X 1.78816

double
wind_chill( double temp, double velocity )
{
    temp = 33 - temp;
    return 33 - ( ( A + B * sqrt( velocity ) + C * velocity ) * temp ) /
           ( A + B * sqrt( X ) + C * X );
}
```

- 6. 有几个常见错误：将付款次数参数作为整数传递给 pow；未能将年份和利率转换为月度等价值；未能将利率转换为小数；以及未能四舍五入到最接近的分。

```c
/* Compute the monthly mortgage payment given the loan amount, annual interest rate, and loan term.
 */
#include <math.h>

double
payment( double amount, double interest, int periods )
{
    interest /= 1200;
    periods *= 12;
    amount = amount * interest /
             ( 1 - pow( 1 + interest, (double) ( -periods ) ) );
    return floor( amount * 100 + 0.5 ) / 100;
}
```

- 8. sscanf 将不再有效，因为年龄的数量可能是任意的。相反，我们将使用 strtol。

```c
/* Compute the average age of family members. Each line of input is for one family; it contains the ages of all family members.
 */
#include <stdio.h>
#include <stdlib.h>

int
main()
{
    char    buffer[ 512 ];

    /*
    ** Get the input one line at a time.
    */
    while( fgets( buffer, 512, stdin ) != NULL ) {
        char    *bp;
        int     members;
        long    sum;
        long    age;

        /*
        ** Decode the ages, one by one.
        */
        sum = 0;
        members = 0;

        bp = buffer;
        while( ( age = strtol( bp, &bp, 10 ) ) > 0 ) {
            members += 1;
            sum += age;
        }

        if( members == 0 )
            continue;

        /*
        ** Compute the average and print the results.
        */
        printf( "%5.2f: %s", (double)sum / members, buffer );
    }
}
```

### 解答 16.8

- 9. 答案令人惊讶：在 30 人的群体中，至少有两人共享生日的概率约为 70%。只需要大约 23 人的群体就能达到均等概率。另一方面，这个程序很平庸。

```c
/*
** Determine the odds of two people in a class of 30 having the same birthday.
*/
#include <stdio.h>
#include <malloc.h>
#include <assert.h>
#include <time.h>

#define TRUE 1
#define FALSE 0

#define TRIALS 10000

int
main( int ac, char **av )
{
    int n_students = 30;
    int *birthdays;
    int test;
    int match;
    int total_matches = 0;

    /*
     * See how many students in the class (default 30).
     */
    if( ac > 1 ) {
        n_students = atoi( av[ 1 ] );
        assert( n_students > 0 );
    }

    /*
     * Seed the random number generator.
     */
    srand( ( unsigned int )time( 0 ) );

    /*
     * Allocate an array for the students' birthdays.
     */
    birthdays = ( int * )malloc( n_students * sizeof( int ) );
    assert( birthdays != NULL );

    /*
     * Run the tests a bunch of times!
     */
    for( test = 0; test < TRIALS; test += 1 ) {

        /*
         * Generate the birthdays and check for matches.
         */
        match = FALSE;
        for( i = 0; i < n_students && !match; i += 1 ) {
            int j;
        }

        /*
         * Generate the next birthday.
         */
        birthdays[ i ] = rand() % 365;

        /*
         * See if it matches any of the existing
         * ones; quit as soon as we find a match.
         */
        for ( j = 0; !match && j < i; j = j + 1 )
            if ( birthdays[ i ] == birthdays[ j ] )
                match = TRUE;

        }

        /*
         * Count the results.
         */
        if ( match )
            total_matches += 1;
    }

    printf( "The odds of any two people in a group of %d\n"
        "having the same birthday are %g\n", n_students,
        (double)total_matches / TRIALS );

    free( birthdays );
}
```

### 解答 16.9

- 10. 该程序与所述算法之间的唯一区别是，数组的已排序部分一开始包含一个元素。

```c
/**
 * Do an insertion sort to order the elements in an array.
 */
#include <stdio.h>
#include <assert.h>
#include <malloc.h>

void
insertion_sort( void *base, size_t n_elements, size_t el_size,
    int (*compare)( void const *x, void const *y ) )
{
    char    *array;
    char    *temp;
    int     i;
    int     next_element;

    /**
     * Copy base address into a char * so we can do pointer arithmetic.
     * Then get a temporary array large enough to hold a single element.
     */
    array = base;
    temp = malloc( el_size );
    assert( temp != NULL );

    /*
    ** The first element in the array is already sorted. Insert the
    ** remaining ones one by one.
    */
    for( next_element = 1; next_element < n_elements; next_element += 1 ){
        char *i_ptr = array;
        char *next_ptr = array + next_element * el_size;

    /*
    ** Find the right place to insert the next element.
    */
    for( i = 0; i < next_element; i += 1, i_ptr += el_size )
        if( compare( next_ptr, i_ptr ) < 0 )
            break;

    /*
    ** If we went all the way to the end of the sorted part of the
    ** array, then the next element should go after those that are
    ** already sorted. That's where it is right now, so we're done.
    */
    if( i == next_element )
        continue;

    /*
    ** Otherwise, we must insert the next element before the one
    ** that i points to. First, copy the next element into the
    ** temporary array.
    */
    memcpy( temp, next_ptr, el_size );

    /*
    ** Now copy the elements from i to the end of the sorted part of
    ** the array to the right one place.
    */
    memmove( i_ptr + el_size, i_ptr, ( next_element - i ) * el_size );

    /*
    ** Finally, the next element is inserted.
    */
    memcpy( i_ptr, temp, el_size );
    }

    free( temp );
}
```




## 经典抽象数据类型

### 17.1 问题

- 1. 栈，因为从栈中弹出的值的顺序与压入顺序相反。

- 2. 队列是最好的，因为它将最旧的库存放在前面，以便在变质前购买。栈会将新库存放在前面，而后面的纸箱可能会一直放着直到牛奶变成固体。

- 4. 不，因为客户端已经可以轻松做到这一点：

```
while ( !is_empty() )
    pop();
```

在栈模块中拥有一个清空栈的函数的唯一优势是它可以更高效地完成工作；例如，

```
void
empty( void )
{
    top_element = -1;
}
```

- 5. top_element 必须初始化为零，以便第一个压入的值存储在数组中。然后 top 必须适当更改：

```
return stack[ top_element - 1 ];
```

经过这些更改，模块将正确工作，尽管效率略低。

- 6. 客户端可能会压入太多值，导致数组溢出。他们可能会弹出比栈实际持有的更多值，这会导致后续对 top 的调用访问数组外的内存。

- 8. 不。如果函数是这样写的：

```
assert( !is_empty() );
free( stack );
stack = stack->next;
```

最后一条语句将是不正确的，因为它访问的是已经释放的动态分配内存。

- 10. 两者都可行，尽管使用单独计数器的逻辑更简单。留一个数组元素未使用会浪费该空间；如果元素很大，这可能相当可观。

- 11. 这很棘手，因为有四种情况需要考虑：队列可能为空或非空，front 可能在 rear 前面或后面。当队列为空时，取模运算给出正确答案。

```
if( front <= rear )
    n_values = rear - front + 1;
else
    n_values = queue_size - front + rear + 1;
n_values %= QUEUE_SIZE;
```

- 13. 这是树：

![](img/86a3d135c127222c17238ef0fdad8497_121_0.png)

- 14. 这与链表的顺序搜索相同，因为树实际上就是这样。

- 15. 前序：54 36 22 16 25 41 40 51 72 61 80 73。
  - 中序：16 22 25 36 40 41 51 54 61 72 73 80。
  - 后序：16 25 22 40 51 41 36 61 73 80 72 54。
  - 广度优先：54 36 72 22 41 61 80 16 25 40 51 73。

- 16. if ( current < ARRAY_SIZE && tree[ current ] != 0 ) {
      do_pre_order_traverse(
          left_child( current ), callback );
      callback( tree[ current ] );
      do_pre_order_traverse(
          right_child( current ), callback );
  }

- 17. if ( current < ARRAY_SIZE && tree[ current ] != 0 ) {
      do_pre_order_traverse(
          left_child( current ), callback );
      do_pre_order_traverse(
          right_child( current ), callback );
      callback( tree[ current ] );
  }

- 19. 后序遍历最方便，因为它在删除节点本身之前处理（删除）节点的子节点。

### 17.2 编程练习

- 1. 该函数必须为新栈分配空间，并将旧栈的值复制到新栈。然后必须释放旧数组。使用断言来确保新数组足够大，可以容纳栈上当前的所有数据。

```
/**
 * Resize the array holding the stack.
 */
void resize_stack( size_t new_size )
{
    STACK_TYPE *old_stack;
    int i;

    /* Make sure the new size is large enough to hold the data already on
     * the stack. Then save the pointer to the old array and create a new
     * one of the right size.
     */
    assert( new_size > top_element );
    old_stack = stack;
    stack = (STACK_TYPE *)malloc( new_size * sizeof( STACK_TYPE ) );
    assert( stack != NULL );
    stack_size = new_size;

    /* Copy values from the old array to the new one and then free the old
     * memory.
     */
    for( i = 0; i <= top_element; i += 1 )
        stack[ i ] = old_stack[ i ];
    free( old_stack );
}
```

### 解答 17.1

resize.c

- 2. 该模块的转换方式与栈模块相同。resize 函数更有趣：不需要复制数组中的每个位置，并且当数据绕到数组末尾时，front 和 rear 很容易变得不正确。

```
/*
 * A queue implemented with a dynamically allocated array. The array size is
 * given when create is called, which must happen before any other queue
 * operations are attempted.
 */
#include "queue.h"
#include <stdio.h>
#include <assert.h>

/*
 * The array that holds the values on the queue, its size, and pointers to
 * the front and rear of the queue.
 */
static QUEUE_TYPE *queue;
static size_t queue_size;
static size_t front = 1;
static size_t rear = 0;

/*
 * create_queue
 */
void
create_queue( size_t size )
{
    assert( queue_size == 0 );
    queue_size = size;
    queue = ( QUEUE_TYPE * )malloc( queue_size * sizeof( QUEUE_TYPE ) );
    assert( queue != NULL );
}

/*
 * destroy_queue
 */
void
destroy_queue( void )
{
    assert( queue_size > 0 );
    queue_size = 0;
    free( queue );
    queue = NULL;
}
```

### 解答 17.2

```c
/**
 *  resize_queue
 */
void
resize_queue( size_t new_size )
{
    QUEUE_TYPE    *old_queue;
    int           i;
    int           rear_plus_one;

    /**
     * Make sure the new size is large enough to hold the data already on
     * the queue.  Then save the pointer to the old array and create a new
     * one of the right size.
     */
    if ( front <= rear )
        i = rear - front + 1;
    else
        i = queue_size - front + rear + 1;

    i %= queue_size;
    assert( new_size >= i );
    old_queue = queue;
    queue = (QUEUE_TYPE *)malloc( new_size * sizeof( QUEUE_TYPE ) );
    assert( queue != NULL );
    queue_size = new_size;

    /**
     * Copy values from the old array to the new one and then free the old
     * memory.
     */
    i = 0;
    rear_plus_one = ( rear + 1 ) % queue_size;
    while ( front != rear_plus_one ) {
        queue[ i ] = old_queue[ front ];
        front = ( front + 1 ) % queue_size;
        i += 1;
    }

    front = 0;
    rear = ( i + queue_size - 1 ) % queue_size;

    free( old_queue );
}

/**
 *  insert
 */
void
insert( QUEUE_TYPE value )
{
    assert( !is_full( ) );
    rear = ( rear + 1 ) % queue_size;
    queue[ rear ] = value;
}

/**
 * delete
 */
void
delete( void )
{
    assert( !is_empty() );
    front = ( front + 1 ) % queue_size;
}

/**
 * first
 */
QUEUE_TYPE first( void )
{
    assert( !is_empty() );
    return queue[ front ];
}

/**
 * is_empty
 */
int
is_empty( void )
{
    assert( queue_size > 0 );
    return ( rear + 1 ) % queue_size == front;
}

/**
 * is_full
 */
int
is_full( void )
{
    assert( queue_size > 0 );
    return ( rear + 2 ) % queue_size == front;
}
```

解答 17.2

- 4. 这很简单；栈数据只是声明为数组，作为参数传递的栈编号选择要操作的元素。

```
/**
 * Interface for a module that manages 10 stacks.
 */
#include <stdio.h>
#define STACK_TYPE    int    /* Type of value on the stack */
```

```c
/**
 * push
 *
 * Pushes a new value on the stack.  The first argument selects which
 * stack, and the second argument is the value to push.
 */
void  push( size_t stack, STACK_TYPE value );

/**
 * pop
 *
 * Pops a value off of the selected stack, discarding it.
 */
void  pop( size_t stack );

/**
 * top
 *
 * Returns the topmost value on the selected stack without changing the
 * stack.
 */
STACK_TYPE top( size_t stack );

/**
 * is_empty
 *
 * Returns TRUE if the selected stack is empty, else FALSE
 */
int   is_empty( size_t stack );

/**
 * is_full
 *
 * Returns TRUE if the selected stack is full, else FALSE
 */
int   is_full( size_t stack );
```

### 解答 17.4a

```c
/**
 * A stack implemented with a dynamically allocated array.  The array size is
 * given when create is called, which must happen before any other stack
 * operations are attempted.
 */
#include "10stack.h"
#include <stdio.h>
#include <stdlib.h>
#include <malloc.h>
#include <assert.h>

/**
 * The maximum number of stacks handled by the module.  This can be changed
 * only by recompiling the module.
 */
#define N_STACKS   10
```

### 解答 17.4b





```c
/*
 **
 ** This structure holds all the information for one stack: the array that
 ** holds the values, its size, and a pointer to the topmost value.
 **
 */
typedef struct {
    STACK_TYPE    *stack;
    size_t        size;
    int           top_element;
} StackInfo;

/*
 **
 ** Here are the actual stacks.
 **
 */
StackInfo    stacks[ N_STACKS ];

/*
 **
 **     create_stack
 **
 */
void
create_stack( size_t stack, size_t size )
{
    assert( stack < N_STACKS );
    assert( stacks[ stack ].size == 0 );
    stacks[ stack ].size = size;
    stacks[ stack ].stack =
        (STACK_TYPE *)malloc( size * sizeof( STACK_TYPE ) );
    assert( stacks[ stack ].stack != NULL );
    stacks[ stack ].top_element = -1;
}

/*
 **
 **     destroy_stack
 **
 */
void
destroy_stack( size_t stack )
{
    assert( stack < N_STACKS );
    assert( stacks[ stack ].size > 0 );
    stacks[ stack ].size = 0;
    free( stacks[ stack ].stack );
    stacks[ stack ].stack = NULL;
}

/*
 **
 **     push
 **
 */
void
push( size_t stack, STACK_TYPE value )
{
    assert( !is_full( stack ) );
    stacks[ stack ].top_element += 1;
    stacks[ stack ].stack[ stacks[ stack ].top_element ] = value;
}

/**
 * pop
 */
void
pop( size_t stack )
{
    assert( !is_empty( stack ) );
    stacks[ stack ].top_element -= 1;
}

/**
 * top
 */
STACK_TYPE top( size_t stack )
{
    assert( !is_empty( stack ) );
    return stacks[ stack ].stack[ stacks[ stack ].top_element ];
}

/**
 * is_empty
 */
int
is_empty( size_t stack )
{
    assert( stack < N_STACKS );
    assert( stacks[ stack ].size > 0 );
    return stacks[ stack ].top_element == -1;
}

/**
 * is_full
 */
int
is_full( size_t stack )
{
    assert( stack < N_STACKS );
    assert( stacks[ stack ].size > 0 );
    return stacks[ stack ].top_element == stacks[ stack ].size - 1;
}
```

### 解答 17.4b

d_10stak.c

- 5. 因为可能需要遍历两个子树，因此适合使用递归函数。此函数用于链式实现。

```c
/**
 * Count the number of nodes in a linked binary search tree.
 */

/*
 **
 ** This helper function takes the root of the tree we're currently working
 ** on as an argument.
 */
int
count_nodes( TreeNode *tree )
{
    if( tree == NULL )
        return 0;

    return 1 + count_nodes( tree->left ) + count_nodes( tree->right );
}

int
number_of_nodes()
{
    return count_nodes( tree );
}
```

### 解答 17.5 count.c

- 7. 必须检查每个节点的值，确保其不太大也不太小。实现此目的的一种方法是，在函数的每次递归调用中传递允许的最小值和最大值。这种方法的问题是首次调用的初始化：所示解法使用最大和最小整数常量来解决此问题。对于其他数据类型，情况可能并非如此简单。此函数是为链式实现编写的。

```c
/*
 ** Check a linked binary search tree for validity.
 */

/*
 ** This helper function checks the validity of one node, using minimum and
 ** maximum values passed in from the caller.
 */
int
check_bst_subtree( TreeNode *node, int min, int max )
{
    /*
     ** Empty trees are always valid.
     */
    if( node == NULL )
        return TRUE;

    /*
     ** Check the validity of this node.
     */
    if( node->value < min || node->value > max )
        return FALSE;

    /*
     ** Check the validity of the subtrees.
     */
    if( !check_bst_subtree( node->left, min, node->value - 1 ) ||
        !check_bst_subtree( node->right, node->value + 1, max ) )
        return FALSE;

    return TRUE;
}

/*
** Check the validity of a binary search tree.
*/
int
check_bst_tree()
{
    return check_bst_subtree( tree, INT_MIN, INT_MAX );
}
```

### 解答 17.7

chk_bst.c

- 8. 这很困难，但递归大有帮助。

```c
/* Delete a node from an arrayed binary search tree
*/
void
delete( TREE_TYPE value )
{
    int     current;
    int     left;
    int     right;
    int     left_subtree_empty;
    int     right_subtree_empty;

    /** First, locate the value.  It must exist in the tree or this routine
    ** will abort the program.
    */
    current = 1;

    while( tree[ current ] != value ) {
        if( value < tree[ current ] )
            current = left_child( current );
        else
            current = right_child( current );
        assert( current < ARRAY_SIZE );
        assert( tree[ current ] != 0 );
    }

    /** We've found the value.  If it is a leaf, simply set it to zero.
    ** Otherwise, if its left subtree is not empty, replace the node's value
    ** with the rightmost (largest) child from its left subtree, and then
    ** delete that node. Otherwise, replace the value with the leftmost
    ** (smallest) child from its right subtree, and delete that node.
    */
    left = left_child( current );
    right = right_child( current );
    left_subtree_empty = left > ARRAY_SIZE || tree[ left ] == 0;
    right_subtree_empty = right > ARRAY_SIZE || tree[ right ] == 0;

    if( left_subtree_empty && right_subtree_empty )
    {
        /**
        * The value has no children; simply set it to zero.
        */
        tree[ current ] = 0;
    }
    else
    {
        int    this_child;
        int    next_child;

        if( !left_subtree_empty )
        {
            /**
            ** The left subtree is nonempty. Find its rightmost
            ** child.
            */
            this_child = left;
            next_child = right_child( this_child );

            while( next_child < ARRAY_SIZE
                   && tree[ next_child ] != 0 )
            {
                this_child = next_child;
                next_child = right_child( this_child );
            }
        }
        else
        {
            /**
            ** The right subtree is nonempty. Find its leftmost
            ** child.
            */
            this_child = right;
            next_child = left_child( this_child );

            while( next_child < ARRAY_SIZE
                   && tree[ next_child ] != 0 )
            {
                this_child = next_child;
                next_child = left_child( this_child );
            }
        }

        /**
        ** Delete the child and replace the current value with
        ** this_child's value.
        */
        value = tree[ this_child ];

        delete( value );
        tree[ current ] = value;
    }
}
```

### 解答 17.8

- 9. 最好使用后序遍历来完成。不幸的是，遍历函数的接口传递的是节点值的指针，而不是包含该值的节点的指针，因此我们必须自己编写。

```c
/*
** Destroy a linked binary search tree.
*/

/*
** Do one level of a post-order traverse to destroy the tree. This helper
** function is needed to save the information of which node we're currently
** processing; this is not a part of the client's interface.
*/
static void
do_destroy_tree( TreeNode *current )
{
    if( current != NULL ) {
        do_destroy_tree( current->left );
        do_destroy_tree( current->right );
        free( current );
    }
}

/*
** Destroy the entire tree.
*/
void
destroy_tree()
{
    do_destroy_tree( tree );
}
```

### 解答 17.9

- 10. 这比基于数组的树删除稍微容易一些，因为我们可以仅通过更改指针来重新排列值；值不需要在数组中移动。

```c
/*
** Delete a node from a linked binary search tree
*/
void
delete( TREE_TYPE value )
{
    TreeNode *current;
```

### 解答 17.10

```c
TreeNode    **link;

/*
** First, locate the value.  It must exist in the tree or this routine
** will abort the program.
*/
link = &tree;

while( (current = *link) != NULL && value != current->value ) {
    if( value < current->value )
        link = &current->left;
    else
        link = &current->right;
}

assert( current != NULL );

/*
** We've found the value.  See how many children it has.
*/
if( current->left == NULL && current->right == NULL ) {
    /*
    ** It is a leaf; no children to worry about!
    */
    *link = NULL;
    free( current );
}

else if( current->left == NULL || current->right == NULL ) {
    /*
    ** The node has only one child, so the parent will simply
    ** inherit it.
    */
    if( current->left != NULL )
        *link = current->left;
    else
        *link = current->right;
    free( current );
}

else {
    /*
    ** The node has two children!  Replace its value with the
    ** largest value from its left subtree, and then delete that
    ** node instead.
    */
    TreeNode    *this_child;
    TreeNode    *next_child;

    this_child = current->left;
    next_child = this_child->right;
    while( next_child != NULL ) {
        this_child = next_child;
        next_child = this_child->right;
    }
}
```



/*
 * Delete the child and replace the current value with
 * this_child's value.
 */
value = this_child->value;
delete( value );
current->value = value;
}
}

### 解决方案 17.10

```
/*
 * GENERIC implementation of a stack with a static array.  The array size is
 * given as one of the arguments when the stack is instantiated.
 */
#include <assert.h>

/**
 * Interface
 *
 * This macro declares the prototypes and data types needed for a stack of
 * one specific type.  It should be invoked ONCE (per source file) for each
 * different stack type used in that source file.  The suffix is appended
 * to each of the function names; it must be chosen by the user so as to
 * give unique names for each different type used.
 */
#define GENERIC_STACK_INTERFACE( STACK_TYPE, SUFFIX ) \
typedef struct { \
  STACK_TYPE  *stack; \
  int         top_element; \
  int         stack_size; \
} STACK##SUFFIX; \
void push##SUFFIX( STACK##SUFFIX *stack, STACK_TYPE value ); \
void pop##SUFFIX( STACK##SUFFIX *stack ); \
STACK_TYPE top##SUFFIX( STACK##SUFFIX *stack ); \
int is_empty##SUFFIX( STACK##SUFFIX *stack ); \
int is_full##SUFFIX( STACK##SUFFIX *stack );

/**
 * Implementation
 *
 * This macro defines the functions to manipulate a stack of a specific
 * type.  It should be invoked ONCE (per entire program) for each different
 * stack type used in the program.  The suffix must be the same one used in
 * the interface declaration.
 */
#define GENERIC_STACK_IMPLEMENTATION( STACK_TYPE, SUFFIX ) \
 \
 void \
 push##SUFFIX( STACK##SUFFIX *stack, STACK_TYPE value ) \
{
    assert( !is_full##SUFFIX( stack ) );
    stack->top_element += 1;
    stack->stack[ stack->top_element ] = value;
}

void
pop##SUFFIX( STACK##SUFFIX *stack )
{
    assert( !is_empty##SUFFIX( stack ) );
    stack->top_element -= 1;
}

STACK_TYPE top##SUFFIX( STACK##SUFFIX *stack )
{
    assert( !is_empty##SUFFIX( stack ) );
    return stack->stack[ stack->top_element ];
}

int
is_empty##SUFFIX( STACK##SUFFIX *stack )
{
    return stack->top_element == -1;
}

int
is_full##SUFFIX( STACK##SUFFIX *stack )
{
    return stack->top_element == stack->stack_size - 1;
}
```

### 解决方案 17.11

```
/*
 * Stacks
 *
 *     This macro creates the data needed for a single stack.  It is invoked
 *     once per stack.  NAME is the name by which you refer to the stack in
 *     subsequent function calls, and STACK_SIZE is the size you want the stack
 *     to be.  STACK_TYPE is the type of data stored on the stack, and the
 *     SUFFIX must be the same one given in the interface declaration for this
 *     STACK_TYPE.
 *
 */

#define GENERIC_STACK( NAME, STACK_SIZE, STACK_TYPE, SUFFIX ) \
    static STACK_TYPE    NAME##stack[ STACK_SIZE ]; \
    STACK##SUFFIX    NAME = { NAME##stack, -1, STACK_SIZE };
```

## 运行时环境

### 18.1 问题

- 1. 答案取决于具体环境。RISC 架构通常在参数传递方面有有趣的策略，尽管 C 语言的语义并不总是允许编译器编写者充分利用所有这些策略。
- 2. 答案取决于具体环境。
- 3. 答案取决于具体环境。
- 4. 答案取决于具体环境。
- 7. 汇编语言程序仅在代码大小和执行速度上可能比 C 程序更高效。更重要的是，使用高级语言的程序员比使用汇编语言的程序员高效得多。汇编语言程序员不太可能完成当今常见规模的软件，因此代码小而快这一点无关紧要。

### 18.2 编程练习

- 1. 答案取决于具体环境。
- 2. 答案取决于具体环境。

