
Like an **unsigned int**, there also exists a **short unsigned int** and a **long unsigned int**. By default, a **short int** is a **signed short int** and a **long int** is a **signed long int**.

## Chars, signed and unsigned

Parallel to **signed** and **unsigned ints** (either **short** or **long**), there also exist **signed** and **unsigned chars**, both occupying one byte each, but having different ranges. To begin with, it might appear strange as to how a **char** can have a sign. Consider the statement

```
char ch = 'A' ;
```

Here what gets stored in **ch** is the binary equivalent of the ASCII / Unicode value of 'A' (i.e. binary of 65). And if 65's binary can be stored, then '-54's binary can also be stored (in a **signed char**).

A **signed char** is same as an ordinary **char** and has a range from -128 to +127; whereas, an **unsigned char** has a range from 0 to 255. Let us now see a program that illustrates this range:

```
#include <stdio.h>
int main()
{
    char ch = 291 ;
    printf ( "%d %c\n", ch, ch ) ;
    return 0 ;
}
```

What output do you expect from this program? Possibly, 291 and the character corresponding to it. Well, not really. Surprised? The reason is that **ch** has been defined as a **char**, and a **char** cannot take a value bigger than +127. Hence when value of **ch** exceeds +127, an appropriate value from the other side of the range is picked up and stored in **ch**. This value in our case happens to be 35, hence 35 and its corresponding character #, gets printed out.

Here is another program that would make the concept clearer.

```
#include <stdio.h>
int main()
{
    char ch ;
    for ( ch = 0 ; ch <= 255 ; ch++ )
    printf ( " %d %c \n", ch, ch ) ;
    return 0 ;
}
```

This program should output ASCII values and their corresponding characters. Well, No! This is an indefinite loop. The reason is that ch has been defined as a char, and a char cannot take values bigger than +127. Hence when value of ch is +127 and we perform ch++ it becomes -128 instead of +128. -128 is less than 255, hence the condition is still satisfied. Here onwards ch would take values like -127, -126, -125 ... -2, -1, 0, +1, +2, ... +127, -128, -127, etc. Thus the value of ch would keep oscillating between -128 to +127, thereby ensuring that the loop never gets terminated. How do you overcome this difficulty? Would declaring ch as an unsigned char solve the problem? Even this would not serve the purpose since when ch reaches a value 255, ch++ would try to make it 256 which cannot be stored in an unsigned char. Thus the only alternative is to declare ch as an int. However, if we are bent upon writing the program using unsigned char, it can be done as shown below. The program is definitely less elegant, but workable all the same.

```
#include <stdio.h>
int main()
{
    unsigned char ch ;
    for ( ch = 0 ; ch <= 254 ; ch++ )
    printf ( " %d %c \n", ch, ch ) ;
    printf ( " %d %c \n", ch, ch ) ;
    return 0 ;
}
```

## Floats and Doubles

A float occupies four bytes in memory and can range from -3.4e38 to +3.4e38. If this is insufficient, then C offers a double data type that occupies 8 bytes in memory and has a range from -1.7e308 to +1.7e308. A variable of type double can be declared as,

```
double a, population ;
```

If the situation demands usage of real numbers that lie even beyond the range offered by double data type, then there exists a long double that can range from -1.7e4932 to +1.7e4932. A long double occupies 10 bytes in memory.

You would see that most of the times in C programming, one is required to use either chars or ints and cases where floats, doubles or long doubles would be used are indeed rare.

Let us now write a program that puts to use all the data types that we have learnt in this chapter. Go through the following program carefully, which shows how to use these different data types. Note the format specifiers used to input and output these data types.

```
#include <stdio.h>
int main()
{
    char c ;
    unsigned char d ;
    int i ;
    unsigned int j ;
    short int k ;
    unsigned short int l ;
    long int m ;
    unsigned long int n ;
    float x ;
    double y ;
    long double z ;
    /* char */
    scanf ( " %c %c", &c, &d ) ;
    printf ( " %c %c\n", c, d ) ;
    /* int */
    scanf ( " %d %u", &i, &j ) ;
    printf ( " %d %u\n", i, j ) ;
    /* short int */
    scanf( "%d%u", &k, &l ) ;
    printf( "%d %u\n", k, l ) ;

    /* long int */
    scanf( "%ld%lu", &m, &n ) ;
    printf( "%ld %lu\n", m, n ) ;

    /* float, double, long double */
    scanf( "%f %lf %Lf", &x, &y, &z ) ;
    printf( "%f %lf %Lf\n", x, y, z ) ;
}
```

