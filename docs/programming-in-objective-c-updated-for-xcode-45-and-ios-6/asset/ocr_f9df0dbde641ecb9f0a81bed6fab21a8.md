# 448 Chapter 19 Archiving

```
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

    [myPool setTsrVal: @"This is the string"];
    [myFoo setIntVal: 12345];
    [myPool setFloatVal: 98.6];

    // Set up a data area and connect it to an NSKeyedArchiver object
    dataArea = [[NSMutableData data] alloc];

    archiver = [[NSKeyedArchoder alloc]
                initForWritingWithMutableData: dataArea];

    // Now we can begin to archive objects
    [archiver encodeObject: myBook forKey: @"myaddressbook"];
    [archiver encodeObject: myFoo1 forKey: @"myFoo1"];
    [archiver finishEncoding];

    // Write the archived data are to a file
    if ( [dataArea writeToFile: @"myArchive" atomically: YES] == NO)
        NSLog (@"Archiving failed!");

    [archiver release];

    [myPool release];
    [pool drain];
    return 0;
}
```

After allocating an NSKeyedArchiver object, the initForWritingWithMutableData:
message is sent to specify the area in which to write the archived data, this is the
NSMutableData data area that you previously created. The NSKeyedArchiver object
stored in archiver can now be sent encoding messages to archive objects in your pro-
gram. In fact, until it receives a finishEncoding message, it archives and stores all encod-
ing messages in the specified data area.

You have two objects to encode here—the first is your address book and the second is
your Foo object. You can use encodeObject: for these objects because you previously
implemented encoder and decoder methods for the AddressBook, AddressCard, and Foo
classes. (It’s important to understand that concept.)