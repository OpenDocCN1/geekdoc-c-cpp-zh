| Creation and Initialization Class Method | Initialization Instance Method | Retrieval Instance Method |
| :--- | :--- | :--- |
| numberWithChar: | initWithChar: | charValue |
| numberWithUnsignedChar: | initWithUnsignedChar: | unsignedCharValue |
| numberWithShort: | initWithShort: | shortValue |
| numberWithUnsignedShort: | initWithUnsignedShort: | unsignedShortValue |
| numberWithInteger: | initWithInteger: | integerValue |
| numberWithUnsignedInteger: | initWithUnsignedInteger: | unsignedIntegerValue |
| numberWithInt: | initWithInt: | intValue |
| numberWithUnsignedInt: | initWithUnsignedInt: | unsignedIntValue |
| numberWithLong: | initWithLong: | longValue |
| numberWithUnsignedLong: | initWithUnsignedLong: | unsignedLongValue |
| numberWithLongLong: | initWithLongLong: | longLongValue |
| numberWithUnsignedLongLong: | initWithUnsignedLongLong: | unsignedLongLongValue |
| numberWithFloat: | initWithFloat: | floatValue |
| numberWithDouble: | initWithDouble: | doubleValue |
| numberWithBool: | initWithBool: | boolValue |

# Table 15.1 NSNumber Creation and Retrieval Methods

# Note

In versions of Xcode earlier than 4.2, it mattered more which version of the method you used. The class method would create an object that was *autoreleased*, whereas the *alloc*'ed versions created objects whose memory you were responsible for releasing when you were done using them (under iOS). The introduction of Automatic Reference Counting (ARC) to Objective-C means that a strong motivation no longer exists to use one form of a method over the other because memory management is now handled automatically.

Returning to Program 15.1, the program next uses the class methods to create *long*, *char*, *float*, and *double* NSNumber objects. Notice what happens after you create a *double* object with the line

Click here to view code image

```
myNumber = [NSNumber numberWithDouble: 12345e15];
```

and then try to (incorrectly) retrieve and display its value with the following line:

Click here to view code image

```
NSLog(@"%li", (long) [myNumber integerValue]);
```