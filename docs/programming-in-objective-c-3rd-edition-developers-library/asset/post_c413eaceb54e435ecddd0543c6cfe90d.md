
## Program 4.1

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int        integersVar = 100;
    float      floatingVar = 331.79;
    double     doubleVar = 8.44e+11;
    char       charVar = 'W';

    NSLog (@"integersVar = %i", integersVar);
    NSLog (@"floatingVar = %f", floatingVar);
    NSLog (@"doubleVar = %e", doubleVar);
    NSLog (@"doubleVar = %g", doubleVar);
    NSLog (@"charVar = %c", charVar);

    [pool drain];
    return 0;
}
```

## Program 4.1 Output

```
integersVar = 100
floatingVar = 331.790009
doubleVar = 8.440000e+11
doubleVar = 8.44e+11
charVar = W
```

In the second line of the program’s output, notice that the value of 331.79, which is assigned to floatingVar, is actually displayed as 331.790009. The reason for this inaccuracy is the particular way in which numbers are internally represented inside the computer. You have probably come across the same type of inaccuracy when dealing with numbers on your calculator. If you divide 1 by 3 on your calculator, you get the result .33333333, with perhaps some additional 3s tacked on at the end. The string of 3s is the calculator’s approximation to one third. Theoretically, there should be an infinite number of 3s. But the calculator can hold only so many digits, thus the inherent inaccuracy of the machine. The same type of inaccuracy applies here: Certain floating-point values cannot be exactly represented inside the computer’s memory.

## Qualifiers: long, long long, short, unsigned, and signed

If the qualifier long is placed directly before the int declaration, the declared integer variable is of extended range on some computer systems. An example of a long int declaration might be this:

```
long int factorial;
```

This declares the variable factorial to be a long integer variable. As with floats and doubles, the particular range of a long variable depends on your particular computer system.

To display the value of a long int using NSLog, the letter l is used as a modifier before the integer format characters. This means that the format characters %li can be used to display the value of a long int in decimal format.

You can also have a long long int variable, or even a long double variable to hold a floating point number with greater range.

The qualifier short, when placed in front of the int declaration, tells the Objective-C compiler that the particular variable being declared is used to store fairly small integer values. The motivation for using short variables is primarily one of conserving memory space, which can be an issue when the program needs a lot of memory and the amount of available memory is limited.

The final qualifier that can be placed in front of an int variable is used when an integer variable will be used to store only positive numbers. The following declares to the compiler that the variable counter is used to contain only positive values:

```
unsigned int counter;
```

Restricting the use of an integer variable to the exclusive storage of positive integers extends the range of the integer variable.

## Type id

The id data type is used to store an object of any type. In a sense, it is a generic object type. For example, this line declares graphicObject to be a variable of type id:

```
id graphicObject;
```

Methods can be declared to return values of type id, like so:

```
- (id) newObject: (int) type;
```

This declares an instance method called newObject that takes a single integer argument called type and returns a value of type id.

The id data type is an important data type used often in this book. We mention it in passing here for the sake of completeness. The id type is the basis for very important features in Objective-C known as polymorphism and dynamic binding, which Chapter 9, “Polymorphism, Dynamic Typing, and Dynamic Binding,” discusses extensively.

## Table 4.1 Basic Data Types

| Type | Constant Examples | NSLog chars |
| :--- | :--- | :--- |
| unsigned short int | – | %hu, %hx, %ho |
| int | 12, -97, 0xFFEE, 0177 | %i, %x, %o |
| unsigned int | 12u, 100U, 0XFFu | %u, %x, %o |
| long int | 12L, -2001, 0xFFFFL | %li, %lx, %lo |
| unsigned long int | 12UL, 100uL, 0xffeEUL | %lu, %lx, %lo |
| long long int | 0xeeeSeSeLL, 50011 | %lli, %llx, %llo |
| unsigned long long int | 12uLL, 0xFeeULL | %llu, %llx, %llo |
| float | 12.34f, 3.1e-5, 0x1.5p10, 0X1P-1 | %f, %e, %g, %a |
| double | 12.34, 3.1e-5, 0x.1p3 | %f, %e, %g, %a |
| long double | 12.34L, 3.1e-5l | %Lf, %Le, %Lg |
| id | nil | %p |

In the table, a leading zero in front of an integer constant indicates the constant is in octal (base 8) notation, whereas a leading 0x (or 0X) indicates it is in hexadecimal (base 16) notation. A number written as 0xLp3 represents a hexadecimal floating constant. Don't worry about these formats, they're just summarized in the table here for completeness. Further, suffixes such as f, l, u, ul, lu, and ll (LL) can also be used to explicitly express constants as float's, long's, unsigned, and long long, respectively.

## Arithmetic Expressions

In Objective-C, just as in virtually all programming languages, the plus sign (+) is used to add two values, the minus sign (-) is used to subtract two values, the asterisk (*) is used to multiply two values, and the slash (/) is used to divide two values. These operators are known as binary arithmetic operators because they operate on two values or terms.

## Operator Precedence

You have seen how a simple operation such as addition can be performed in Objective-C. The following program further illustrates the operations of subtraction, multiplication, and division. The last two operations performed in the program introduce the notion that one operator can have a higher priority, or precedence, over another operator. In fact, each operator in Objective-C has a precedence associated with it.

This precedence is used to determine how an expression that has more than one operator is evaluated: The operator with the higher precedence is evaluated first. Expressions containing operators of the same precedence are evaluated either from left to right or from right to left, depending on the operator. This is known as the *associative* property of an operator.

## Program 4.2

```
// Illustrate the use of various arithmetic operators

