
## Chapter 4 Data Types and Expressions

A long double constant is written as a floating constant with an l or L immediately following, like so:

```
1.234e+7L
```

To display a long double, you use the l modifier. So %lf would display a long double value in floating-point notation, %le would display the same value in scientific notation, and %lg would tell NSLog to choose between %lf and %le.

The qualifier short, when placed in front of the int declaration, tells the Objective-C compiler that the particular variable being declared is used to store fairly small integer values. The motivation for using short variables is primarily one of conserving memory space, which can be an issue when the program needs a lot of memory and the amount of available memory is limited.

On some machines, a short int takes up half the amount of storage as a regular int variable does. In any case, you are guaranteed that the amount of space allocated for a short int will not be less than 16 bits.

No way exists to explicitly write a constant of type short int in Objective-C. To display a short int variable, place the letter h in front of any of the normal integer-conversion characters: %hi, %ho, or %hx. Alternatively, you can use any of the integer-conversion characters to display short ints because they can be converted into integers when they are passed as arguments to the NSLog routine.

The final qualifier that can be placed in front of an int variable is used when an integer variable will be used to store only positive numbers. The following declares to the compiler that the variable counter is used to contain only positive values:

```
unsigned int counter;
```

Restricting the use of an integer variable to the exclusive storage of positive integers extends the accuracy of the integer variable.

An unsigned int constant is formed by placing a u or U after the constant, like so:

```
0x00ffU
```

You can combine the u (or U) and l (or L) when writing an integer constant, so this tells the compiler to treat the constant 20000 as unsigned long:

```
20000UL
```

An integer constant that's not followed by any of the letters u, U, l, or L and that is too large to fit into a normal-sized int is treated as an unsigned int by the compiler. If it's too small to fit into an unsigned int, the compiler treats it as a long int. If it still can't fit inside a long int, the compiler makes it an unsigned long int.

When declaring variables to be of type long int, short int, or unsigned int, you can omit the keyword int. Therefore, the unsigned variable counter could have been equivalently declared as follows:

```
unsigned counter;
```

You can also declare char variables to be unsigned.

The signed qualifier can be used to explicitly tell the compiler that a particular variable is a signed quantity. Its use is primarily in front of the char declaration, and further discussion is beyond the scope of this book.

### Type id

The id data type is used to store an object of any type. In a sense, it is a generic object type. For example, this line declares number to be a variable of type id:

```
id number;
```

Methods can be declared to return values of type id, like so:

```
- (id) newObject: (id) type;
```

This declares an instance method called newObject that takes a single integer argument called type and returns a value of type id. Note that id is the default type for return and argument type declarations. So, the following declares a class method that returns a value of type id:

```
+ allocWithZone:
```

The id data type is an important data type used often in this book. We mention it in passing here for the sake of completeness. The id type is the basis for very important features in Objective-C known as polymorphism and dynamic binding, which Chapter 9, “Polymorphism, Dynamic Typing, and Dynamic Binding,” discusses extensively.

Table 4.1 summarizes the basic data types and qualifiers.

| Type | Constant Examples | NSLog chars |
| :--- | :--- | :--- |
| char | 'a', '\n' | %c |
| short int | — | %hi, %hx, %ho |
| unsigned short int | — | %hu, %hx, %ho |
| int | 12, -97, 0xFFE0, 0177 | %i, %x, %o |
| unsigned int | 12U, 100U, 0xFFu | %u, %x, %o |
| long int | 12L, 2001, 0xFFfL | %li, %lx, %lo |
| unsigned long int | 12LU, 100Ux, 0xFFuL | %lu, %lx, %lo |
| long long int | 0xE5e5e5e5LL, 500ll | %lli, %llx, %llo |
| unsigned long long int | 12Ull, 0xFeeULL | %llu, %llx, %llo |
| float | 12.34, 3.1e-5, 0x1.5p10, 0x1.5P-1 | %f, %e, %g, %a |
| double | 12.34, 3.1e-5, 0x.1p3 | %f, %e, %g, %a |
| long double | 12.341, 3.1e-5l | %Lf, %Le, %Lg |
| id | nil | %p |

### Arithmetic Expressions

In Objective-C, just as in virtually all programming languages, the plus sign (+) is used to add two values, the minus sign (-) is used to subtract two values, the asterisk (*) is used to multiply two values, and the slash (/) is used to divide two values. These operators are known as binary arithmetic operators because they operate on two values or terms.

### Operator Precedence

You have seen how a simple operation such as addition can be performed in Objective-C. The following program further illustrates the operations of subtraction, multiplication, and division. The last two operations performed in the program introduce the notion that one operator can have a higher priority, or precedence, over another operator. In fact, each operator in Objective-C has a precedence associated with it.

This precedence is used to determine how an expression that has more than one operator is evaluated: The operator with the higher precedence is evaluated first. Expressions containing operators of the same precedence are evaluated either from left to right or from right to left, depending on the operator. This is known as the associative property of an operator. Appendix B provides a complete list of operator precedences and their rules of association.

### Program 4.2

```
// Illustrate the use of various arithmetic operators

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int   a = 100;
    int   b = 2;
    int   c = 25;
    int   d = 4;
    int   result;

    result = a - b;       //subtraction
    NSLog (@"a - b = %i", result);

    result = b * c;       //multiplication
    NSLog (@"b * c = %i", result);

    result = a / c;       //division
    NSLog (@"a / c = %i", result);

    result = a + b * c;    //precedence
    NSLog (@"a + b * c = %i", result);
    NSLog (@"a * b + c * d = %i", a * b + c * d);
    [pool drain];
    return 0;
}
```

### Program 4.2 Output

```
a - b = 98
b * c = 50
a / c = 4
a + b * c = 150
a * b + c * d = 300
```

After declaring the integer variables a, b, c, d, and result, the program assigns the result of subtracting b from a to result and then displays its value with an appropriate NSLog call.

The next statement has the effect of multiplying the value of b by the value of c and storing the product in result:

```
result = b * c;
```

The result of the multiplication is then displayed using a NSLog call that should be familiar to you by now.

The next program statement introduces the division operator, the slash. The NSLog statement displays the result of 4, obtained by dividing 100 by 25, immediately following the division of a by c.

Attempting to divide a number by zero results in abnormal termination or an exception when the division is attempted. Even if the program does not terminate abnormally, the results obtained by such a division are meaningless. In Chapter 6, “Making Decisions,” you’ll see how you can check for division by zero before the division operation is performed. If the divisor is determined to be zero, an appropriate action can be taken and the division operation can be averted.

This expression does not produce the result of 2550 (102 x 25); instead, the result displayed by the corresponding NSLog statement is shown as 150.

```
a + b * c
```

This is because Objective-C, like most other programming languages, has rules for the order of evaluating multiple operations or terms in an expression. Evaluation of an expression generally proceeds from left to right. However, the operations of multiplication and division are given precedence over the operations of addition and subtraction. Therefore, the system evaluates the expression
