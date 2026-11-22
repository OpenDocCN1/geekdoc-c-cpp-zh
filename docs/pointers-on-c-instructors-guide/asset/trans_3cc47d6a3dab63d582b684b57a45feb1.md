

} 
 } 
 return NULL; 
 }

## 解决方案 6.1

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

## 解决方案 6.4

- 5. 此程序也只计算奇数，因此位数组的大小仅为原本的一半。请注意在 SIZE 的声明中使用 CHAR_BIT 以获取每个字符的位数。在此声明中加一，可确保即使所需位数不能被 CHAR_BIT 整除，数组中也有足够的字符。最初将整个数组设置为 TRUE 的循环本可以逐位完成，但逐字节完成更快。如果将数组声明为整数，速度会更快，但是在调用位数组函数时，您将不得不将参数强制转换为字符指针。

```
/*
** Sieve of Eratosthenes -- compute prime numbers using a bit array.
*/
#include <stdio.h>
#include <stdlib.h>
```

## 解决方案 6.5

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

