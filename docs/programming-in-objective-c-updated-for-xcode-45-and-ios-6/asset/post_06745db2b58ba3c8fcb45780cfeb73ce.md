
## Using NSData to Create Custom Archives

When you are finished archiving your two objects, you send the archiver object the finishEncoding message. No more objects can be encoded after that point, and you need to send this message to complete the archiving process.

The area you set aside and named dataArea now contains your archived objects in a form that you can write to a file. The message expression

```
[data writeToFile: @"myArchive" atomically: YES];
```

sends the writeToFile:atomically: message to your data stream to ask it to write its data to the specified file, which you named myArchive.

As you can see from the if statement, the writeToFile:atomically: method returns a BOOL value: YES if the write operation succeeds and NO if it fails (perhaps an invalid pathname for the file was specified or the file system is full).

Restoring the data from your archive file is simple: You just do things in reverse. First, you need to allocate a data area like before. Next, you need to read your archive file into the data area; then you have to create an NSKeyedUnarchiver object and tell it to decode data from the specified area. You must invoke decode methods to extract and decode your archived objects. When you're finished, you send a finishDecoding message to the NSKeyedUnarchiver object.

This is all done in Program 19.10.

## Program 19.10

```
#import <Foundation/NSObject.h>
#import <Foundation/NSAutoreleasePool.h>
#import <Foundation/NSString.h>
#import <Foundation/NSEnumerator.h>
#import <Foundation/NSCoder.h>
#import <Foundation/NSData.h>
#import "AddressBook.h"
#import "toDo.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSData    *dataArea;
    NSKeyedUnarchiver *unarchiver;
    Foo    *myFoo;
    AddressBook    *myBook;
    int    i;
    // Read in the archive and connect an
    // NSKeyedUnarchiver object to it
    dataArea = [NSData dataWithContentsOfFile: @"myArchive"];
```

## Chapter 19 Archiving

```
if (!dataArea) {
    NSLog (@"Can't read back archive file");
    return (1);
}

unarchiver = [[NSKeyedUnarchiver alloc]
              initForReadingWithData: dataArea];

// Decode the objects we previously stored in the archive
myBook = [unarchiver decodeObjectForKey: @"myAddressBook"];
myFoo = [unarchiver decodeObjectForKey: @"myFoo"];

[unarchiver finishDecoding];

[unarchiver release];

// Verify that the restore was successful
// (myBook list);
NSLog (@"%@\n%@\n", [myFoo strVal],
       [myBook floatVal]);

[pool release];

return 0;
}
```

## Program 19.10 Output

```
Contents of: Steve's Address Book =================
Jesse Kiser jbaker@hillmail.com
Julie Marquet jmarquet@mac.com
Stephen Kochan steve@stevekochan.com
Tony Iannino tony.iannino@techfitness.com
===============================================
This is the string
12345
98.6
```

The output verifies that the address book and your Foo object were successfully restored from the archive file.

## Using the Archiver to Copy Objects

In Program 19.2, you tried to make a copy of an array containing mutable string elements and you saw how a shallow copy of the array was made. That is, the actual strings themselves were not copied—only the references to them were.

You can use the Foundation's archiving capabilities to create a deep copy of an object. For example, Program 19.11 copies dataArray to dataArray2 by archiving dataArray into a buffer and then unarchiving it, assigning the result to dataArray2. You don't need to use a file for this process; the archiving and unarchiving process can all take place in memory.

## Program 19.11

```
#import <Foundation/NSObject.h>
#import <Foundation/NSAutoreleasePool.h>
#import <Foundation/NSString.h>
#import <Foundation/NSKeyedArchiver.h>
#import <Foundation/NSArray.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSString *data;
    NSMutableArray *dataArray = [[NSMutableArray arrayWithObjects:
                                 [NSString stringWithString: @"one"],
                                 [NSString stringWithString: @"two"],
                                 [NSString stringWithString: @"three"],
                                 nil] retain];

    NSMutableArray *dataArray2;
    NSMutableString *mStr;
    data = [NSKeyedArchiver archivedDataWithRootObject: dataArray];
    dataArray2 = [NSKeyedUnarchiver unarchiveObjectWithData: data];

    mStr = [dataArray2 objectAtIndex: 0];
    [mStr appendString: @"ONE"];

    NSLog (@"dataArray:");
    for (NSString *elem in dataArray)
        NSLog (@"%@", elem);

    NSLog (@"dataArray2:");
    for (NSString *elem in dataArray2)
        NSLog (@"%@", elem);

    [pool drain];
    return 0;
}
```

## Program 19.11 Output

```
dataArray:
one
two
three
dataArray2:
oneONE
two
three
```

The output verifies that changing the first element of dataArray2 had no effect on the first element of dataArray. That's because a new copy of the string was made through the archiving/unarchiving process.

The copy operation in Program 19.11 is performed with the following two lines:

```
data = [NSKeyedArchiver archivedDataWithRootObject: dataArray];
dataArray2 = [NSKeyedUnarchiver unarchiveObjectWithData: data];
```

You can even avoid the intermediate assignment and perform the copy with a single statement, like this:

```
dataArray2 = [NSKeyedUnarchiver unarchiveObjectWithData:
[NSKeyedArchiver archivedDataWithRootObject: dataArray]];
```

This is a technique you might want to keep in mind next time you need to make a deep copy of an object or of an object that doesn't support the NSCopying protocol.

## Exercises

- 1. In Chapter 15, Program 15.8 generated a table of prime numbers. Modify that program to write the resulting array as an XML property list to the file primes.pl. Then examine the contents of the file.

- 2. Write a program to read in the XML property list created in exercise 1 and store the values in an array object. Display all the elements of the array to verify that the restore operation was successful.

- 3. Modify Program 19.2 to display the contents of one of the XML property lists (.plist files) stored in the /Library/Preferences folder.

- 4. Write a program to read in an archived AddressBook and look up an entry based on a name supplied on the command line, like so:
  $ lookup gregory

## Part III

### Cocoa and the iPhone SDK

Licensed by David Mease

- 20 Introduction to Cocoa
- 21 Writing iPhone Applications

![](img/baa6a987bf81f56f303131b940ee64a8_463_0.png)

## Introduction to Cocoa

Throughout this book you developed programs that had a simple user interface. You relied on the NSLog routine to display messages on the console. However, as useful as this routine is, it’s very limited in its capabilities. Certainly, other programs you use on the Mac aren’t as unfriendly. In fact, the Mac’s reputation is based on its user-friendly dialogs and ease of use. Lucky for you, this is where Xcode combined with the Interface Builder application come to the rescue. Not only does this combination offer a powerful environment for program development, consisting of editing and debugging tools, and convenient access to online documentation, but it also provides an environment for easily developing sophisticated graphical user interfaces (GUIs).

The frameworks that provide the support for your applications to provide a rich user experience are called Cocoa, which actually consists of two frameworks: the Foundation framework, with which you are already familiar, and the Application Kit (or AppKit) framework. This latter framework provides the classes associated with windows, buttons, lists, and so on.

### Framework Layers

A diagram is often used to illustrate the different layers that separate the application at the topmost level from the underlying hardware. One such representation is depicted in Figure 20.1

The kernel provides the low-level communication to the hardware in the form of device drivers. It manages the system’s resources, which includes scheduling programs for execution, managing memory and power, and performing basic I/O operations.

As its name implies, Core Services provides support for a lower or “core” level than that provided in the layers above it. For example, here you find support for collections, networking, debugging, file management, folders, memory management, threads, time, and power.

The Application Services layer includes support for printing and graphics rendering, including Quartz, OpenGL, and Quicktime.
