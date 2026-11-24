
```objectivec
int main(int argc, char *argv[])
{
    @autoreleasepool {
        int numerator = 1;
        int denominator = 3;
        NSLog(@"The fraction is %i/%i", numerator, denominator);
    }
    return 0;
}
```

## Program 3.1 Output

```
The fraction is 1/3
```

In Program 3.1, the fraction is represented in terms of its numerator and denominator. After the @autoreleasepool directive, the two lines in main both declare the variables numerator and denominator as integers and assign them initial values of 1 and 3, respectively. This is equivalent to the following lines:

```objectivec
int numerator, denominator;
numerator = 1;
denominator = 3;
```

We represented the fraction 1 / 3 by storing 1 in the variable numerator and 3 in the variable denominator. If you needed to store a lot of fractions in your program, this could be cumbersome. Each time you wanted to refer to the fraction, you'd have to refer to the corresponding numerator and denominator. And performing operations on these fractions would be just as awkward.

It would be better if you could define a fraction as a single entity and collectively refer to its numerator and denominator with a single name, such as myFraction. You can do that in Objective-C, and it starts by defining a new class.

Program 3.2 duplicates the functionality of Program 3.1 using a new class called Fraction. Here, then, is the program, followed by a detailed explanation of how it works.

## Program 3.2

Click here to view code image

```objectivec
// Program to work with fractions - class version
#import <Foundation/Foundation.h>
// ---- @interface section ----
@interface Fraction: NSObject
- (void) print;
- (void) setNumerator: (int) n;
- (void) setDenominator: (int) d;
@end
```

```objectivec
//--- @implementation section ---
@implementation Fraction
{
    int numerator;
    int denominator;
}
- (void) print
{
    NSLog(@"%i/%i", numerator, denominator);
}
- (void) setNumerator: (int) n
{
    numerator = n;
}
- (void) setDenominator: (int) d
{
    denominator = d;
}
@end
```

```objectivec
//--- program section ---
int main(int argc, char *argv[])
{
    @autoreleasepool {
        Fraction *myFraction;

        // Create an instance of a Fraction

        myFraction = [Fraction alloc];
        myFraction = [myFraction init];

        // Set fraction to 1/3

        [myFraction setNumerator: 1];
        [myFraction setDenominator: 3];

        // Display the fraction using the print method

        NSLog(@"The value of myFraction is:");
        [myFraction print];
    }
    return 0;
}
```

## Program 3.2 Output

The value of myFraction is:
1/3

As you can see from the comments in Program 3.2, the program is logically divided into three

- @interface section
- @implementation section
- program section

The @interface section describes the class and its methods, and the @implementation section contains the actual code that implements the methods declared in the interface section. The program section contains the program code to carry out the intended purpose of the program.

> **Note**
>
> You can also declare the instance variables for a class in the interface section. The ability to do it in the implementation section was added as of Xcode 4.2 and is considered a better way to define a class. You learn more about why in a later chapter.

Each of these sections is a part of every Objective-C program, even though you might not need to write each section yourself. As you'll see, each section is typically put in its own file. For now, however, we keep it all together in a single file.

## The @interface Section

When you define a new class, you have to tell the Objective-C compiler where the class came from. That is, you have to name its parent class. Next, you need to define the type of operations, or methods, that can be used when working with objects from this class. And, as you learn in a later chapter, you also list items known as properties in this special section of the program called the @interface section. The general format of this section looks like this:

Click here to view code image

```objectivec
@interface NewClassName: ParentClassName
propertyAndMethodDeclarations;
@end
```

By convention, class names begin with an uppercase letter, even though it's not required. This enables someone reading your program to distinguish class names from other types of variables by simply looking at the first character of the name. Let's take a short diversion to talk a little about forming names in Objective-C.

## Choosing Names

In Chapter 2, “Programming in Objective-C,” you used several variables to store integer (int) values. For example, you used the variable sum in Program 2.4 to store the result of the addition of the two integers 50 and 25.

