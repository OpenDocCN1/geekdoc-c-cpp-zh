
5. Program 5.5 allows the user to type in only five different numbers. Modify that program so that the user can type in the number of triangular numbers to be calculated.

6. In programs 5.2 through 5.5, replace all uses of the `for` statement with equivalent `while` statements. Run each program to verify that both versions are identical.

7. What would happen if you were to type a negative number into Program 5.8? Try it and see.

8. Write a program that calculates the sum of the digits of an integer. For example, the sum of the digits of the number 2155 is 2 + 1 + 5 + 5, or 13. The program should accept any arbitrary integer the user types.

## 6. Making Decisions

A fundamental feature of any programming language is its capability to make decisions. Decisions were made when executing the looping statements to determine when to terminate a loop. The Objective-C programming language also provides several other decision-making constructs, which are covered in this chapter:

- The if statement
- The switch statement
- The conditional operator

### The if Statement

The Objective-C programming language provides a general decision-making capability in the form of a language construct known as the if statement. The general format of this statement is shown here:

```
if ( expression )
program statement
```

Imagine that you could translate a statement such as “If it is not raining, then I will go swimming” into the Objective-C language. Using the previous format for the if statement, this might be “written” in Objective-C as follows:

```
if ( it is not raining )
I will go swimming
```

The if statement is used to stipulate execution of a program statement (or statements, if enclosed in braces) based on specified conditions. I will go swimming if it is not raining. Similarly, in the program statement

```
if ( count > MAXIMUM_SONGS )
[playlist maxExceeded];
```

the maxExceeded message is sent to playlist only if the value of count is greater than the value of MAXIMUM_SONGS; otherwise, it is ignored.

An actual program example will help drive the point home. Suppose you want to write a program that accepts an integer entered from the keyboard and then displays the absolute value of that integer. A straightforward way to calculate the absolute value of an integer is to simply negate the number if it is less than zero. The phrase “if it is less than zero” in the previous sentence signals that the program must make a decision. This decision can be affected by the use of an if statement, as shown in the program that follows.

### Program 6.1

Click here to view code image

```
// Calculate the absolute value of an integer

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
@autoreleasepool {
    int number;
    NSLog (@"Type in your number: ");
    scanf ("%i", &number);
    if ( number < 0 )
        number = -number;
    NSLog (@"The absolute value is %i", number);
}
return 0;
}
```

### Program 6.1 Output

Click here to view code image

```
Type in your number:
-100
The absolute value is 100
```

### Program 6.1 Output (Rerun)

Click here to view code image

```
Type in your number:
2000
The absolute value is 2000
```

The program was run twice to verify that it is functioning properly. Of course, it might be desirable to run the program several more times to get a higher level of confidence so that you know it is indeed working correctly, but at least you know that you have checked both possible outcomes of the program's decision.

