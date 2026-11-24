This statement must appear before any of the #define statements contained in metric.h are referenced and is typically placed at the beginning of the source file. The preprocessor looks for the specified file on the system and effectively copies the contents of the file into the program at the precise point at which the #import statement appears. So, any statements inside the file are treated just as if they had been directly typed into the program at that point.

The double quotation marks around the header filename instruct the preprocessor to look for the specified file in one or more file directories (typically, first in the directory that contains the source file, but the actual places the preprocessor searches can be specified in Xcode).

Enclosing the filename within the characters < and > instead, as in

```
Click here to view code image
`#import <Foundation/Foundation.h>`
```

causes the preprocessor to look for the include file only in the special “system” header file directory or directories; the current directory will not be searched. Again, with Xcode, you can specify the directories to be searched.

One of the nicest things about the import file capability is that it enables you to centralize your definitions, thus ensuring that all programs reference the same value. Furthermore, errors discovered in one of the values contained in the include file need be corrected in only that one spot, thus eliminating the need to correct every program that uses the value. Any program that referenced the incorrect value would simply have to be recompiled and would not have to be edited.

As of Xcode 5, you may see a directive that looks like this:

```
@import UIKit;
```

This is a feature known as modules, which supports the ability for system header files to be preprocessed more quickly (by precompiling them) and also avoids potential namespace conflicts.

# Conditional Compilation

The Objective-C preprocessor offers a feature known as conditional compilation. Conditional compilation is often used to create one program that can be compiled to run on different computer systems. It is also often used to switch on or off various statements in the program, such as debugging statements that print the values of variables or trace the flow of program execution.

# The #ifdef, #endif, #else, and #ifndef Statements

Unfortunately, a program sometimes must rely on system-dependent parameters that need to be specified differently on different devices (for example, an iPhone versus an iPad) or on a particular version of the operating system (for example, Leopard versus Snow Leopard).

If you have a large program that has many such dependencies on the particular hardware or software of the computer system (you should minimize this as much as possible), you might end up with many values that would have to be changed to run in the other environment.

You can help reduce the problem of having to change these values and can incorporate into the program the values of these defines for each different machine by using the conditional compilation capabilities of the preprocessor. As a simple example, the following statements have the effect of defining kImageFile to @"barnHD.png" if the symbol IPAD has been previously defined, and to @"barn.png" otherwise: