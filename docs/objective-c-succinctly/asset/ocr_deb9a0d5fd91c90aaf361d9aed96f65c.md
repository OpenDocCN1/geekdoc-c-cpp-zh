![](bbox=[0.343, 0.096, 0.656, 0.178])

# Figure 12: Selecting build targets for the new class

Finally, click **Create** to create the class. In the Xcode file navigator, you should now find two new classes: **Person.h** and **Person.m**. Just like the C programming language, Objective-C uses **.h** as the extension for header files, which contain the interface for a particular function or class—this is not to be confused with a C# interface, which is called a **protocol** in Objective-C. The **.m** file is the corresponding implementation for the **Person** class.

Separating a class' interface from its implementation makes it possible to hide implementation details from third-party objects. Other files that need to interact with the class import the **header** file—never the implementation file. This provides the abstract definition necessary to call methods and access properties while being completely independent of the class' implementation.

# Components of a Class

In the project navigator, select **Person.h** to open it in the editor panel. You should see the following Objective-C code:

```
```objectivec
#import <Foundation/Foundation.h>

@interface Person : NSObject

@end
```
```

The **#import** directive includes another file in the current context. Including a header file gives us access to all of the classes and functions it defines. In this case, we included the Foundation framework. The Foundation framework defines the basic constructs of the Objective-C language—things like strings, arrays, dictionaries, etc.—so it's a necessary part of virtually every Objective-C program.

The **@interface** directive begins an interface for a class. Next comes the class name, **Person**, followed by a colon and the parent class, **NSObject**. As noted earlier, **NSObject** is the top-level object in Objective-C. It contains the necessary methods for creating and destroying instances, along with some other useful functionality shared by all objects.

Any methods or properties would be declared before the **@end** directive, but right now, **Person.h** is an empty interface. We'll change that in a minute, but first let's take a quick glance at the implementation file, **Person.m**:

```
```objectivec
#import "Person.h"
```
```