After a message is displayed to the user and the integer value that is entered is stored in number, the program tests the value of number to see whether it is less than zero. If it is, the following program statement, which negates the value of number, is executed. If the value of number is not less than zero, this program statement is automatically skipped. (If it is already positive, you don't want to negate it.) The absolute value of number is then displayed by the program, and program execution ends.

Let's look at another program that uses the if statement. We'll add one more method to the Fraction class, called convertToNum. This method will provide the value of a fraction expressed as a real number. In other words, it will divide the numerator by the denominator and return the result as a double precision value. So if you have the fraction 1/2, you want the method to return the value 0.5.

The declaration for such a method might look like this:

```
-(double) convertToNum;
```

This is how you could write its definition:

Click here to view code image

```
-(double) convertToNum
{
    return numerator / denominator;
}
```

Well, not quite. As it's defined, this method actually has two serious problems. Can you spot them?

The first has to do with arithmetic conversions. Recall that `numerator` and `denominator` are both integer instance variables. So what happens when you divide two integers? Correct, it is done as an integer division! If you wanted to convert the fraction 1/2, the previous code would give you zero! This is easily corrected by using the type cast operator to convert one or both of the operands to a floating-point value before the division takes place:

Click here to view code image

```
(double) numerator / denominator
```

Recalling the relatively high precedence of this operator, the value of `numerator` is first converted to `double` before the division occurs. Furthermore, you don't need to convert the `denominator` because the rules of arithmetic conversion take care of that for you.

The second problem with this method is that you should check for division by zero. (You should always check for that!) The invoker of this method could inadvertently have forgotten to set the denominator of the fraction or might have set the denominator of the fraction to zero, and you don't want your program to terminate abnormally.

The modified version of the `convertToNum` method appears here:

Click here to view code image

```
-(double) convertToNum
{
    if (denominator != 0)
        return (double) numerator / denominator;
    else
        return NAN;
}
```

We decided to return the special value `NAN` (which stands for Not A Number) if the `denominator` of the fraction is zero. This symbol is defined in a system header file called `math.h`, which gets automatically imported into your program.

Let's put this new method to use in Program 6.2.

### Program 6.2

Click here to view code image

```
#import <Foundation/Foundation.h>

@interface Fraction: NSObject

-(void) print;
-(void) setNumerator: (int) n;
-(void) setDenominator: (int) d;
- (int) numerator;
- (int) denominator;
- (double) convertToNum;
@end

@implementation Fraction
{
    int numerator;
    int denominator;
}

- (void) print
{
    NSLog (@" %i/%i ", numerator, denominator);
}

- (void) setNumerator: (int) n
{
    numerator = n;
}

- (void) setDenominator: (int) d
{
    denominator = d;
}

- (int) numerator
{
    return numerator;
}

- (int) denominator
{
    return denominator;
}

- (double) convertToNum
{
    if (denominator != 0)
        return (double) numerator / denominator;
    else
        return NAN;
}
@end

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Fraction *aFraction = [[Fraction alloc] init];
        Fraction *bFraction = [[Fraction alloc] init];

        [aFraction setNumerator: 1]; // 1st fraction is 1/4
        [aFraction setDenominator: 4];

        [aFraction print];
        NSLog (@" = ");
        NSLog (@"%g", [aFraction convertToNum]);

        [bFraction print]; // never assigned a value
        NSLog (@" = ");
        NSLog (@"%g", [bFraction convertToNum]);
    }
    return 0;
}
```

### Program 6.2 Output

```
1/4
=
0.25
0/0
=
nan
```

After setting aFraction to 1/4, the program uses the convertToNum method to convert the fraction to a decimal value. This value is then displayed as 0.25.

In the second case, the value of bFraction is not explicitly set, so its numerator and denominator are initialized to zero, which is the default for instance variables. This explains the result from the print method. It also causes the if statement inside the convertToNum method to return the value NAN, which you will note is actually displayed by NSLog as nan.

### The if-else Construct

If someone asks you whether a particular number is even or odd, you will most likely make the determination by examining the last digit of the number. If this digit is 0, 2, 4, 6, or 8, you will readily state that the number is even. Otherwise, you will claim that the number is odd.

An easier way for a computer to determine whether a particular number is even or odd is affected not by examining the last digit of the number to see whether it is 0, 2, 4, 6, or 8, but by simply determining whether the number is evenly divisible by 2. If it is, the number is even; otherwise, it is odd.

You have already seen how the modulus operator % is used to compute the remainder of one integer divided by another. This makes it the perfect operator to use in determining whether an integer is evenly divisible by 2. If the remainder after division by 2 is 0, it is even; otherwise, it is odd.

Now let’s write a program that determines whether an integer value that the user types in is even or odd and then displays an appropriate message at the terminal; see Program 6.3.

### Program 6.3

Click here to view code image

```
// Program to determine if a number is even or odd
#import <Foundation/Foundation.h>
int main (int argc, char * argv[])
{
    @autoreleasepool {
        int number_to_test, remainder;
        NSLog (@"Enter your number to be tested: ");
