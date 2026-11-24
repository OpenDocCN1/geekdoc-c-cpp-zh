long as the evaluation of *expression* continues to be true, program *statement* is repeatedly executed. When the evaluation of the expression proves false, the loop is terminated and the next statement in the program is executed in the normal sequential manner.

The do statement is simply a transposition of the while statement, with the looping conditions placed at the end of the loop instead of at the beginning.

Program 5.8 used a while statement to reverse the digits of a number. Go back to that program and try to determine what would happen if the user had typed in the number 0 instead of 13579. The loop of the while statement would never have been executed, and nothing would have been displayed for output. If you were to use a do statement instead of a while statement, you would be assured that the program loop would be executed at least once, thus guaranteeing the display of at least one digit in all cases. Program 5.9 illustrates the use of the do statement.

# Program 5.9

```
// Program to reverse the digits of a number

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int number, right_digit;

    NSLog (@"Enter your number.");
    scanf ("%i", &number);

do
{
    right_digit = number % 10;
    NSLog (@"%i", right_digit);
    number /= 10;
}
while ( number != 0 );

[pool drain];

return 0;
}
```