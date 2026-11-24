# Chapter 6: Making Decisions

term, it becomes a relatively straightforward task to translate it into a program statement, as follows:

```
if ( (rem_4 == 0 && rem_100 != 0) || rem_400 == 0 )
    NSLog (@"It's a leap year.");
```

The parentheses around the following subexpression are not required:

```
rem_4 == 0 && rem_100 != 0
```

This is because the expression will be evaluated that way anyway: Remember that && has higher precedence than ||.

In fact, in this particular example, the following test would work just as well:

```
if ( rem_4 == 0 && ( rem_100 == 0 || rem_400 == 0 ) )
```

If you add a few statements in front of the test to declare the variables and to enable the user to key in the year from the terminal, you end up with a program that determines whether a year is a leap year, as shown in Program 6.5.

# Program 6.5

```
// This program determines if a year is a leap year

#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int  year, rem_4, rem_100, rem_400;

    NSLog (@"Enter the year to be tested: ");
    scanf ("%i", &year);

    rem_4   = year % 4;
    rem_100 = year % 100;
    rem_400 = year % 400;

    if ( rem_4 == 0 && rem_100 != 0) || rem_400 == 0 )
        NSLog (@"It's a leap year.");
    else
        NSLog (@"Nope, it's not a leap year.");

    [pool drain];

    return 0;
}
```

# Program 6.5 Output

Enter the year to be tested:
1955
Nope, it's not a leap year.