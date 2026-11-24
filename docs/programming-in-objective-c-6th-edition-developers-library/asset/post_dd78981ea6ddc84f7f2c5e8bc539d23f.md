
The next triangular number is calculated by simply adding the value of n to the previous triangular number. The first time through the for loop, the previous triangular number is 0, so the new value of triangularNumber when n is equal to 1 is simply the value of n, or 1. The values of n and triangularNumber are then displayed, with an appropriate number of blank spaces inserted into the format string to ensure that the values of the two variables line up under the appropriate column headings.

Because the body of the loop has now been executed, the looping expression is evaluated next. The expression in this for statement appears a bit strange, however. Surely, you must have made a typographical mistake and meant to insert n = n + 1 instead of this funny-looking expression:

```
++n
```

But ++n is actually a perfectly valid Objective-C expression. It introduces a new (and rather unique) operator in the Objective-C programming language: the increment operator. The function of the double plus sign, or the increment operator, is to add 1 to its operand. Addition by 1 is such a common operation in programs that a special operator was created solely for this purpose. Therefore, the expression ++n is equivalent to the expression n = n + 1. At first glance, it might appear that n = n + 1 is more readable, but you will soon get used to the function of this operator and even learn to appreciate its succinctness.

Of course, no programming language that offers an increment operator to add 1 would be complete without a corresponding operator to subtract 1. As you would guess, the name of this operator is the decrement operator; and it is symbolized by the double minus sign. So an expression in Objective-C that reads

Click here to view code image

```
bean_counter = bean_counter - 1
```

can be equivalently expressed using the decrement operator, like so:

```
--bean_counter
```

Some programmers prefer to put the ++ or -- after the variable name, as in n++ or bean_counter--. This is a matter of personal preference in the example shown for the for statement. However, as you'll learn in Chapter 13, “Underlying C Language Features,” the pre- or post-nature of the operator does come into play when used in more complex expressions.

You might have noticed that the last line of output from Program 5.3 doesn't line up. You can correct this minor annoyance by substituting the following NSLog statement in place of the corresponding statement from Program 5.3:

Click here to view code image

```
NSLog ("%2i %i", n, triangularNumber);
```

To verify that this change solves the problem, here's the output from the modified program (called Program 5.3A).

## Program 5.3A Output

Click here to view code image

## TABLE OF TRIANGULAR NUMBERS

| n | Sum from 1 to n |
|---|---|
| 1 | 1 |
| 2 | 3 |
| 3 | 6 |
| 4 | 10 |
| 5 | 15 |
| 6 | 21 |
| 7 | 28 |
| 8 | 36 |
| 9 | 45 |
| 10 | 55 |

The primary change made to the NSLog statement is the inclusion of a field width specification. The characters %2i tell the NSLog routine not only that you want to display the value of an integer at that particular point, but also that the size of the integer to be displayed should take up at least two columns in the display. Any integer that would normally take up less than two columns (that is, the integers 0 through 9) will be displayed with a leading space. This is known as right justification.

Therefore, by using a field width specification of %2i, you guarantee that at least two columns will be used for displaying the value of n; you also ensure that the values of triangularNumber will be aligned.

## Keyboard Input

Program 5.2 calculates the 200th triangular number, and nothing more. What if you want to calculate the 50th or the 100th triangular number instead? Well, in that case, you have to change the program so that the for loop is executed the correct number of times. You also have to change the NSLog statement to display the correct message.

An easier solution might be to somehow have the program ask you which triangular number you want to calculate. Then, after you had given your answer, the program could calculate the desired triangular number. You can effect such a solution by using a routine called scanf. The scanf routine is similar in concept to the NSLog routine. Whereas the NSLog routine is used to display values, the purpose of the scanf routine is to enable the programmer to type values into the program. Of course, if you're writing an Objective-C program that uses a graphical user interface (UI), such as a Cocoa or iOS application, you likely won't be using NSLog or scanf at all in your program.

Program 5.4 asks the user which triangular number should be calculated, calculates that number, and then displays the results.

## Program 5.4

Click here to view code image

```
#import <Foundation/Foundation.h>
int main (int argc, char * argv[])
{
    @autoreleasepool {
        int n, number, triangularNumber;
        NSLog (@"What triangular number do you want?");
        scanf ("%i", &number);

        triangularNumber = 0;

        for ( n = 1; n <= number; ++n )
            triangularNumber += n;

        NSLog (@"Triangular number %i is %i\n", number, triangularNumber);
    }
    return 0;
}
```

In the program output that follows, the number typed in by the user (100) is set in bold type to distinguish it from the output displayed by the program.

## Program 5.4 Output

Click here to view code image

```
What triangular number do you want?
100
Triangular number 100 is 5050
```

According to the output, the user typed the number 100. The program then calculated the 100th triangular number and displayed the result of 5050 at the terminal. The user could have just as easily typed in the number 10 or 30, for example, if he or she wanted to calculate those particular triangular numbers.

The first NSLog statement in Program 5.4 is used to prompt the user to type in a number. Of course, it is always nice to remind the user of what you want entered. After the message is printed, the scanf routine is called. The first argument to scanf is the format string, which does not begin with the @ character. Unlike NSLog, whose first argument is always an NSString object, the first argument to scanf is a C-style string. As noted earlier, C-style character strings are not preceded by the @ character.

The format string tells scanf what types of values are to be read in from the console (or Terminal window, if you’re compiling your programs using the Terminal application). As with NSLog, the %i characters are used to specify an integer value.

The second argument to the scanf routine specifies where the value that the user types in is to be stored. The & character before the variable number is necessary in this case. Rather than supplying the value of the variable number, we instead specify where we want the value that is entered to be stored. Don’t worry about this right now. We discuss this character, which is actually an operator, in great detail when we talk about pointers in Chapter 13.

Given the preceding discussion, you can now see that the scanf call from Program 5.4 specifies that an integer value is to be read and stored into the variable number. This value represents the particular triangular number the user wants to have calculated.

After the user has typed in this number (and pressed the Enter key on the keyboard to signal that typing of the number is completed), the program calculates the requested triangular number. This is done in the same way as in Program 5.2; the only difference is that, instead of using 200 as the limit, number is used as the limit.

> **Note**
> 
> Pressing the Enter key on a keyboard with a numeric keypad may not cause the number you enter to be sent to the program. Use the Return key on your keyboard instead.

After the desired triangular number has been calculated, the results display. Execution of the program is then complete.

## Nested for Loops

Program 5.4 gives the user the flexibility to have the program calculate any triangular number that is desired. But suppose the user has a list of five triangular numbers to be calculated? In such a case, the user could simply execute the program five times, each time typing in the next triangular number from the list to be calculated.

Another way to accomplish the same goal, and a much more interesting method, as far as learning about Objective-C is concerned, is to have the program handle the situation. You can best accomplish this by inserting a loop into the program to repeat the entire series of calculations five times. You can use the for statement to set up such a loop. Program 5.5 and its associated output illustrate this technique.

## Program 5.5

Click here to view code image

```
#import <Foundation/Foundation.h>
int main (int argc, char * argv[])
{
    @autoreleasepool {
        int n, number, triangularNumber, counter;
        for ( counter = 1; counter <= 5; ++counter ) {
            NSLog (@"What triangular number do you want?");
            scanf ("%i", &number);
            triangularNumber = 0;
            for ( n = 1; n <= number; ++n )
                triangularNumber += n;
            NSLog (@"Triangular number %i is %i", number, triangularNumber);
        }
    }
    return 0;
}
```

## Program 5.5 Output
