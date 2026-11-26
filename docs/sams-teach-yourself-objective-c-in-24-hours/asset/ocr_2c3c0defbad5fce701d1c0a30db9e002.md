# HOUR 13
Building on the Foundation

# What You'll Learn in This Hour

+   - Exploring the frameworks that extend Objective-C
+   - Understanding Foundation policies and paradigms
+   - Working with mutable classes
+   - Using class clusters
+   - Handling notifications

# Exploring the Foundation Framework

This book is about the Objective-C language; the Cocoa and Cocoa Touch frameworks are outside the scope of the book. However, the Foundation framework is relevant. The earliest guide to Objective-C, *Object Oriented Programming: An Evolutionary Approach* by Brad J. Cox (who codeveloped the language with Tom Love) was published in 1986. It describes Objective-C before the NeXT extensions and before the later extensions at Apple that culminated in OS X and iOS. The objects and methods listed in this book for the most part are still part of the language today. They were organized into collections in 1986; today they are organized into *frameworks*, a somewhat different structure, but still an organizing tool for objects.

These classes and methods are part of the language itself: Today, they are part of the Foundation framework (sometimes referred to simply as Foundation). They include the root class, `NSObject`. The `performSelector` method discussed at length in Hour 12, “Routing Messages with Selectors,” for example, is a method of `NSObject` in the Cox book. Today, it has moved from `NSObject` itself to the `NSObject` protocol, but that is a relatively minor change.

The major Cocoa and Cocoa Touch frameworks are AppKit (OS X) and UIKit (iOS). These differ from the Foundation framework in that Foundation has nothing to do with the user interface. Thus, windows, views, and controls are not found anywhere in Foundation. There are a number of other Cocoa frameworks such as Core Data, Address Book, WebKit (only public in OS X), iAd (iOS only), and Preference Panes (OS X only). These are also beyond the scope of this book.