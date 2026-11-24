

```
// long value
myNumber = [NSNumber numberWithLong: 0xabcdef];
NSLog(@"%lx", [myNumber longValue]);

// char value
myNumber = [NSNumber numberWithChar: 'X'];
NSLog(@"%c", [myNumber charValue]);

// float value
floatNumber = [NSNumber numberWithFloat: 100.00];
NSLog(@"%g", [floatNumber floatValue]);

// double
myNumber = [NSNumber numberWithDouble: 12345e+15];
NSLog(@"%lg", [myNumber doubleValue]);

// Wrong access here
NSLog(@"%li", (long) [myNumber integerValue]);

// Test two Numbers for equality
if ([intNumber isEqualToNumber: floatNumber] == YES)
    NSLog(@"Numbers are equal");
else
    NSLog(@"Numbers are not equal");

// Test if one Number is <, ==, or > second Number
if ([intNumber compare: myNumber] == NSOrderedAscending)
    NSLog(@"First number is less than second");
}
return 0;
}
```

## Program 15.1 Output

Click here to view code image

```
100
abcdef
X
100
1.2345e+19
-9223372036854775808
0
Numbers are equal
First number is less than second
```

The NSNumber class contains many methods that allow you to create NSNumber objects with initial values. For example, the line

Click here to view code image

```
intNumber = [NSNumber numberWithInteger: 100];
```

creates an object from an integer whose value is 100.

The value retrieved from an NSNumber object must be consistent with the type of value that was stored in it. So, in the statement that follows in the program

Click here to view code image

```
myInt = [intNumber integerValue];
```

retrieves the integer value stored inside intNumber and stores it inside the NSInteger variable myInt. Note that NSInteger is not an object, but a typedef for a basic data type. It is typedef'ed either to a long for 64-bit builds or to an int for 32-bit builds. A similar typedef for NSUInteger exists for working with unsigned integers in your program.

In the NSLog call, we cast the NSInteger myInt to a long and use the format characters %li to ensure that the value will be passed and displayed correctly even if the program is compiled for a 32-bit architecture.

For each basic data type, a class method exists that allocates an NSNumber object and sets it to a specified value. These methods begin with numberWith followed by the type, as in numberWithLong:, numberWithFloat:, and so on. In addition, instance methods can be used to set a previously alloc'ed NSNumber object to a specified value. These all begin with initWith, as in initWithLong: and initWithFloat:.

Table 15.1 lists the class and instance methods for setting values for NSNumber objects and the corresponding instance methods for retrieving their values.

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

## Table 15.1 NSNumber Creation and Retrieval Methods

## Note

In versions of Xcode earlier than 4.2, it mattered more which version of the method you used. The class method would create an object that was *autoreleased*, whereas the *alloc*'ed versions created objects whose memory you were responsible for releasing when you were done using them (under iOS). The introduction of Automatic Reference Counting (ARC) to Objective-C means that a strong motivation no longer exists to use one form of a method over the other because memory management is now handled automatically.

Returning to Program 15.1, the program next uses the class methods to create *long*, *char*, *float*, and *double* NSNumber objects. Notice what happens after you create a *double* object with the line

Click here to view code image

```
myNumber = [NSNumber numberWithDouble: 12345e+15];
```

and then try to (incorrectly) retrieve and display its value with the following line:

Click here to view code image

```
NSLog(@"%li", (long) [myNumber integerValue]);
```

We show the output as -9223372036854775808, but you may get a different result because the access is not valid. Also, you get no error message from the system. In general, it's up to you to ensure that if you store a value in an NSNumber object, you retrieve it in a consistent manner.

Inside the if statement, the message expression

Click here to view code image

```
`[intNumber isEqualToNumber: floatNumber]`
```

uses the isEqualToNumber: method to numerically compare two NSNumber objects. The program tests the returned BOOL value to see whether the two numbers are equal.

You can use the compare: method to test whether one numeric value is numerically less than, equal to, or greater than another. The message expression

Click here to view code image

```
`[intNumber compare: myNumber]`
```

returns the value NSOrderedAscending if the numeric value stored in intNumber is less than the numeric value contained in myNumber, returns the value NSOrderedSame if the two numbers are equal, and returns the value NSOrderedDescending if the first number is greater than the second. These values are defined in the header file NSObject.h, which is included when you import Foundation.h.

Note that you cannot change the value of a previously created NSNumber object. For example, this does not work:

Click here to view code image

```
NSNumber *myNumber = [[NSNumber alloc] initWithInt: 50];
...
[myNumber initWithInt: 1000];
```

This last statement will cause your program to crash when it is run. All number objects must be newly created, meaning that you must invoke either one of the methods listed in the first column of Table 15.1 on the NSNumber class or one of the methods listed in the second column using the result from the alloc method, as shown in the first line of the previous example.

Just to make sure you understand the distinction in using numberWithInt: versus numberWithInteger:, just follow these rules:

- 1. If you create an integer using numberWithInt:, you should retrieve its value using intValue, and you can display its value using %i as the format characters.
- 2. If you create an integer using numberWithInteger:, you should retrieve its value using integerValue, and you should cast it to a long if it is displayed or used to format a string with a method like stringWithFormat:. The format characters to use would be %li in such cases.

A similar discussion applies to using numberWithUnsignedInt: versus numberWithUnsignedInteger:.

A recent extension to the Objective-C language allows number objects to be created within your program by using the notation @expression. Take a look at Program 15.2 to see how you can use this syntax.

## Program 15.2

Click here to view code image

```
// Working with Literal Number Objects

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        NSNumber    *myNumber, *floatNumber, *intNumber;
        NSInteger   myInt;

        // integer
        intNumber = @100;
        myInt = [intNumber integerValue];
        NSLog (@"%li", (long) myInt);

        // long value
        myNumber = @0xabcdefL;
        NSLog (@"%lx", [myNumber longValue]);

        myNumber = @'X';
        NSLog (@"%c", [myNumber charValue]);

        // float value
        floatNumber = @100.0f;
        NSLog (@"%g", [floatNumber floatValue]);
    }

    return 0;
}
```

## Program 15.2 Output

```
100
abcdef
X
100
```

Program 15.2 shows number objects created from simple objects, but you could also write an expression such as the following:

Click here to view code image

```
NSNumber *center = @((start + end) / 2.0);
```

Note that you need to use parenthesis after the @ if the value that follows is an expression or a variable. You will encounter NSNumber objects again in programs throughout the remainder of this chapter. You might want to look at the documentation for the NSDecimalNumber class before moving on to the next section. That class is a subclass of NSNumber and provides methods for doing

