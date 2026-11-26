In reality, many people wind up working with classes that are a combination of representations of the physical world in code and those that are abstractions of processes.

# NOTE

# The History of the Objective-C Currency Converter

A currency converter is a good process to implement in a class because it is fairly easily understood. For that reason, it has long been used as an example of Objective-C and the Cocoa framework (historically known as the Rhapsody framework from Apple, the OpenStep framework, and the NeXTSTEP framework before that from NeXT). The example used here focuses on the Objective-C code; the Currency Converter example was used to demonstrate the code as well as the frameworks and their support for the user interface. It was published by NeXT Software, Inc., and Apple several times during the period 1993–1997.

Most of the time, each class is written using two files: a header file (.h) with the interface and a .m file containing the implementation. You can put the interface and implementation in the same file, and you can put several classes together. Combining classes in a single file is usually done only for very short utility classes or for private classes that should not be available for use by other classes.

# Getting Ready to Create the Class

Before you start to create the class, make certain that you know what it is that you want the class to represent and what you want it to do. A critical part of the design of an object-oriented system is defining the classes. Often, a second, third, or even hundredth pass is needed to refine the class structure. However, at any given moment, you should make certain you know what it is you want to build.

# NOTE

As a matter of good design, you also should keep an eye out for other classes in your design that are related to the one you are thinking about. It might be the case that you want to create a class/superclass structure—possibly with an abstract superclass that is never instantiated. The goal is to have the simplest structure with as little repetition and overlap as possible.

After you have decided on what the class is that you want to create, you should name it. Apple’s current guidance on naming conventions is that class names should start with a two- or three-letter prefix in capital letters. This typically identifies the framework of which the class is a part. If it is not part of a framework, it might identify the project.