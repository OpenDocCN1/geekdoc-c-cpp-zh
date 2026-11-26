# Using Objective-C Compiler Directives

Objective-C compiler directives begin with @. You often use them to describe portions of a file. In the .h files, for example, @interface marks the beginning of the header interface code. That section is terminated by @end.

In the .m files, @implementation marks the beginning of the implementation, and it is terminated by @end.

Other common Objective-C compiler directives are used to introduce forward declarations such as @class MyClass or @protocol MyProtocol, which are defined in other parts of your code. (Forward declarations are promises that something will be declared later on; but in the meantime, you can use it in the code you are writing.)

Strings in Objective-C are delimited with @"this is a string"

where the @ alerts the compiler that a string follows.

# Summary

In this hour, you have seen the compiler directives that let you communicate with the preprocessor. You have also seen the basic structure of interface (.h) and message (.m) files.

# Q&A

Q. What do prefix headers do?

A. They usually contain defines that determine what gets compiled. Frequently they control conditional compilation based on what versions of SDKs are installed.

Q. How do you include C code in an Objective-C project?

A. C code is placed in a file with the extension .m just like any other Objective-C source code you write to implement a method. You can also use it inside other files. C compiles without issues (providing there are no syntax errors) in the compilers used in Xcode.