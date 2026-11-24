
## Program 6.6 Output (Rerun)

```
Please type in a number:
-158
Sign = -1
```

## Program 6.6 Output (Rerun)

```
Please type in a number:
0
Sign = 0
```

If the number that is entered is less than zero, sign is assigned the value -1; if the number is equal to zero, sign is assigned the value 0; otherwise, the number must be greater than zero, so sign is assigned the value 1.

The next program analyzes a character that is typed in from the terminal and classifies it as either an alphabetic character (a–z or A–Z), a digit (0–9), or a special character (anything else). To read a single character from the terminal, the format characters %c are used in the scanf call.

## Program 6.7

Click here to view code image

```
// This program categorizes a single character
// that is entered from the keyboard

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        char c;

        NSLog (@"Enter a single character:");
        scanf (" %c", &c);

        if ( ( c >= 'a'  && c <= 'z' )  ||  ( c >= 'A'  && c <= 'Z' ) )
            NSLog (@"It's an alphabetic character.");
        else if ( c >= '0'  && c <= '9' )
            NSLog (@"It's a digit.");
        else
            NSLog (@"It's a special character.");
    }
    return 0;
}
```

## Program 6.7 Output

```
Enter a single character:
&
It's a special character.
```

## Program 6.7 Output (Rerun)

```
Enter a single character:
8
It's a digit.
```

## Program 6.7 Output (Rerun)

```
Enter a single character:
B
It's an alphabetic character.
```

## Note

As shown in the program example, it's best to put a space before the %c in the scanf format string (as in " %c"). This causes scanf to "skip" over any so-called whitespace characters (for example, newlines, returns, tabs, line feeds) in the input. Omitting that space can cause scanf to read in a character that you don't expect. Although that might not be a problem in this example, it's good to keep this in mind when working on other examples in this chapter (including the exercises) whenever you want to read a single character.

The first test that is made after the character is read in determines whether the char variable c is an alphabetic character. This is done by testing whether the character is a lowercase letter or an uppercase letter. The former test is made by the following expression:

```
( c >= 'a' && c <= 'z' )
```

This expression is true if c is within the range of characters 'a' through 'z'; that is, if c is a lowercase letter. The latter test is made by this expression:

```
( c >= 'A' && c <= 'Z' )
```

This expression is true if c is within the range of characters 'A' through 'Z'; that is, if c is an uppercase letter. These tests work on computer systems that store characters inside the machine in a format known as ASCII.

If the variable c is an alphabetic character, the first if test succeeds and the message "It's an alphabetic character." is displayed. If the test fails, the else if clause is executed. This clause determines whether the character is a digit. Note that this test compares the character c against the characters '0' and '9' and not the integers 0 and 9. This is because a character was read in from the terminal, and the characters '0' to '9' are not the same as the numbers 0–9. In fact, in ASCII, the character '0' is actually represented internally as the number 48, the character '1' as the number 49, and so on.

If c is a digit character, the phrase "It's a digit." is displayed. Otherwise, if c is not alphabetic and is not a digit, the final else clause is executed and displays the phrase "It's a special character." at the terminal. Execution of the program is then complete.

Note that even though `scanf` is used here to read just a single character, you still must press the Return key after the character is typed to send the input to the program. In general, whenever you're reading data from the terminal, the program doesn't see any of the data typed on the line until the Return key is pressed.

Let's suppose for the next example that you want to write a program that allows the user to type in simple expressions of the following form:

```
number operator number
```

The program will evaluate the expression and display the results at the terminal. The operators you want to have recognized are the normal operators for addition, subtraction, multiplication, and division. Let's use the `Calculator` class from Program 4.6 in Chapter 4, “Data Types and Expressions,” here. Each expression will be given to the calculator for computation.

The following program uses a large `if` statement with many `else if` clauses to determine which operation is to be performed.

## Note

It's better to use routines in the standard library called `islower` and `isupper` and avoid the internal representation issue entirely. To do that, include the line `#import <ctype.h>` in your program. However, we've put this here for illustrative purposes only.

## Program 6.8

Click here to view code image

```
// Program to evaluate simple expressions of the form
//     number operator number

// Implement a Calculator class

#import <Foundation/Foundation.h>

@interface Calculator: NSObject

// accumulator methods
-(void) setAccumulator: (double) value;
-(void) clear;
-(double) accumulator;

// arithmetic methods
-(void) add: (double) value;
-(void) subtract: (double) value;
-(void) multiply: (double) value;
-(void) divide: (double) value;
@end

@implementation Calculator
{
    double accumulator;
}

- (void) setAccumulator: (double) value
{
    accumulator = value;
}

- (void) clear
{
    accumulator = 0;
}

- (double) accumulator
{
    return accumulator;
}

- (void) add: (double) value
{
    accumulator += value;
}

- (void) subtract: (double) value
{
    accumulator -= value;
}

- (void) multiply: (double) value
{
    accumulator *= value;
}

- (void) divide: (double) value
{
    accumulator /= value;
}
@end

int main (int argc, char * argv[])
{
    @autoreleasepool {
        double      value1, value2;
        char        operator;
        Calculator  *deskCalc = [[Calculator alloc] init];

        NSLog (@"Type in your expression.");
        scanf ("%lf %c%lf", &value1, &operator, &value2);

        [deskCalc setAccumulator: value1];
        if ( operator == '+' )
            [deskCalc add: value2];
        else if ( operator == '-' )
            [deskCalc subtract: value2];
        else if ( operator == '*' )
            [deskCalc multiply: value2];
        else if ( operator == '/' )
            [deskCalc divide: value2];

        NSLog (@"%.2f", [deskCalc accumulator]);
    }
    return 0;
}
```

## Program 6.8 Output

```
Type in your expression.
123.5 + 59.3
182.80
```

## Program 6.8 Output (Rerun)

```
Type in your expression.
198.7 / 26
7.64
```

## Program 6.8 Output (Rerun)

```
Type in your expression.
89.3 * 2.5
223.25
```

The scanf call specifies that three values are to be read into the variables value1, operator, and value2. A double value can be read in with the %lf format characters. This is the format used to read in the value of the variable value1, which is the first operand of the expression.

Next, you read in the operator. Because the operator is a character ('+', '-', '*', or '/') and not a number, you read it into the character variable operator. The %c format characters tell the system to read in the next character from the terminal. The blank spaces inside the format string indicate that an arbitrary number of blank spaces are to be permitted on the input. This enables you to separate the operands from the operator with blank spaces when you type in these values.

After the two values and the operator have been read in, the program stores the first value in the calculator's accumulator. Next, you test the value of operator against the four permissible operators. When a correct match is made, the corresponding message is sent to the calculator to perform the operation. In the last NSLog, the value of the accumulator is retrieved for display. Execution of the program is then complete.

A few words about program thoroughness are in order at this point. Although the preceding program does accomplish the task that we set out to perform, the program is not really complete because it does not account for user mistakes. For example, what would happen if the user typed in a ? for the operator by mistake? The program would simply fall through the if statement and no messages would ever appear at the terminal to alert the user that he had incorrectly typed in his expression.

Another overlooked case is when the user types in a division operation with zero as the divisor. You know by now that you should never attempt to divide a number by zero in Objective-C. The program should check for this case.