The Objective-C language allows you to store data types other than just integers in variables as well, as long as the proper declaration for the variable is made before it is used in the program. Variables can be used to store floating-point numbers, characters, and even objects (or, more precisely, references to objects).

The rules for forming names are quite simple: They must begin with a letter or underscore (_), and they can be followed by any combination of letters (uppercase or lowercase), underscores, or the digits 0 through 9. The following is a list of valid names:

- sum
- pieceFlag
- i
- myLocation
- numberOfMoves
- sysFlag
- ChessBoard

However, the following names are not valid for the stated reasons:

- sum$value—Is not a valid character.
- piece flag—Embedded spaces are not permitted.
- 3Spencer—Names cannot start with a number.
- int—This is a reserved word.

int cannot be used as a variable name because its use has a special meaning to the Objective-C compiler. This use is known as a reserved name or reserved word. In general, any name that has special significance to the Objective-C compiler cannot be used as a variable name.

Always remember that uppercase and lowercase letters are distinct in Objective-C. Therefore, the variable names sum, Sum, and SUM each refer to a different variable. As noted, when naming a class, start it with a capital letter. Instance variables, objects, and method names, however, typically begin with lowercase letters. To aid readability, capital letters are used inside names to indicate the start of a new word, as in the following examples:

- AddressBook—This could be a class name.
- currentEntry—This could be an object.
- addNewEntry—This could be a method name.

When deciding on a name, keep one recommendation in mind: Don't be lazy. Pick names that reflect the intended use of the variable or object. The reasons are obvious. Just as with the comment statement, meaningful names can dramatically increase the readability of a program and will pay off in the debug and documentation phases. In fact, the documentation task will probably be much easier because the program will be more self-explanatory.

Here, again, is the @interface section from Program 3.2: Click here to view code image

```objectivec
//---- @interface section ----

@interface Fraction: NSObject

- (void) print;
- (void) setNumerator: (int) n;
- (void) setDenominator: (int) d;

@end
```

The name of the new class is Fraction, and its parent class is NSObject. (We talk in greater detail about parent classes in Chapter 8, “Inheritance.”) The NSObject class is defined in the file NSObject.h, which is automatically included in your program whenever you import Foundation.h.

## Class and Instance Methods

You have to define methods to work with your Fractions. You need to be able to set the value of a fraction to a particular value. Because you won’t have direct access to the internal representation of a fraction (in other words, direct access to its instance variables), you must write methods to set the numerator and denominator. You’ll also write a method called print that will display the value of a fraction. Here’s what the declaration for the print method looks like in the interface file:

```objectivec
- (void) print;
```

The leading minus sign (-) tells the Objective-C compiler that the method is an instance method. The only other option is a plus sign (+), which indicates a class method. A class method is one that performs some operation on the class itself, such as creating a new instance of the class.

An instance method performs some operation on a particular instance of a class, such as setting its value, retrieving its value, displaying its value, and so on. Referring to the car example, after you have manufactured the car, you might need to fill it with gas. The operation of filling it with gas is performed on a particular car, so it is analogous to an instance method.

## Return Values

When you declare a new method, you have to tell the Objective-C compiler whether the method returns a value and, if it does, what type of value it returns. You do this by enclosing the return type in parentheses after the leading minus or plus sign. So this declaration specifies that the instance method called currentAge returns an integer value:

```objectivec
- (int) currentAge;
```

Similarly, this line declares a method that returns a double precision value. (You learn more about this data type in Chapter 4, “Data Types and Expressions.”)

Click here to view code image

```objectivec
- (double) retrieveDoubleValue;
```

A value is returned from a method using the Objective-C return statement, similar to the way in which we returned a value from main in previous program examples.

If the method returns no value, you indicate that using the type void, as in the following:

```objectivec
- (void) print;
```

This declares an instance method called print that returns no value. In such a case, you do not need to execute a return statement at the end of your method. Alternatively, you can execute a return without any specified value, as in the following:

```objectivec
return;
```

## Method Arguments

Two other methods are declared in the @interface section from Program 3.2:

Click here to view code image
