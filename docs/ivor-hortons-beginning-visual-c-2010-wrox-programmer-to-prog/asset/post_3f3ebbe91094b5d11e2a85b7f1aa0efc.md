
casting used extensively (it’s still part of the language and you will see it in MFC code for historical reasons), I strongly recommend that you stick to using only the new casts in your code.

## THE AUTO KEYWORD

You can use the auto keyword as the type of a variable in a definition statement and have its type deduced from the initial value you supply. Here are some examples:

```
auto n = 16; // Type is int
auto pi = 3.14159; // Type is double
auto x = 3.5f; // Type is float
auto found = false; // Type is bool
```

In each case, the type assigned to the variable you are defining is the same as that of the literal used as the initializer. Of course, when you use the auto keyword in this way, you must supply an initial value for the variable.

Variables defined using the auto keyword can also be specified as constants:

```
const auto e = 2.71828L; // Type is const long double
```

Of course, you can also use functional notation:

```
const auto dozen(12); // Type is const int
```

The initial value for a variable you define using the auto keyword can also be an expression:

```
auto factor(n*pi*pi); // Type is double
```

In this case, the definitions for the variables n and pi that are used in the initializing expression must precede this statement.

The auto keyword may seem at this point to be a somewhat trivial feature of C++, but you’ll see later in the book, especially in Chapter 10, that it can save a lot of effort in determining complicated variable types and make your code more elegant.

## DISCOVERING TYPES

The typeid operator enables you to discover the type of an expression. To obtain the type of an expression, you simply write typeid(expression), and this results in an object of type type_info that encapsulates the type of the expression. Suppose that you have defined variables x and y that are of type int and type double, respectively. The expression typeid(x*y) results in a type_info object representing the type of x*y, which by now you know to be double. Because the result of the typeid operator is an object, you can’t write it to the standard output stream just as it is. However, you can output the type of the expression x*y like this:

```
cout << "The type of x*y is " << typeid(x*y).name() << endl;
```

This will result in the output:

```
The type of x*y is double
```

You will understand better how this works when you have learned more about classes and functions in Chapter 7. When you use the typeid operator, you must add a #include directive for the typeinfo header file to your program:

```
#include <typeinfo>
```

This provides the definition for the type_info type that the typeid operator returns. You won't need to use the typeid operator very often, but when you do need it, it is invaluable.

## THE BITWISE OPERATORS

The bitwise operators treat their operands as a series of individual bits rather than a numerical value. They work only with integer variables or integer constants as operands, so only data types short, int, long, long long, signed char, and char, as well as the unsigned variants of these, can be used. The bitwise operators are useful in programming hardware devices, where the status of a device is often represented as a series of individual flags (that is, each bit of a byte may signify the status of a different aspect of the device), or for any situation where you might want to pack a set of on-off flags into a single variable. You will see them in action when you look at input/output in detail, where single bits are used to control various options in the way data is handled.

There are six bitwise operators:

| & bitwise AND | | bitwise OR | ^ bitwise exclusive OR |
|---|---|---|---|
| ~ bitwise NOT | >> shift right | << shift left |

The following sections take a look at how each of them works.

### The Bitwise AND

The bitwise AND, &, is a binary operator that combines corresponding bits in its operands in a particular way. If both corresponding bits are 1, the result is a 1 bit, and if either or both bits are 0, the result is a 0 bit.

The effect of a particular binary operator is often shown using what is called a truth table. This shows, for various possible combinations of operands, what the result is. The truth table for & is as follows:

| Bitwise AND | 0 | 1 |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 0 | 1 |

For each row and column combination, the result of & combining the two is the entry at the intersection of the row and column. You can see how this works in an example:

```
char letter1 = 'A', letter2 = 'Z', result = 0;
result = letter1 & letter2;
```

You need to look at the bit positions to see what happens. The letters 'A' and 'Z' correspond to hexadecimal values 0x41 and 0x5A, respectively. The way in which the bitwise AND operates on these two values is shown in Figure 2-9.

![](img/cd2ccde59e96c04ece6f9813fb59cffa_124_0.png)

