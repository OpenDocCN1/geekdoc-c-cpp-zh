
## Chapter 19 Archiving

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

### Program 19.7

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

### Program 19.7 Output

```
----- Contents of Steve's Address Book -----
Jamie Baker    jbaker@thielmail.com
Julia Kochan   jkoh137@ixxic.com
Stephen Kochan steve@steve-kochan.com
Tony Iannino   tony.iannino@techfitness.com
--------------------------------------------
```

In the process of unarchiving the address book, the decoding methods added to your two classes were automatically invoked. Notice how easily you can read the address book back into the program.

As noted, the encodeObject:forKey: method works for built-in classes and classes for which you write encoding and decoding methods according to the NSCoding protocol. If your instance contains some basic data types, such as integers or floats, you need to know how to encode and decode them (see Table 19.1).

Here's a simple definition for a class called Foo that contains three instance variables—one is an NSString, another is an int, and the third is a float. The class has one setter method, three getter methods, and two encoding/decoding methods to be used for archiving:

```
@interface Foo: NSObject <NSCoding>
{
    NSString *strVal;
    int    intVal;
    float  floatVal;
}
@property (copy, nonatomic) NSString *strVal;
@property int intVal;
@property float floatVal;
@end
```

The implementation file follows:

```
@implementation Foo
@synthesize strVal, intVal, floatVal;
-(void) encodeWithCoder: (NSCoder *) encoder
{
    [encoder encodeObject: strVal forKey: @"FooStrVal"];
    [encoder encodeInt: intVal forKey: @"FooIntVal"];
    [encoder encodeFloat: floatVal forKey: @"FooFloatVal"];
}
-(id) initWithCoder: (NSCoder *) decoder
{
    strVal = [decoder decodeObjectForKey: @"FooStrVal"];
    intVal = [decoder decodeIntForKey: @"FooIntVal"];
    floatVal = [decoder decodeFloatForKey: @"FooFloatVal"];

    return self;
}
@end
```

The encoding routine first encodes the string value strVal using the
encoding routine forKey: method, as was shown previously.

### Program 19.8 Test Program

```
#import <Foundation/NSObject.h>
#import <Foundation/NSString.h>
#import <Foundation/NSKeyedArchiver.h>
#import <Foundation/NSKeyedUnarchiver.h>
#import "foo.h" // Definition for our Foo class

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Foo *myFoo1 = [[Foo alloc] init];
    Foo *myFoo2;

    [myFoo1 setStrVal: @"This is the string"];
    [myFoo1 setIntVal: 12345];
    [myFoo1 setFloatVal: 98.6];

    [NSKeyedArchiver archiveRootObject: myFoo1 toFile: @"foo.arch"];

    myFoo2 = [NSKeyedUnarchiver unarchiveObjectWithFile: @"foo.arch"];
    NSLog (@"%@\n%@\n%@", [myFoo2 strVal], [myFoo2 intVal], [myFoo2 floatVal]);
    [pool drain];

    return 0;
}
```

### Program 19.8 Output

This is the string
12345
98.6

The following messages archive the three instance variables from the object:

```
[encoder encodeObject: strVal forKey: @"FooStrVal"];
[encoder encodeInt: intVal forKey: @"FooIntVal"];
[encoder encodeFloat: floatVal forKey: @"FooFloatVal"];
```

Some of the basic data types, such as char, short, long, and long long, are not listed in Table 19.1; you must determine the size of your data object and use the appropriate routine. For example, a short int is normally 16 bits, an int and long can be 32 or 64 bits, and a long long is 64 bits. (You can use the sizeof operator, described in Chapter 13, “Understanding C Language Features,” to determine the size of any data type.) So to archive a short int, store it in an int first and then archive it with encodeInt:forKey:. Reverse the process to get it back: Use decodeIntForKey: and then assign it to your short int variable.

### Using NSData to Create Custom Archives

You might not want to write your object directly to a file using the archiveRootObject:toFile: method, as was done in the previous program examples. For example, perhaps you want to collect some or all of your objects and store them in a single archive file. You can do this in Objective-C using the general data stream object class called NSData, which we briefly visited in Chapter 16, “Working with Files.”

As mentioned in Chapter 16, an NSData object can be used to reserve an area of memory into which you can store data. Typical uses of this data area might be to provide temporary storage for data that will subsequently be written to a file or perhaps to hold the contents of a file read from the disk. The simplest way to create a mutable data area is with the data method:

```
dataArea = [NSMutableData data];
```

This creates an empty buffer whose size expands as needed as the program executes.

As a simple example, let’s assume that you want to archive your address book and one of your Foo objects in the same file. Assume for this example that you’ve added keyed archiving support to the AddressBook and AddressCard classes (see Program 19.9).

### Program 19.9

```
#import <Foundation/NSObject.h>
#import <Foundation/NSAutoreleasePool.h>
#import <Foundation/NSString.h>
#import <Foundation/NSKeyedArchiver.h>
#import <Foundation/NSArray.h>
#import "AddressCard.h"
#import "AddressBook.h"
#import "Foo.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Foo     *myFoo1 = [[Foo alloc] init];
    Foo     *myFoo2;
    NSMutableData *dataArea;
    NSKeyedArchiver *archiver;
    AddressBook   *myBook;

    // Insert code from Program 19.7 to create an Address Book
    // in myBook containing four address cards

    [myFoo1 setStrVal: @"This is the string"];
    [myFoo1 setIntVal: 12345];
    [myFoo1 setFloatVal: 98.6];

    // Set up a data area and connect it to an NSKeyedArchiver object
    dataArea = [NSMutableData data];

    archiver = [[NSKeyedArchiver alloc]
                initForWritingWithMutableData: dataArea];

    // Now we can begin to archive objects
    [archiver encodeObject: myBook forKey: @"myaddressbook"];
    [archiver encodeObject: myFoo1 forKey: @"myFoo1"];
    [archiver finishEncoding];

    // Write the archived data area to a file
    if ( [dataArea writeToFile: @"myArchive" atomically: YES] == NO)
        NSLog (@"Archiving failed!");

    [archiver release];

    [myBook release];
    [pool drain];
    return 0;
}
```

After allocating an NSKeyedArchiver object, the initForWritingWithMutableData: message is sent to specify the area in which to write the archived data, this is the NSMutableData data area that you previously created. The NSKeyedArchiver object stored in archiver can now be sent encoding messages to archive objects in your program. In fact, until it receives a finishEncoding message, it archives and stores all encoding messages in the specified data area.

You have two objects to encode here—the first is your address book and the second is your Foo object. You can use encodeObject: for these objects because you previously implemented encoder and decoder methods for the AddressBook, AddressCard, and Foo classes. (It’s important to understand that concept.)
