# The copy and mutableCopy Methods

The Foundation classes implement methods known as copy and mutableCopy that you can use to create a copy of an object. This is done by implementing a method in conformance with the <NSCopying> protocol for making copies. If your class needs to distinguish between making mutable and immutable copies of an object, you must implement a method according to the <NSMutableCopying> protocol as well. You learn how to do that later in this section.

Getting back to the copy methods for the Foundation classes, given the two NSMutableArray objects dataArray2 and dataArray, as described in the previous section, the statement,

```
dataArray2 = [ dataArray mutableCopy ];
```

creates a new copy of dataArray in memory, duplicating all its elements. Subsequently, executing the statement,

```
[dataArray2 removeObjectAtIndex: 0];
```

removes the first element from dataArray2 but not from dataArray. Program 18.1 illustrates this.

# Program 18.1

```
#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSMutableArray *dataArray = [[NSMutableArray arrayWithObjects:
    @"one", @"two", @"three", @"four", nil];
    NSMutableArray *dataArray2;

    // simple assignment
    dataArray2 = dataArray;
    [dataArray2 removeObjectAtIndex: 0];

    NSLog (@"dataArray: ");
    for (NSString *elem in dataArray )
    NSLog (@" %@", elem);

    NSLog (@"dataArray2: ");
    for (NSString *elem in dataArray2 )
    NSLog (@" %@", elem);

    // try a copy, then remove the first element from the copy
    dataArray2 = [dataArray mutableCopy];
    [dataArray2 removeObjectAtIndex: 0];

    NSLog (@"dataArray: ");
```