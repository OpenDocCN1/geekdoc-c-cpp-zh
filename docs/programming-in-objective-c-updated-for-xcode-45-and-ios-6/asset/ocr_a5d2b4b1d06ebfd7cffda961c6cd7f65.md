# Chapter 19 Archiving

```
// Add some cards to the address book
[myBook addCard: card1];
[myBook addCard: card2];
[myBook addCard: card3];
[myBook addCard: card4];

[myBook sort];

if ( [[NSKeyedArchiver archiveRootObject: myBook toFile: @"addrbook.arch"] == NO)
    NSLog (@"archiving failed");

[card1 release];
[card2 release];
[card3 release];
[card4 release];
[myBook release];

[pool drain];

return 0;
}
```

This program creates the address book and then archives it to the file addrbook.arch. In the process of creating the archive file, realize that the encoding methods from both the AddressBook and AddressCard classes were invoked. You can add some NSLog calls to these methods if you want proof.

Program 19.7 shows how you can read the archive into memory to set up the address book from a file.

# Program 19.7

```
#import "AddressBook.h"
#import <Foundation/NSAutoreleasePool.h>

int main (int argc, char *argv[])
{
    AddressBook    *myBook;
    NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];

    myBook = [[NSKeyedUnarchiver unarchiveObjectWithFile: @"addrbook.arch"]];

    [myBook list];

    [pool drain];

    return 0;
}
```