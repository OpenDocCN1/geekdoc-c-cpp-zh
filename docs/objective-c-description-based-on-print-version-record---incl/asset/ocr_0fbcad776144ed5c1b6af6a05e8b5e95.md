# # Releasing Array Memory

The memory used by a large array can be considerable. You can release the memory used for an array by sending the array a release message.

# ## To release array memory:

+   1. Copy the sortarray program to a program named releasememory.m.
+   2. In releasememory.m, add the code highlighted in Listing 9.13.
+   3. Save releasememory.m.
+   4. Run the releasememory program. You should see the following:

```
red
white
blue
orange
green
azure
Sorting the array.
azure
blue
green
orange
red
white
Freeing memory.
```

```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main (int argc, const char *argv[]) {
    NSAutoreleasePool *pool =
    [[NSAutoreleasePool alloc] init];

    NSMutableArray *array =
    [[NSMutableArray alloc]
    initWithObjects:
    @"red", @"white", @"blue", nil];

    NSEnumerator *enumerator = [array
    objectEnumerator];
    id obj;

    [array addObject: @"orange"];
    [array addObject: @"green"];
    [array addObject: @"azure"];

    while ((obj = [enumerator nextObject])) {
    printf("%s\n", [[obj description]
    cString]);
    }

    printf("Sorting the array.\n");
    [array sortUsingSelector: @selector(
    caseInsensitiveCompare: )];

    NSEnumerator *enumerator2 = [array
    objectEnumerator];

    while ((obj = [enumerator2
    nextObject])) {
    printf("%s\n", [[obj description]
    cString]);
    }

    printf("Freeing memory.\n");
    [array release];
    [pool release];

    return 0;
}
```

Listing 9.13 The releasememory.m program.