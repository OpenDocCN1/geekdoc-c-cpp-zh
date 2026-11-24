```
This is the string
12345
98.6
```

The output verifies that the address book and your Foo object were successfully restored from the archive file.

# # Using the Archiver to Copy Objects

In Program 18.2, you tried to make a copy of an array containing mutable string elements and you saw how a shallow copy of the array was made. That is, the actual strings themselves were not copied—only the references to them were.

You can use the Foundation's archiving capabilities to create a deep copy of an object. For example, Program 19.11 copies dataArray to dataArray2 by archiving dataArray into a buffer and then unarchiving it, assigning the result to dataArray2. You don't need to use a file for this process; the archiving and unarchiving process can all take place in memory.

# ### Program 19.11

```
#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];
    NSMutableArray *dataArray;

    dataArray = [NSMutableArray arrayWithObjects:
                 [NSMutablestring stringWithString: @"one"],
                 [NSMutablestring stringWithString: @"two"],
                 [NSMutablestring stringWithString: @"three"],
                 nil];

    NSMutableArray *dataArray2;
    NSMutablestring *mstr;

    // Make a deep copy using the archiver
    data = [NSKeyedArchiver archivedDataWithRootObject: dataArray];
    dataArray2 = [NSKeyedUnarchiver unarchiveObjectWithData: data];

    mstr = [dataArray2 objectAtIndex: 0];
    [mstr appendString: @"ONE!"];

    NSLog (@"dataArray: ");
    for ( NSString *elem in dataArray )
        NSLog (@"%@", elem);

    NSLog (@"dataArray2: ");
    for ( NSString *elem in dataArray2 )
        NSLog (@"%@", elem);

    [pool drain];
    return 0;
}
```