# On Objective-C and Language Design

I've said before that Objective-C is quite adaptable. Overall, it does not complain excessively: dynamic languages rule. As usual, the least entertaining aspect is the stupid block syntax.

It is enjoyable to use a programming language with an entirely different coding style than what it was created for. However, if you examine Objective-C source files from the mid-1990s and compare them to modern UIKit, you will see that they are not the same language. In old-style ObjC, the id type was inferred for arguments and return types (it still functions), and methods often returned self rather than void.¹

In the Objective-C community, Higher-Order Messaging is hardly a novel notion. Of course, there are the KVC collection operators, such as [items valueForKeyPath:@"@sum.price"]; the mere existence of NSInvocation demonstrates that language maintainers have long been interested in this area.

Before UIKit and stackoverflow, cocoaedev.com had this page: http://cocoaevdev.com/HigherOrderMessaging.

We wonder what the Cocoa Target-Action paradigm might look like if it were redesigned with Functional Programming in mind. The last consideration is that we implemented block methods as read-only attributes. What if method properties were read/write? At runtime, we might write NSString.plus = <something else> for the whole class or for a particular instance.

# WRITE OBJECTIVE-C CODE

If we have never developed for iOS or Mac OS X, we must familiarize ourselves with Objective-C, the major programming language. Objective-C is not a difficult programming language, and once we get familiar with it, we will recognize its beauty. The Objective-C programming language permits complex object-oriented programming. It expands the conventional ANSI C programming language by adding syntax for class and method definitions. Additionally, it encourages the dynamic expansion of classes and interfaces, which any class may adopt.

If we are acquainted with ANSI C, the material below should assist you in learning the fundamental syntax of Objective-C. And if we've coded in other object-oriented languages, we'll discover that Objective-C supports