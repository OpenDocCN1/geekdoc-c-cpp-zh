
If you define your `Square` this way, it becomes responsible for allocating the memory for the rectangle it contains. For example, without overriding methods, the statement

![](img/5c938370611bc26a999128688b854a97_233_0.png)

```
Square *mySquare = [[Square alloc] init];
```

allocates a new `Square` object but does not allocate a `Rectangle` object stored in its instance variable, `rect`.

A solution is to override `init` or add a new method such as `initWithSide:` to do the allocation. That method can allocate the `Rectangle rect` and set its side appropriately.

When defining your methods in your `Square` class, you can still take advantage of the `Rectangle`'s methods. For example, here's how you could implement the `area` method:

```
- (int) area
{
    return [rect area];
}
```

Implementing the remaining methods is left as an exercise for you (see Exercise 5, which follows).

## Exercises

- 1. Extend the `MathOps` category from Program 11.1 to also include an `invert` method, which returns a `Fraction` that is an inversion of the receiver.

- 2. Add a category to the `Fraction` class called `Comparison`. In this category, add two methods according to these declarations:

![](img/5c938370611bc26a999128688b854a97_233_1.png)

```
- (BOOL) isEqualTo: (Fraction *) f;
- (int) compare: (Fraction *) f;
```

The first method should return YES if the two fractions are identical and should return NO otherwise. Be careful about comparing fractions. (For example, comparing 3/4 to 6/8 should return YES.)

The second method should return -1 if the receiver compares less than the fraction represented by the argument, return 0 if the two are equal, and return 1 if the receiver is greater than the argument.

- 3. Extend the `Fraction` class by adding methods that conform to the informal protocol `NSComparisonMethods`, as listed earlier in this chapter. Implement the first six methods from that protocol (`isEqualTo:`, `isLessThanOrEqualTo:`, `isLessThan:`, `isGreaterThanOrEqualTo:`, `isGreaterThan:`, `isNotEqualTo:`) and test them.

- 4. The functions `sin()`, `cos()`, and `tan()` are part of the C Standard Library (as `scanf()` is). These functions are declared in the system header file `math.h`, which is automatically imported into your program when you import `Foundation.h`.

You can use these functions to calculate the sine, cosine, or tangent, respectively, of their `double` argument, which is expressed in radians. The result is also returned as a double precision floating-point value. So, you can use this line to calculate the sine of `d`, with the angle `d` expressed in radians:

```
result = sin(d);
```

Add a category called Trig to the Calculator class defined in Chapter 6, “Making Decisions.” Add methods to this category to calculate the sine, cosine, and tangent based on these declarations:

- `- (double) sin;`
- `- (double) cos;`
- `- (double) tan;`

- 5. Given the discussion on composite objects from this chapter and the following interface and implementation sections

Click here to view code image:

```
@interface Square: NSObject
-(instancetype) initWithSide: (int) s;
-(void) setSide: (int) s;
-(int) side;
-(int) area;
-(int) perimeter;
@end
```

```
#import "Rectangle.h"
@implementation Square
{
    Rectangle *rect;
}
// Insert Square methods here
...
@end
```

complete the implementation section for a Square and a test program to check its methods.

Note: Make sure you remember to override init, as well, because initWithSide: will be your designated initializer.

## 12. The Preprocessor

The preprocessor provides the tools that enable you to develop programs that are easier to develop, read, modify, and port to different systems. You can also use the preprocessor to literally customize the Objective-C language to suit a particular programming application or your own programming style.

The preprocessor is a part of the Objective-C compilation process that recognizes special statements that can be interspersed throughout a program. As its name implies, the preprocessor actually processes these statements before analysis of the Objective-C program itself takes place. Preprocessor statements are identified by the presence of a pound sign (#), which must be the first nonspace character on the line. As you will see, preprocessor statements have a syntax that differs slightly from that of normal Objective-C statements. We begin by examining the #define statement.

### The #define Statement

One of the primary uses of the #define statement is to assign symbolic names to program constants. The preprocessor statement

```
#define TRUE 1
```

defines the name TRUE and makes it equivalent to the value 1. The name TRUE can subsequently be used anywhere in the program where the constant 1 could be used. Whenever this name appears, the preprocessor automatically substitutes its defined value of 1 into the program. For example, you might have the following Objective-C statement that uses the defined name TRUE:

```
gameOver = TRUE;
```

This statement assigns the value of TRUE to gameOver. You don't need to concern yourself with the actual value you defined for TRUE, but because you do know that you defined it to be 1, the preceding statement would have the effect of assigning 1 to gameOver. The preprocessor statement

```
#define FALSE 0
```

defines the name FALSE and makes its subsequent use in the program equivalent to specifying the value 0. Therefore, the statement

```
gameOver = FALSE;
```

assigns the value of FALSE to gameOver, and the statement

```
if ( gameOver == FALSE )
...
```

compares the value of gameOver against the defined value of FALSE.

A defined name is not a variable. Therefore, you cannot assign a value to it unless the result of substituting the defined value is a variable. Whenever a defined name is used in a program, the preprocessor automatically substitutes into the program whatever appears to the right of the defined name in the #define statement. It's analogous to doing a search and replace with a text editor; in this case, the preprocessor replaces all occurrences of the defined name with its associated text.

Notice that the #define statement has a special syntax: No equals sign is used to assign the value 1 to TRUE. Furthermore, a semicolon does _not_ appear at the end of the statement. Soon you will understand why this special syntax exists.

#define statements are often placed toward the beginning of the program, after #import or #include statements. This is not required; they can appear anywhere in the program. However, a name must be defined before it is referenced by the program. Defined names do not behave like variables: There is no such thing as a local define. After a name has been defined, it can subsequently be used _anywhere_ in the program. Most programmers place their defines inside header files so they can be used by more than one source file.

As another example of the use of a defined name, suppose you wanted to write two methods to find the area and circumference of a Circle object. Because both of these methods need to use the constant π, which is not a particularly easy constant to remember, it might make sense to define the value of this constant once at the start of the program and then use this value where necessary in each method.

So, you could include the following in your program:

```
#define PI 3.141592654
```

Then you could use it in your two Circle methods (this assumes that the Circle class has an instance variable called radius) like this:

Click here to view code image

```
- (double) area
{
    return PI * radius * radius;
}

- (double) circumference
{
    return 2.0 * PI * radius;
}
```

(Note that we acknowledge that there is already a predefined symbol called M_PI that you can use whenever you need the value of π.) Assigning a constant to a symbolic name frees you from having to remember the particular constant value every time you want to use it in a program. Furthermore, if you ever need to change the value of the constant (if perhaps you found out that you were using the wrong value, for example), you would have to change the value in only one place in the program: in the #define statement. Without this approach, you would have to search throughout the program and explicitly change the value of the constant whenever it was used.

You might have realized that all the defines shown so far (TRUE, FALSE, and PI) have been written in capital letters. This is done to visually distinguish a defined value from a variable. Some programmers adopt the convention that all defined names be capitalized, so that determining when a name represents a variable or an object, a class name, or a defined name is easy. Another common convention is to prefix the define with the letter k. In that case, the following characters of the name are not capitalized. kMaxValues and kSignificantDigits are examples of two defined names that adhere to this convention.

Using a defined name for a constant value helps make programs more readily extendable. For example, when you learn how to work with arrays, instead of hard-coding in the size of the array you want to allocate, you can define a value as follows:
