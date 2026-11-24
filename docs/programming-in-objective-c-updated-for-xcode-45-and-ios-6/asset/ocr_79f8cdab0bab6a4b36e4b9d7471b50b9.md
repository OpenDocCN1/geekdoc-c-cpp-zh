# # Array Objects

A Foundation array is an ordered collection of objects. Most often, elements in an array are of one particular type, but that's not required. Just as there are mutable and immutable strings, there are mutable and immutable arrays. Immutable arrays are handled by the NSArray class, whereas mutable ones are handled by NSMutableArray. The latter is a subclass of the former, which means it inherits its methods. To work with array objects in your programs, include the following line:

```
#import <Foundation/NSArray.h>
```

Program 15.6 sets up an array to store the names of the months of the year and then prints them.

# ## Program 15.6

```
#import <stdio.h>
#import <Foundation/NSObject.h>
#import <Foundation/NSArray.h>
#import <Foundation/NSString.h>
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char * argv[]) {
    int     i;
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    // Create an array to contain the month names

    NSArray *monthNames = [NSArray arrayWithObjects:
                   @"January", @"February", @"March", @"April",
                   @"May", @"June", @"July", @"August", @"September",
                   @"October", @"November", @"December", nil ];

    // Now list all the elements in the array

    NSLog (@"Month   Name");
    NSLog (@"=====   =====");

    for (i = 0; i < 12; ++i)
        NSLog (@"%2i   %@", i + 1, [monthNames objectAtIndex: i]);

    [pool drain];

    return 0;
}
```