If you type in Program 2.2 and then compile and execute it, you can expect the following output (again, without showing the text that NSLog normally prepends to the output):

# Program 2.2 Output

```
Programming is fun
Programming in Objective-C is even more fun!
```

As you will see from the next program example, you don't need to make a separate call to the NSLog routine for each line of output. The backslash (\\ ) and the letter n are collectively known as a special two-character sequence. The backslash (\\ ) and the letter n are collectively known as a newline character. A newline character tells the system to do precisely what its name implies: go to a new line. Any characters to be printed after the newline character then appear on the next line of the display. In fact, the newline character is very similar in concept to the carriage return key on a typewriter (remember those?).

Study the program listed in Program 2.3 and try to predict the results before you examine the output (no cheating, now).

# Program 2.3

```
#import <Foundation/Foundation.h>

int main (int argc, const char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSLog (@"Testing...\\n...1...\\n...2...\\n...3");
    [pool drain];

    return 0;
}
```

# Program 2.3 Output

```
Testing...
...1
...2
...3
```

# Displaying the Values of Variables

Not only can simple phrases be displayed with NSLog, but the values of variables and the results of computations can be displayed as well. Program 2.4 uses the NSLog routine to display the results of adding two numbers, 50 and 25.