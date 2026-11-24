the correct number of times. You would also have to change the NSLog statement to display the correct message.

An easier solution might be to somehow have the program ask you which triangular number you want to calculate. Then, after you had given your answer, the program could calculate the desired triangular number. You can effect such a solution by using a routine called scanf. The scanf routine is similar in concept to the NSLog routine. Whereas the NSLog routine is used to display values, the purpose of the scanf routine is to enable the programmer to type values into the program. Of course, if you're writing an Objective-C program that uses a graphical User Interface (UI), such as a Cocoa or iPhone application, you likely won't be using NSLog or scanf at all in your program.

Program 5.7 asks the user which triangular number should be calculated, calculates that number, and then displays the results.

# Program 5.4

```
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int n, number, triangularNumber;

    NSLog (@"What triangular number do you want?");
    scanf ("%i", &number);

    triangularNumber = 0;

    for ( n = 1; n <= number; ++n )
        triangularNumber += n;

    NSLog (@"Triangular number %i is %i", number, triangularNumber);

    [pool drain];
    return 0;
}
```

In the program output that follows, the number typed in by the user (100) is set in bold type, to distinguish it from the output displayed by the program.

# Program 5.4 Output

What triangular number do you want?
100
Triangular number 100 is 5050

According to the output, the user typed the number 100. The program then calculated the 100th triangular number and displayed the result of 5050 at the terminal. The user