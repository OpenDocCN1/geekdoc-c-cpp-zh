```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main (int argc, const char *argv[]) {
    NSAutoreleasePool *pool =
    [[NSAutoreleasePool alloc] init];

    NSMutableArray *array =
    [[NSMutableArray alloc]
    initWithObjects:
    @"Red", @"White", @"Blue", nil];

    NSEnumerator *enumerator = [array
    objectEnumerator];
    id object;

    ...
    ...
    ...
}
```

# Creating a Mutable Array

The arrays you create with NSArray are fixed arrays—you cannot change their length at run time. However, the length of arrays you create with the NSMutableArray class can be changed when your program runs.

In the next task, you’ll use NSMutableArray to add elements to a mutable array.

+   To create a mutable array:
+   1. Create a new program named createmutablearray.m.
+   2. In createmutablearray.m, enter the code shown in Listing 9.7. This code creates the mutable array.

Listing 9.7 Starting createmutablearray.m.