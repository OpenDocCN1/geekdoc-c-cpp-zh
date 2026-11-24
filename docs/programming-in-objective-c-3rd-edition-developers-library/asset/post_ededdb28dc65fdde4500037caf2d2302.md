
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

The output verifies that changing the first element of `dataArray2` had no effect on the first element of `dataArray`. That's because a new copy of the string was made through the archiving/unarchiving process.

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

This is a technique you might want to keep in mind next time you need to make a deep copy of an object or of an object that doesn't support the `NSCopying` protocol.

## Exercises

- 1. In Chapter 15, Program 15.7 generated a table of prime numbers. Modify that program to write the resulting array as an XML property list to the file primes.pl. Then examine the contents of the file.

- 2. Write a program to read in the XML property list created in exercise 1 and store the values in an array object. Display all the elements of the array to verify that the restore operation was successful.

- 3. Modify Program 19.2 to display the contents of one of the XML property lists (.plist files) stored in the /Library/Preferences folder.

- 4. Write a program to read in an archived AddressBook and look up an entry based on a name supplied to the command line, like so:

```
$ lookup gregory
```

## Introduction to Cocoa and Cocoa Touch

Throughout this book you developed programs that had a simple user interface. You relied on the NSLog routine to display your output in the form of simple lines of text. However, as useful as this routine is, it is very limited in its capabilities. Certainly, other programs you use on the Mac or iPhone aren’t unfriendly. In fact, the Mac’s reputation is based on its user-friendly dialogs and ease of use. Lucky for you, this is where Xcode and its built-in user interface design tool come to the rescue. Not only does this combination offer a powerful environment for program development, consisting of editing and debugging tools, and convenient access to online documentation, but it also provides an environment for easily developing sophisticated graphical user interfaces (GUIs).

The framework that provides the support for your Mac OS X applications to provide a rich user experience are called Cocoa, which actually consists of three frameworks: the Foundation framework, with which you are already familiar, the Core Data framework, for easily storing and managing data that is database-driven, and the Application Kit (or AppKit) framework. This last framework provides the classes associated with windows, buttons, lists, and so on.

### Framework Layers

A diagram is often used to illustrate the different layers that separate the application at the topmost level from the underlying hardware. One such representation is depicted in Figure 20.1.

The kernel provides the low-level communication to the hardware in the form of device drivers. It manages the system’s resources, which includes scheduling programs for execution, managing memory and power, and performing basic I/O operations.

As its name implies, Core Services provides support at a lower or “core” level than that provided in the layers above it. For example, here you find support for collections, networking, debugging, file management, folders, memory management, threads, time, and power.

![](img/5fde706c2403471710635b881cbb8ab4_464_0.png)

The Application Service layer includes support for printing and graphics rendering, including Quartz, OpenGL, and Quicktime.

Directly below your application sits the Cocoa layer. As noted, Cocoa includes the Foundation, Core Data, and AppKit frameworks. Foundation offers classes for working with collections, strings, memory management, the file system, archiving, and so on. AppKit provides classes for managing views, windows, documents, and the rich user interface for which Mac OS X is well known.

From this description, there seems to be duplication of functionality between some of the layers. Collections exist in both the Cocoa and Core Services layers. However, the former builds on support of the latter. Also, in some cases, a layer can be bypassed or “bridged.” For example, some Foundation classes, such as those that deal with the file system, rely directly on functionality in the Core Services layer and so bypass the Application Services layer. In many cases, the Foundation framework defines an object-oriented mapping of data structures defined in the lower-level Core Services layer (which is written primarily in the procedural C language).

## Cocoa Touch

iOS devices like the iPhone, the iPod Touch, and the iPad contain a computer that runs a scaled-down version of Mac OS X. Some features in the iPhone’s hardware, such as its accelerometer, are unique to the phone and are not found in other Mac OS X computers, such as MacBook Pros or iMacs.

> **Note**
> Actually, Mac notebooks contain an accelerometer so that the hard drive can be parked if the computer gets dropped; however, you can't access this accelerometer directly from your programs.

Whereas the Cocoa frameworks are designed for application development for Mac OS X desktop and notebook computers, the Cocoa Touch frameworks are for applications targeted for iOS devices.

Both Cocoa and Cocoa Touch have the Foundation and Core Data frameworks in common. However, the UIKit replaces the AppKit framework under Cocoa Touch, providing support for many of the same types of objects, such as windows, views, buttons, text fields, and so on. In addition, Cocoa Touch provides classes for working with the accelerometer, gyroscope, triangulating your location with GPS and WiFi signals, and the touch-driven interface, and also eliminates classes that aren't needed.

That concludes this brief overview of Cocoa and Cocoa Touch. In the next chapter, you learn how to write an application for the iPhone, using the simulator that is part of the iOS SDK.

*This page intentionally left blank*

## Writing iOS Applications

In this chapter, you’ll develop two simple iPhone applications. The first illustrates some fundamental concepts to familiarize you with using Interface Builder, making connections, and understanding delegates, outlets, and actions. For the second iPhone application, you’ll build a fraction calculator. It combines what you learned while developing the first application with what you learned throughout the rest of the book. The same principles you learn here can be used to develop applications for other iOS devices as well.

### The iOS SDK

To write an iPhone application, you have to install Xcode and the iOS SDK. This SDK is available free of charge from Apple’s Web site. To download the SDK, you’ll need to first register to be an Apple Developer. That process is also free. To get the appropriate links, you can start at developer.apple.com and navigate to the appropriate point. It’s a great idea to become familiar with that site.

The discussions in this chapter are based on Xcode 4 and the iOS SDK for iPhone OS 4.3. Later versions of either should be compatible with what’s described here. If you notice your screens look different than those shown, it may be because you’re using a different version of Xcode. In that case, check the forum at classroomM.com/objective-c for current information.

### Your First iPhone Application

The first application shows how you can put a black-colored window on the iPhone’s screen, allow for the user to press a button, and then display some text in response to the pressing of that button.

> > **Note**
> > The second application is more fun! You use the knowledge gained from your first application to build a simple calculator that does operations with fractions. You can use your Fraction class that worked with earlier in the book, as well as a modified Calculator class. This time, your calculator needs to know how to work with fractions.
