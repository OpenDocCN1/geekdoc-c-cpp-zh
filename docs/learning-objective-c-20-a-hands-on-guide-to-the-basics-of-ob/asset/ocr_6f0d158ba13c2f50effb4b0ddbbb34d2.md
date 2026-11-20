NSRange is used extensively in string processing to denote substrings:

```
NSString *string = @"abcdefghijklmnopqrstuvwxyz";
NSRange *range = NSMakeRange(5, 10);
NSString *substring = [string substringWithRange:range];
NSLog(@"%Substring is %@", substring);
```

The preceding code uses the Foundation function NSMakeRange to create an NSRange structure beginning at 5 with a length of 10. The range structure is used as an argument to the NSString method substringWithRange: to create a substring beginning at character index 5 and extending out for 10 characters. When the code is executed, it produces the following output:

Substring is fghijklmno

Although they are declared in Foundation, NSPoint, NSSize, and NSRect are used throughout the AppKit to define the size and position of views, controls, and windows, and in the course of drawing graphics.

> **Note**
> NSPoint, NSSize, and NSRect are not defined in the iPhone version of Foundation. The UIKit uses the Core Graphics structures CGPoint, CGSize, and CGRect.

NSPoint, NSSize, and NSRect have the same memory layouts as their Core Graphics equivalents, CGPoint, CGSize, and CGRect. If you have to descend to the Core Graphics level for some of your drawing, you can go back and forth between the Foundation and Core Graphics structures by using the Foundation functions NSRectToCGRect and NSRectFromCGRect:

```
NSRectFromCGRect:
NSRect nsRect = NSMakeRect( 0.0, 0.0, 100.0, 100.0 );
CGRect cgRect = NSRectToCGRect( nsRect );
```

In the other direction:

```
CGRect cgRect = CGRectMake( 0.0, 0.0, 100.0, 100.0 );
NSRect nsRect = NSRectFromCGRect( cgRect );
```

Besides the creation functions, Foundation defines a number of other functions for working with NSRange, NSPoint, NSSize, and NSRect.¹

# # Summary

This chapter covered some of the most commonly used Foundation classes: NSString, NSArray, NSDictionary, NSSet, NSNumber, NSData, and NSURL. NSString and NSArray are safer than their plain C analogs because they are bounds checked. The NSDictionary class implements associative arrays similar to those found in other lan-

1. See http://developer.apple.com/mac/library/documentation/Cocoa/Reference/Foundation/ Miscellaneous/Foundation_Functions/Reference/reference.html.