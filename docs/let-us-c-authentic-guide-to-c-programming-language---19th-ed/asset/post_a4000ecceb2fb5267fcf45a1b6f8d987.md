
The essence of all the data types that we have learnt so far has been captured in Figure 11.1.

| Data Type | Range | Bytes | Format |
| :--- | :--- | :--- | :--- |
| signed char | -128 to +127 | 1 | %c |
| unsigned char | 0 to 255 | 1 | %c |
| short signed int | -32768 to +32767 | 2 | %hd |
| short unsigned int | 0 to 65535 | 2 | %hu |
| signed int | -2147483648 to +2147483647 | 4 | %d |
| unsigned int | 0 to 4294967295 | 4 | %u |
| long signed int | -2147483648 to +2147483647 | 4 | %ld |
| long unsigned int | 0 to 4294967295 | 4 | %lu |
| long long signed int | -9223372036854775808 to 9223372036854775807 | 8 | %lld |
| long long unsigned int | 0 to 18446744073709551615 | 8 | %llu |
| float | -3.4e38 to +3.4e38 | 4 | %f |
| double | -1.7e308 to +1.7e308 | 8 | %lf |
| long double | -1.7e4932 to +1.7e4932 | 10 | %Lf |

Figure 11.1 Data types in C.

## A Few More Issues...

Having seen all the variations of the primary types let us take a look at some more related issues.

- (a) In the ranges of chars and ints, there is an extra number on the negative side. This is because a negative number is stored as 2's complement of its binary. For example, let us see how -128 is stored. Firstly, binary of 128 is calculated (10000000), then it's 1's complement is obtained (01111111). A 1's complement is obtained by changing all 0s to 1s and 1s to 0s. Then 2's complement is obtained by adding 1 to the 1's complement. Thus, for -128, 10000000 gets stored. This is an 8-bit number and it can be easily accommodated in a char. As against this, +128 cannot be stored in a char because its binary 010000000 (left-most 0 is for positive sign) is a 9-bit number. However, +127 can be stored as its binary 01111111 turns out to be an 8-bit number.

- (b) What happens when we attempt to store +128 in a char? The first number on the negative side, i.e., -128 gets stored. This is because from the 9-bit binary of +128, 010000000, only the right-most 8 bits get stored. But when 100000000 is stored, the left-most bit is 1 and it is treated as a sign bit. Thus, the number becomes -128 since it is indeed the binary of -128, as can be understood from (b) above. Similarly, you can verify that an attempt to store +129 in a char results in storage -127 in it. In general, if we exceed the range from positive side we end up on the negative side. Vice versa is also true. If we exceed the range from negative side, we end up on positive side.

- (c) Sometimes, we come across situations where the constant is small enough to be an int, but still we want to give it to be treated as long. In such cases, we add the suffix 'L' or 'l' at the end of the number, as in 23L. Likewise, 3.14 is double by default. To treat it as a float we should use 3.14f, and 3.14L or 3.14l to treat it as a long double.

## Storage Classes in C

We have already said all that needs to be said about constants, but we are not finished with variables. To fully define a variable, one needs to mention not only its 'type' but also its 'storage class'.

In our programs, we didn't mention storage class of the variables used. We were able to get away with this because storage classes have defaults. If we don't specify the storage class of a variable while defining it, the compiler will assume a storage class depending on where the variable is being defined.

A variable's storage class tells us the following things about the variable:

- (a) Where would the variable be stored.
- (b) What would be the default initial value of the variable.
- (c) What would be the scope of the variable; i.e., to which statements the value of the variable would be available.
- (d) What would be the life of the variable; i.e., how long would the variable exist.

There are four storage classes in C:

- (a) Automatic storage class
- (b) Register storage class
- (c) Static storage class
- (d) External storage class

Let us examine these storage classes one by one.

### Automatic Storage Class

The features of an automatic storage class variable are as follows:

| Feature | Description |
| :--- | :--- |
| Storage | Memory. |
| Default value | An unpredictable value, often called a garbage value. |
| Scope | Local to the block in which the variable is defined. |
| Life | Till the control remains within the block in which the variable is defined. |

Following program indicates how an automatic storage class variable is declared, and the fact that if the variable is not initialized, it contains a garbage value.

```c
#include <stdio.h>
int main( )
{
    auto int i, j ;
    printf( "%d %d\n", i, j ) ;
    return 0 ;
}
```

The output of the above program could be...

```
1211 221
```

where, 1211 and 221 are garbage values of i and j. When you run this program, you may get different output depending upon what garbage values lay at addresses allocated to the variables. Note that the keyword for this storage class is auto, and not automatic.

Scope and life of an automatic variable can be understood through the following program:

```c
#include <stdio.h>
int main( )
{
    auto int i = 1;
    {
        auto int i = 2;
        {
            auto int i = 3 ;
            printf ( "%d", i ) ;
        }
        printf ( "%d ", i ) ;
    }
    printf ( "%d\n", i ) ;
    return 0 ;
}
```

The output of the above program would be 3 2 1. Note that the Compiler treats the three i's as different variables, since they are defined in different blocks. All three i's are available to the innermost printf( ). This is because the innermost printf( ) lies in all the three blocks (a block is all statements enclosed { }) in which the three i's are defined. This printf( ) prints 3 because all three i's are available, the one which is most local (nearest to printf( )) is given a priority.

Once the control comes out of the innermost block, the variable i with value 3 dies, and hence the i in the second printf( ) refers to i with value 2. Similarly, when the control comes out of the next innermost block, the third printf( ) refers to the i with value 1.

### Register Storage Class

The features of a register storage class variable are as follows:

- Storage: CPU registers.
- Default value: Garbage value.
- Scope: Local to the block in which the variable is defined.
- Life: Till the control remains within the block in which the variable is defined.

A value stored in a CPU register is accessed faster than the one that is stored in memory. Therefore, if a variable is used at many places in a program, it is better to declare its storage class as register. A good example of frequently used variables is loop counters. We can name their storage class as register as shown below.

```c
register int i ;
for ( i = 1 ; i <= 10 ; ++i )
    printf ( "%d\n", i ) ;
```

Though i is of register storage class, we cannot say for sure that its value would be stored in a CPU register. That is because the number of CPU registers are limited, and they may be busy doing some other tasks. In such an event, i works as if its storage class is auto.

A float value requires 4 bytes. So, it cannot be stored in a CPU register if the microprocessor has 16-bit CPU registers. If you use register storage class for a float in such a case, you won't get any error messages. Instead, the compiler would treat it as an auto storage class variable.

Also, regardless of whether a variable gets a place in CPU register or not, we can never use & on a register storage class variable.

### Static Storage Class

The features of a static storage class variable are as follows:

| Feature | Description |
|---|---|
| Storage | Memory. |
| Default value | Zero. |
| Scope | Local to the block in which the variable is defined. |
| Life | Value of the variable persists between different function calls. |

The following program shows the static storage class in action:

```c
#include <stdio.h>
void increment( );
int main( )
{
    increment( );
    increment( );
    increment( );
    return 0 ;
}
void increment( )
