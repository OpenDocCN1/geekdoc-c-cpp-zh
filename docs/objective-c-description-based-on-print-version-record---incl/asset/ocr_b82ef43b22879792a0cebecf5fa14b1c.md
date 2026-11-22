```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main (int argc, const char *argv[]) {
    NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];

    NSMutableArray *array = [[NSMutableArray alloc] initWithObjects: @"red", @"white", @"blue", nil];

    NSEnumerator *enumerator = [array objectEnumerator];
    id obj;

    [array addObject: @"orange"];
    [array addObject: @"green"];
    [array addObject: @"azure"];

    while (obj = [enumerator nextObject]) {
        printf("%s\n", [[obj description] cString]);
    }

    .
    .
    .
}
```

Listing 9.11 Starting sortarray.m.

# Sorting an Array

You can sort an array by sending it a sortUsingSelector message. For example, here's how you perform a case-insensitive sort, using the caseInsensitiveCompare selector:

```
[array sortUsingSelector: @selector( caseInsensitiveCompare:)];
```

# To sort an array:

+   1. Create a file named sortarray.m.
+   2. In sortarray.m, enter the code shown in Listing 9.11. This code creates the array and prints it.

continues on next page