You can confirm this by looking at how corresponding bits combine with & in the truth table. After the assignment, result will have the value 0x40, which corresponds to the character '@'.

Because the & produces zero if either bit is zero, you can use this operator to make sure that unwanted bits are set to 0 in a variable. You achieve this by creating what is called a "mask" and combining with the original variable using &. You create the mask by specifying a value that has 1 where you want to keep a bit, and 0 where you want to set a bit to zero. The result of AND-ing the mask with another integer will be 0 bits where the mask bit is 0, and the same value as the original bit in the variable where the mask bit is 1. Suppose you have a variable of type char where, for the purposes of illustration, you want to eliminate the high-order 4 bits, but keep the low-order 4 bits. This is easily done by setting up a mask as 0x0F and combining it with the value of letter using & like this:

```
letter = letter & 0x0F;
```

or, more concisely:

```
letter &= 0x0F;
```

If letter started out as 0x41, it would end up as 0x01 as a result of either of these statements. This operation is shown in Figure 2-10.

![](img/cd2ccde59e96c04ece6f9813fb59cffa_124_1.png)

The 0 bits in the mask cause corresponding bits in letter to be set to 0, and the 1 bits in the mask cause corresponding bits in letter to be kept as they are.

Similarly, you can use a mask of 0xF0 to keep the 4 high-order bits, and zero the 4 low-order bits. Therefore, this statement:

```
letter &= 0xF0;
```

will result in the value of letter being changed from 0x41 to 0x40.

### The Bitwise OR

The bitwise OR, |, sometimes called the inclusive OR, combines corresponding bits such that the result is a 1 if either operand bit is a 1, and 0 if both operand bits are 0. The truth table for the bitwise OR is:

| Bitwise OR | 0 | 1 |
|---|---|---|
| 0 | 0 | 1 |
| 1 | 1 | 1 |

You can exercise this with an example of how you could set individual flags packed into a variable of type int. Suppose that you have a variable called style of type short that contains 16 individual 1-bit flags. Suppose further that you are interested in setting individual flags in the variable style. One way of doing this is by defining values that you can combine with the OR operator to set particular bits on. To use in setting the rightmost bit, you can define:

```
short vredraw = 0x01;
```

For use in setting the second-to-rightmost bit, you could define the variable hredraw as:

```
short hredraw = 0x02;
```

So, you could set the rightmost two bits in the variable style to 1 with the statement:

```
style = hredraw | vredraw;
```

The effect of this statement is illustrated in Figure 2-11. Of course, to set the third bit of style to 1, you would use the constant 0x04.

Because the OR operation results in 1 if either of two bits is a 1, OR-ing the two variables together produces a result with both bits set on.

![](img/cd2ccde59e96c04ece6f9813fb59cffa_125_0.png)

FIGURE 2-11

A common requirement is to be able to set flags in a variable without altering any of the others that may have been set elsewhere. You can do this quite easily with a statement such as:

```
style |= hredraw | vredraw;
```

This statement will set the two rightmost bits of the variable style to 1, leaving the others at whatever they were before the execution of this statement.

### The Bitwise Exclusive OR

The exclusive OR, ^, is so called because it operates similarly to the inclusive OR but produces 0 when both operand bits are 1. Therefore, its truth table is as follows:

| Bitwise EOR | 0 | 1 |
|---|---|---|
| 0 | 0 | 1 |
| 1 | 1 | 0 |

Using the same variable values that we used with the AND, you can look at the result of the following statement:

```
result = letter1 ^ letter2;
```

This operation can be represented as:

```
letter1 0100 0001
letter2 0101 1010
```

EOR-ed together produce:

```
result 0001 1011
```

The variable result is set to 0x1B, or 27 in decimal notation.

The ^ operator has a rather surprising property. Suppose that you have two char variables, first with the value 'A', and last with the value 'Z', corresponding to binary values 0100 0001 and 0101 1010. If you write the statements,

```
first ^= last;       // Result first is 0001 1011
last ^= first;       // Result last is 0100 0001
first ^= last;       // Result first is 0101 1010
```

the result of these is that first and last have exchanged values without using any intermediate memory location. This works with any integer values.
