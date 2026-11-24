its value is displayed after the switch is exited.A special test is included to see whether the month is February.

# Program 10.3

```
#import <Foundation/Foundation.h>
// Print the number of days in a month
int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    enum month { january = 1, february, march, april, may, june,
    july, august, september, october, november,
    december };
    enum month aMonth;
    int days;
    NSLog (@"Enter month number: ");
    scanf ("%i", &aMonth);
    switch (aMonth) {
    case january:
    case march:
    case may:
    case july:
    case august:
    case october:
    case december:
        days = 31;
        break;
    case april:
    case june:
    case september:
    case november:
        days = 30;
        break;
    case february:
        days = 28;
        break;
    default:
        NSLog (@"bad month number");
        days = 0;
        break;
    }
    if ( days != 0 )
        NSLog (@"Number of days is %i", days);
    if ( aMonth == february )
        NSLog (@"..or 29 if it's a leap year");
    [pool drain];
    return 0;
}
```