#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int   a = 100;
    int   b = 2;
    int   c = 25;
    int   d = 4;
    int   result;

    result = a - b;     // subtraction
    NSLog (@"a - b = %i", result);

    result = b * c;     // multiplication
    NSLog (@"b * c = %i", result);

    result = a / c;     // division
    NSLog (@"a / c = %i", result);

    result = a * b + c * d;   // precedence
    NSLog (@"a * b + c * d = %i", result);

    NSLog (@"a * b + c * d = %i", a * b + c * d);

    [pool drain];
    return 0;
}
```

## Program 4.2 Output

```
a - b = 98
b * c = 50
a / c = 4
a + b * c = 150
a * b * c * d = 300
```

After declaring the integer variables a, b, c, d, and result, the program assigns the result of subtracting b from a to result and then displays its value with an appropriate NSLog call.

The next statement has the effect of multiplying the value of b by the value of c and storing the product in result:

```
result = b * c;
```

The result of the multiplication is then displayed using a NSLog call that should be familiar to you by now.

The next program statement introduces the division operator, the slash. The NSLog statement displays the result of 4, obtained by dividing 100 by 25, immediately following the division of a by c.

Attempting to divide an integer by zero results in abnormal termination or an exception when the division is attempted. Even if the program does not terminate abnormally, the results obtained by such a division will be meaningless. In Chapter 6, “Making Decisions,” you will see how you can check for division by zero before the division operation is performed. If the divisor is determined to be zero, an appropriate action can be taken and the division operation can be averted.

This expression does not produce the result of 2550 (102 x 25); instead, the result displayed by the corresponding NSLog statement is shown as 150:

```
a + b / c
```

This is because Objective-C, like most other programming languages, has rules for the order of evaluating multiple operations or terms in an expression. Evaluation of an expression generally proceeds from left to right. However, the operations of multiplication and division are given precedence over the operations of addition and subtraction. Therefore, the system evaluates the expression

```
a + b * c
```

as follows:

```
a + (b * c)
```

(This is the same way this expression would be evaluated if you applied the basic rules of algebra.)

If you want to alter the order of evaluation of terms inside an expression, you can use parentheses. In fact, the expression listed previously is a perfectly valid Objective-C expression. Thus, the following statement could have been substituted in Program 4.2 to achieve identical results:

```
result = a + (b * c);
```

However, if parentheses were used instead, the value assigned to result would be 2550:

```
result = (a + b) * c;
```

This is because the value of a (100) would be added to the value of b (2) before multiplication by the value of c (25) would take place. Parentheses can also be nested, in which case evaluation of the expression proceeds outward from the innermost set of parentheses. Just be sure to have as many closed parentheses as you have open ones.

Notice from the last statement in Program 4.2 that it is perfectly valid to give an expression as an argument to NSLog without having to first assign the result of the expression evaluation to a variable. The expression

```
a * b + c * d
```
