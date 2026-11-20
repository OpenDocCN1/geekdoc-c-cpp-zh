The code that Xcode generates is shown in Listing 4.1.

# Listing 4.1 HelloObjectiveC.m (first version)

```
1 #import <Foundation/Foundation.h>
2
3 int main (int argc, const char * argv[]) {
4     NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
5
6     // insert code here...
7     NSLog(@"Hello, World!");
8     [pool drain];
9     return 0;
10 }
```

Notice that Xcode has created a trivial “Hello World” program for you. The NSLog statement in Line 7 prints out “Hello World.” This is convenient if your only goal is to acquire a “Hello World” program, but it doesn’t provide much of a learning experience. In the next section, you’ll create an object-oriented version of HelloObjectiveC by removing the NSLog statement and replacing it with an object that issues greetings.

Looking at the rest of the code:

+   - Line 1: This line imports the header files for the classes in the Foundation framework. The Foundation contains classes for strings, arrays, dictionaries, and other necessities. To use any of these classes, you must import the corresponding header files, so most programs import them as a group, either directly, as shown here, or by importing Cocoa/Cocoa.h.
+   - Line 3: This line begins the program’s main function (the lines between the curly brackets). Every Objective-C program requires a main function. When the program is started, the OS transfers control to the main function. The program begins executing statements in the main function body and continues until it reaches the return statement at the bottom of the main function.

The int preceding the main indicates that main should return an integer. int argc and const char * argv[] are the arguments to main. argc (for argument variable) is an array of C-strings. argc (for argument count) is the number of elements in argv. The first element of argv, argv[0], is always present. It is the name of the program. If argc is greater than one, the remaining elements of argv are arguments passed in to the program from the command line. You don’t need these for most programs, but Xcode puts them in for you when it generates the files for a new application.

+   - Line 4 creates and Line 8 empties an autorelease pool. Autorelease pools are an advanced feature of Objective-C’s reference counted memory-management system. Autorelease pools are covered in Chapter 14, “Reference Counting,” but they aren’t needed for the examples in this chapter. Just ignore these lines for now.