
NSRange is used extensively in string processing to denote substrings:

```
NSString *string = @"abcdefghijklmnopqrstuvwxyz";
NSRange range = NSMakeRange(5, 10);
NSString *substring = [string substringWithRange:range];
NSLog(@"Substring is %@", substring);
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

## Summary

This chapter covered some of the most commonly used Foundation classes: NSString, NSArray, NSDictionary, NSSet, NSNumber, NSData, and NSURL. NSString and NSArray are safer than their plain C analogs because they are bounds checked. The NSDictionary class implements associative arrays similar to those found in other languages. The NSNumber class provides a wrapper for numeric values so that numbers can be treated as objects when necessary. NSData provides similar wrapping services for blocks of bytes. The last section of the chapter examined some Foundation entities that are plain C structures: NSRange, NSPoint, NSSize, and NSRect.

1. See http://developer.apple.com/mac/library/documentation/Cocoa/Reference/Foundation/Miscellaneous/Foundation_Functions/Reference/reference.html.

## Exercises

- 1. Verify that the Foundation array classes are bounds checked:
  - Create an NSMutableArray and populate it with three NSString objects.
  - Using the method objectAtIndex:, try to retrieve an object from index -1. Try again with index 3. What happens?
  - Using the method insertObject:atIndex:, try to insert another NSString at index -1. What happens?
  - Now try to insert the new string at index 3. Explain your results.

- 2. Practice using dictionaries:
  - Create an empty NSMutableDictionary.
  - Add the names of some your family and friends (as NSStrings) to the dictionary. Use strings representing their relationships to you as the keys:
    [friendsAndFamilyDict addObject: @"Martin" forKey: @"Father"];
  - Verify that you can insert the same object into the dictionary more than once using different keys.
  - Try to insert a different object using a key that you have already used. What happens?
  - Using objectForKey:, try to retrieve the value for a non-existent key. Does the program crash?

- 3. Create an Adder class with a class method that takes two NSNumber objects as arguments and returns their sum as an NSNumber. (Assume for this exercise that the NSNumber objects contain float values.) Write a small program to test your method.

- 4. Sort an NSArray:
  - Create an NSArray that holds the following strings: @"Raspberry", @"Peach", @"Banana", @"Blackberry", @"Blueberry", and @"Apple".
  - Obtain a sorted version of the array using the NSArray method sortedArrayUsingSelector:. Use the selector for the NSString method caseInsensitiveCompare: as the argument. You should read the documentation for sortedArrayUsingSelector: and caseInsensitiveCompare: before proceeding.
  - Log the contents of the newly created sorted array.

- 5. Practice working with `NSData`:
  - Create an `NSMutableData` object with a buffer of 50 bytes.
  - Get a pointer to the object's buffer.
  - Use the pointer to write the first 50 integers into the buffer.
  - Write the contents of your `NSMutableData` object to a file.
  - In a second program, use the file to initialize an `NSData` object.
  - Get the pointer to the `NSData` object's buffer.
  - Use the pointer to log the values stored in the buffer and verify that everything worked correctly.

- 6. Create a class that logs its `retain` and `release` messages. You can do this by overriding `retain` and `release`. In both methods, insert an `NSLog` statement as the first line in the method, and then call the superclass version of the method. Use your class with an `NSMutableArray` and an `NSMutableDictionary`, and verify that:
  - An object is retained when it is placed in the collection.
  - An object is released when it is removed from the collection.
  - An object is released if it is in the collection when the collection is deallocated.

# Control Structures in Objective-C

Chapter 1, "C, The Foundation of Objective C," covered the basic C language control statements used for looping and branching: if, for, and while. This chapter examines how these statements are typically used in an Objective-C setting. It also covers some additional Objective-C looping constructs including the Fast Enumeration feature that is new with Objective-C 2.0. Finally (pardon the pun), it will cover Objective-C's exception system.

## if Statements

As noted in Chapter 3, "An Introduction to Object-Oriented Programming," Objective-C defines its own Boolean type, BOOL, and the constants YES and NO to represent true and false. A message expression that returns a BOOL can go into the condition part of an if statement, as shown here:

```
NSArray *employeeNames = ...;
NSString *nameOne = @"Ralph";

if ( [employeeNames containsObject: nameOne] )
{
    ...
}
```

You can use expressions that return a BOOL with the usual logical operators to make compound conditions:

```
NSArray *employeeNames = ...;
NSString *nameOne = @"Ralph";
NSString *nameTwo = @"Alice";

if ( [employeeNames containsObject: nameOne] &&
    [employeeNames containsObject: nameTwo] )
{
    ...
}
```

Remember that C uses short circuit evaluation with compound conditions. If nameOne isn't contained in employeeNames, the second message expression in the condition is not executed. It doesn't make any difference in the preceding example, but it could make a difference if your message expressions have side effects.

## A Warning About Explicit Comparisons

Be very careful when making explicit comparisons to YES and NO. The following is merely verbose:

```
NSArray *employeeNames = ...
NSString *nameOne = @"Ralph";
```

```
// Technically OK, but verbose
```

```
if ( [employeeNames containsObject: nameOne] == NO )
{
    NSLog( @"@@ doesn't work here." );
}
```

However, an explicit comparison to YES is a slippery slope that can lead to bugs:

```
NSArray *employeeNames = ...
NSString *nameOne = @"Ralph";
```

```
// Not yet a bug, but dangerous
```

```
if ( [employeeNames containsObject: nameOne] == YES )
{
    NSLog( @"@@ works here." );
}
```

The explicit comparison is OK in the preceding example because containsObject: will only return one of the two values, YES or NO. But if you get in the habit of making explicit comparisons to YES, the practice can get you into trouble. Let's say you have an NSString and you want to do something with it only if the string has a non-zero length. If you write the following, thinking "non-zero means true," you are in trouble:

```
NSString *nameOne = @"Ralph";
```

```
// WRONG!
```
