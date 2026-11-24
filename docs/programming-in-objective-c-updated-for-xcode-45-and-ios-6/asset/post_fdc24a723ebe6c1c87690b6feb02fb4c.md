
to a long int. Whenever an unsigned integer is converted to an integer of a larger size, no sign extension occurs, as you would expect.

On some machines (such as on the Intel processors used in the current Macintosh line of computers) as well as on the ARM processors currently used in the iPhone and iTouch), characters are treated as signed quantities. This means that when a character is converted to an integer, sign extension occurs. As long as characters are used from the standard ASCII character set, this never poses a problem. However, if a character value is used that is not part of the standard character set, its sign can be extended when converted to an integer. For example, on a Mac, the character constant '\377' is converted to the value -1 because its value is negative when treated as a signed 8-bit quantity.

Recall that the Objective-C language permits character variables to be declared unsigned, thus avoiding this potential problem. That is, an unsigned char variable never has its sign extended when converted to an integer; its value is always greater than or equal to zero. For the typical 8-bit character, a signed character variable therefore has the range of values from -128 to +127, inclusive. An unsigned character variable can range in value from 0 to 255, inclusive.

If you want to force sign extension on your character variables, you can declare such variables to be of type signed char. This ensures that sign extension occurs when the character value is converted to an integer, even on machines that don't do so by default.

In Chapter 15, "Numbers, Strings, and Collections," you'll learn about dealing with multibyte Unicode characters. This is the preferred way to deal with strings that can contain characters from character sets containing millions of characters.

## Exercises

- 1. Using the Rectangle class from Chapter 8, "Inheritance," add an initializer method according to the following declaration: -(Rectangle *) initWithWidth: (int) w andHeight: (int) h;

- 2. Given that you label the method developed in exercise 1 the designated initializer for the rectangle class, and based on the Square and Rectangle class definitions from Chapter 8, add an initializer method to the Square according to the following declaration: -(Square *) initWithSide: (int) side;

- 3. Add a counter to the Fraction class's add method to count the number of times it is invoked. How can you retrieve the value of the counter?

- 4. Using typedef and enumerated data types, define a type called day with the possible values Sunday, Monday, Tuesday, Wednesday, Thursday, Friday, and Saturday.

- 5. Using typedef, define a type called FractionObj that enables you to write statements such as the following:

```
FractionObj f1 = [[Fraction alloc] init],
f2 = [[Fraction alloc] init];
```

- 6. Based on the following definitions float f = 1.00; short int i = 100; long int l = 500L; double d = 15.00; and the seven steps outlined in this chapter for the conversion of operands in expressions, determine the type and value of the following expressions:

```
float f = 1.00;
short int i = 100;
long int l = 500L;
double d = 15.00;
```

```
f + i
i / i
i + i * f
1 * i
f / 2
i / (d + f)
1 / (i * 2.0)
1 + i / (double) 1
```

- 7. Write a program to ascertain whether sign extension is performed on signed char variables on your machine.

## Categories and Protocols

In this chapter, you'll learn about how to add methods to a class in a modular fashion through the use of categories and how to create a standardized list of methods for others to implement.

### Categories

Sometimes you might be working with a class definition and want to add some new methods to it. For example, you might decide for your `Fraction` class that, in addition to the `add:` method for adding two fractions, you want to have methods to subtract, multiply, and divide two fractions.

As another example, say you are working on a large programming project and, as part of that project, your group is defining a new class that contains many different methods. You have been assigned the task of writing methods for the class that work with the file system. Other project members have been assigned methods responsible for creating and initializing instances of the class, performing operations on objects in the class, and drawing representations of objects from the class on the screen.

As a final example, suppose you've learned how to use a class from the library (for example, the Foundation framework's array class called `NSArray`) and realize that you wish the class had implemented one or more methods. Of course, you could write a new subclass of the `NSArray` class and implement the new methods, but perhaps an easier way exists.

A practical solution for all these situations is categories. A category provides an easy way for you to modularize the definition of a class into groups or categories of related methods. It also gives you an easy way to extend an existing class definition without even having access to the original source code for the class and without having to create a subclass. This is a powerful yet easy concept for you to learn.

Let's get back to the first case and show how to add a new category to the `Fraction` class to handle the four basic math operations. We first show you the original `Fraction` interface section:

```
#import <Foundation/Foundation.h>
```

## Chapter 11 Categories and Protocols

```
#import <stdio.h>

// Define the Fraction class

@interface Fraction : NSObject
@property int numerator, denominator;
-(void) setTo: (int) n over: (int) d;
-(Fraction *) add: (Fraction *) f;
-(void) reduce;
-(double) convertToNum;
-(void) print;
@end
```

Next, let's remove the add: method from this interface section and add it to a new category, along with the other three math operations you want to implement. Here's what the interface section would look like for your new MathOps category:

```
#import "Fraction.h"

@interface Fraction (MathOps)
-(Fraction *) add: (Fraction *) f;
-(Fraction *) mul: (Fraction *) f;
-(Fraction *) sub: (Fraction *) f;
-(Fraction *) div: (Fraction *) f;
@end
```

Realize that even though this is an interface section definition, it is an extension to an existing one. Therefore, you must include the original interface section so that the compiler knows about the Fraction class (unless you incorporate the new category directly into the original Fraction.h header file, which is an option).

After the #import, you see the following line:

```
@interface Fraction (MathOps)
```

This tells the compiler that you are defining a new category for the Fraction class and that its name is MathOps. The category name is enclosed in a pair of parentheses after the class name. Notice that you don't list the Fraction's parent class here; the compiler already knows it from Fraction.h. Also, you don't tell it about the instance variables, as you've done in all the previous interface sections you've defined. In fact, if you try to list the parent class or the instance variables, you'll get a syntax error from the compiler.

This interface section tells the compiler you are adding an extension to the class called Fraction under the category named MathOps. The MathOps category contains four instance methods: add:, mul:, sub:, and div:. Each method takes a fraction as its argument and returns one as well.

You can put the definitions for all your methods into a single implementation section. That is, you could define all the methods from the interface section in Fraction.h plus all the methods from the MathOps category in one implementations section. Alternatively, you could define your category's methods in a separate implementation section. In such a case, the implementation section for these methods must also identify the category to which the methods belong. As with the interface section, you do this by enclosing the category name inside parentheses after the class name, like this:

```
@implementation Fraction (MathOps)
// code for category methods
...
@end
```

In Program 11.1, the interface and implementation sections for the new MathOps category are grouped together, along with a test routine, into a single file.

### Program 11.1 MathOps Category and Test Program

```
#import "fraction.h"

@interface Fraction (MathOps)
-(Fraction *) add: (Fraction *) f;
-(Fraction *) sub: (Fraction *) f;
-(Fraction *) mul: (Fraction *) f;
-(Fraction *) div: (Fraction *) f;
@end

@implementation Fraction (MathOps)
-(Fraction *) add: (Fraction *) f
{
    // To add two fractions:
    // a/b + c/d = ((a*d) + (b*c)) / (b * d)

    Fraction *result = [[Fraction alloc] init];
    int resultNum, resultDenom;

    resultNum = numerator * f.denominator +
                denominator * f.numerator;
    resultDenom = denominator * f.denominator;

    [result setTo: resultNum over: resultDenom];
    [result reduce];

    return result;
}

-(Fraction *) sub: (Fraction *) f
{
