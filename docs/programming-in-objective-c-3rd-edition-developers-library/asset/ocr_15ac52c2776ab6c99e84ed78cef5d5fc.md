| Code | Description |
|---|---|
| `[myWindow erase];` | Clear the window |
| `theArea = [myRect area];` | Calculate the area of the rectangle |
| `[userText spellCheck];` | Spell-check some text |
| `[deskCalculator clearEntry];` | Clear the last entry |
| `[favoritePlaylist showSongs];` | Show the songs in a playlist of favorites |
| `[phoneNumber dial];` | Dial a phone number |
| `[myTable reloadData];` | Show the updated table’s data |
| `n = [aTouch tapCount];` | Store the number of times the display was tapped |

# An Objective-C Class for Working with Fractions

Now it’s time to define an actual class in Objective-C and learn how to work with instances of the class.

Once again, you’ll learn procedure first. As a result, the actual program examples might not seem very practical. We get into more practical stuff later.

Suppose you need to write a program to work with fractions. Maybe you need to deal with adding, subtracting, multiplying, and so on. If you didn’t know about classes, you might start with a simple program that looked like this:

# Program 3.1

```
// Simple program to work with fractions
#import <Foundation/Foundation.h>
int main (int argc, char argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int numerator = 1,
        denominator = 3;
    NSLog (@"The fraction is %i/%i", numerator, denominator);
    [pool drain];
    return 0;
}
```

# Program 3.1 Output

The fraction is 1/3

In Program 3.1 the fraction is represented in terms of its numerator and denominator. After the autorelease pool is created, the two lines in main both declare the variables numerator and denominator as integers and assign them their initial values of 1 and 3, respectively. This is equivalent to the following lines:

```
int numerator, denominator;
numerator = 1;
denominator = 3;
```