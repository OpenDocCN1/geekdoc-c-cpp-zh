
## Chapter 4 Data Types and Expressions

```
}
    accumulator = value;
}

-(void) clear
{
    accumulator = 0;
}

-(double) accumulator
{
    return accumulator;
}

-(void) add: (double) value
{
    accumulator += value;
}

-(void) subtract: (double) value
{
    accumulator -= value;
}

-(void) multiply: (double) value
{
    accumulator *= value;
}

-(void) divide: (double) value
{
    accumulator /= value;
}

@end

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    deskCalc = [[Calculator alloc] init];

    [deskCalc clear];
    [deskCalc setAccumulator: 100.0];
    [deskCalc add: 200.0];
    [deskCalc divide: 15.0];
    [deskCalc subtract: 10.0];
    [deskCalc multiply: 3];
    NSLog (@"The result is %g", [deskCalc accumulator]);
    [deskCalc release];

    [pool drain];
    return 0;
}
```

### Program 4.6 Output

The result is 50

The calculator class has only one instance variable, a double value that holds the value of the accumulator. The method definitions themselves are quite straightforward.

Notice the message that invokes the multiply method:

```
[deskCalc multiply: 5];
```

The argument to the method is an integer, yet the method expects a double. No problem here because numeric arguments to methods are automatically converted to match the type expected. A double is expected by multiply:, so the integer value 5 is automatically converted to a double precision floating value when the function is called. Even though this automatic conversion takes place, it's better programming practice to supply the correct argument types when invoking methods.

Realize that, unlike the Fraction class, in which you might work with many different fractions, you might want to work with only a single calculator object in your program. Yet it still makes sense to define a new class to make working with this object easy. At some point, you might want to add a graphical front end to your calculator so the user can actually click buttons on the screen, such as the calculator application you probably have installed on your system or phone.

In several of the exercises that follow, you'll see that one additional benefit of defining a calculator class has to do with the ease of extending it.

### Bit Operators

Various operators in the Objective-C Language work with the particular bits inside a number. Table 4.2 presents these operators.

### Table 4.2 Bit Operators

| Symbol | Operation |
|--------|-----------|
| `&` | Bitwise AND |
| `\|` | Bitwise inclusive-OR |
| `^` | Bitwise exclusive-OR |
| `~` | Ones complement |
| `<<` | Left shift |
| `>>` | Right shift |

All the operators listed in Table 4.2, with the exception of the ones complement operator (~), are binary operators and, as such, take two operands. Bit operations can be performed on any type of integer value but cannot be performed on floating-point values.

### The Bitwise AND Operator

When two values are ANDed, the binary representations of the values are compared bit by bit. Each corresponding bit that is a 1 in the first value and a 1 in the second value produce a 1 in the corresponding bit position of the result; anything else produces a 0. If b1 and b2 represent corresponding bits of the two operands, the following table, called a truth table, shows the result of b1 ANDed with b2 for all possible values of b1 and b2.

| b1 | b2 | b1 & b2 |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

For example, if w1 and w2 are defined as short ints, and w1 is set equal to hexadecimal 15 and w2 is set equal to hexadecimal 0c, then the following C statement assigns the value 0x04 to w3:

```
w3 = w1 & w2;
```

You can see this more easily by treating the values of w1, w2, and w3 as binary numbers. Assume that you are dealing with a short int size of 16 bits:

```
w1 0000 0000 0001 0101 & 0x15
w2 0000 0000 0000 1100 & 0x0c
-----------------------------
w3 0000 0000 0000 0100 0x04
```

Bitwise ANDing is frequently used for masking operations. That is, this operator can be used to easily set specific bits of a data item to 0. For example, the following statement assigns to w3 the value of w1 bitwise ANDed with the constant 3.

```
w3 = w1 & 3;
```

This has the effect of setting all the bits in w3, other than the rightmost 2 bits, to 0, and of preserving the rightmost 2 bits from w1.

As with all binary arithmetic operators in Objective-C, the binary bit operators can also be used as assignment operators by tacking on an equals sign. So the statement

```
word &= 15;
```

will perform the same function as

```
word = word & 15;
```

and will have the effect of setting all but the rightmost 4 bits of word to 0.

### The Bitwise Inclusive-OR Operator

When two values are bitwise Inclusive-ORed in Objective-C, the binary representation of the two values is once again compared bit by bit. This time, each bit that is a 1 in the first value `or` a 1 in the second value will produce a 1 in the corresponding bit of the result. The truth table for the Inclusive-OR operator is shown next.

| b1 | b2 | `b1 | b2` |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

So if `w1` is a `short int` equal to hexadecimal 19 and `w2` is a `short int` equal to hexadecimal 6a, then a bitwise Inclusive-OR of `w1` and `w2` will produce a result of hexadecimal 7b, as shown:

| w1 | 0000 0000 0001 1001 | 0x19 |
|---|---|---|
| w2 | 0000 0000 0110 1010 | 0x6a |
| | 0000 0000 0111 1011 | 0x7b |

Bitwise Inclusive-ORing, frequently called just bitwise ORing, is used to set some specified bits of a word to 1. For example, the following statement sets the three rightmost bits of `w1` to 1, regardless of the state of these bits before the operation was performed.

```
w1 = w1 | 07;
```

Of course, you could have used a special assignment operator in the statement, as in this statement:

```
w1 |= 07;
```

We defer a program example that illustrates the use of the Inclusive-OR operator until later.

### The Bitwise Exclusive-OR Operator

The bitwise Exclusive-OR operator, which is often called the XOR operator, works as follows: For corresponding bits of the two operands, if either bit is a 1—but not both bits—the corresponding bit of the result is a 1; otherwise, it is a 0. The truth table for this operator is shown.

| b1 | b2 | b1 ^ b2 |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

If w1 and w2 were set equal to hexadecimal 5e and d6, respectively, the result of w1 Exclusive-ORed with w2 would be hexadecimal e8, as illustrated:

```
w1 0000 0000 0101 1110 0x5e
w2 0000 0000 1101 0110 ^ 0xd6
--------------------------------
0000 0000 1110 1000 0xe8
```

### The Ones Complement Operator

The ones complement operator is a unary operator, and its effect is to simply “flip” the bits of its operand. Each bit of the operand that is a 1 is changed to a 0, and each bit that is a 0 is changed to a 1. The truth table is provided here simply for the sake of completeness.

| b1 | ~b1 |
|---|---|
| 0 | 1 |
| 1 | 0 |

If w1 is a short int that is 16 bits long and is set equal to hexadecimal a52f, then taking the ones complement of this value produces a result of hexadecimal 5ab0:

```
w1 1010 0101 0010 1111 0xa52f
~w1 0101 1010 1101 0000 0x5ab0
```

The ones complement operator is useful when you don’t know the precise bit size of the quantity that you are dealing with in an operation, and its use can help make a program less dependent on the particular size of an integer data type. For example, to set the low-order bit of an int called w1 to 0, you can AND w1 with an int consisting of all 1s except for a single 0 in the rightmost bit. So a statement in C such as this one works fine on machines on which an integer is represented by 32 bits:

```
w1 &= 0xFFFFFFFE;
```

If you replace the preceding statement with this one, w1 will be ANDed with the correct value on any machine:

```
w1 &= ~1;
```

This is because the ones complement of 1 will be calculated and will consist of as many leftmost 1 bits as necessary to fill the size of an int (31 leftmost bits on a 32-bit integer system).

Now it is time to show an actual program example that illustrates the use of the various bit operators (see Program 4.7).

### Program 4.7

```
// Bitwise operators illustrated
```

```
#import <Foundation/Foundation.h>
```