The essence of all the data types that we have learnt so far has been captured in Figure 11.2.

| Data Type | Range | Bytes | Format |
| :--- | :--- | :--- | :--- |
| signed char | -128 to +127 | 1 | %c |
| unsigned char | 0 to 255 | 1 | %c |
| short signed int | -32768 to +32767 | 2 | %d |
| short unsigned int | 0 to 65535 | 2 | %u |
| signed int | -2147483648 to +2147483647 | 4 | %d |
| unsigned int | 0 to 4294967295 | 4 | %u |
| long signed int | -2147483648 to +2147483647 | 4 | %ld |
| long unsigned int | 0 to 4294967295 | 4 | %lu |
| float | -3.4e38 to +3.4e38 | 4 | %f |
| double | -1.7e308 to +1.7e308 | 8 | %lf |
| long double | -1.7e4932 to +1.7e4932 | 10 | %Lf |
| Note: The sizes and ranges of int, short and long are compiler dependent. Sizes in this figure are for 32-bit compiler. | | | |

Figure 11.2

## A Few More Issues...

Having seen all the variations of the primary types let us take a look at some more related issues.

- (a) We saw earlier that size of an integer is compiler dependent. This is even true in case of chars and floats. Also, depending upon the microprocessor for which the compiler targets its code the accuracy of floating point calculations may change. For example, the result of 22.0/7.0 would be reported more accurately by Visual Studio compiler as compared to TC/TC++ compilers. This is because TC/TC++ targets its compiled code to 8088/8086 (16-bit) microprocessors. Since these microprocessors do not offer floating point support, TC/TC++ performs all float operations using a software package called Floating Point Emulator. This emulator has limitations and hence produces less accurate results. Also, this emulator becomes part of the EXE file, thereby increasing its size. In addition to this increased size there is a performance penalty since this bigger code would take more time to execute.

- (b) If you look at ranges of chars and ints there seems to be one extra number on the negative side. This is because a negative number is always stored as 2's complement of its binary. For example, let us see how -128 is stored. Firstly, binary of 128 is calculated (10000000), then its 1's complement is obtained (01111111). A 1's complement is obtained by changing all 0s to 1s and 1s to 0s. Finally, 2's complement of this number, i.e. 10000000, gets stored. A 2's complement is obtained by adding 1 to the 1's complement. Thus, for -128, 10000000 gets stored. This is an 8-bit number and it can be easily accommodated in a char. As against this, +128 cannot be stored in a char because its binary 010000000 (left-most 0 is for positive sign) is a 9-bit number. However +127 can be stored as its binary 01111111 turns out to be a 8-bit number.

- (c) What happens when we attempt to store +128 in a char? The first number on the negative side, i.e. -128 gets stored. This is because from the 9-bit binary of +128, 010000000, only the right-most 8 bits get stored. But when 10000000 is stored the left-most bit is 1 and it is treated as a sign bit. Thus the value of the number becomes -128 since it is indeed the binary of -128, as can be understood from (b) above. Similarly, you can verify that an attempt to store +129 in a char results in storing -127 in it. In general, if we exceed the range from positive side we end up on the negative side. Vice versa is also true. If we exceed the range from negative side we end up on positive side.

## Storage Classes in C

We have already said all that needs to be said about constants, but we are not finished with variables. To fully define a variable, one needs to mention not only its 'type' but also its 'storage class'. In other words, not only do all variables have a data type, they also have a 'storage class'.

We have not mentioned storage classes yet, though we have written several programs in C. We were able to get away with this because storage classes were defaults. If we don't specify the storage class of a variable in its declaration, the compiler will assume a storage class depending on the context in which the variable is used. Thus, variables have certain default storage classes.

From C compiler's point of view, a variable name identifies some physical location within the computer where the string of bits representing the variable's value is stored. There are basically two kinds of locations in a computer where such a value may be kept— Memory and CPU registers. It is the variable's storage class that determines in which of these two types of locations, the value is stored.

Moreover, a variable's storage class tells us:

- (a) Where the variable would be stored.
- (b) What will be the initial value of the variable, if initial value is not specifically assigned. (i.e. the default initial value).
- (c) What is the scope of the variable; i.e. in which functions the value of the variable would be available.
- (d) What is the life of the variable; i.e. how long would the variable exist.

There are four storage classes in C:

- (a) Automatic storage class
- (b) Register storage class
- (c) Static storage class
