
## 142 Chapter 7 More on Classes

### Program 7.2 Interface File: Fraction.h

```objc
#import <Foundation/Foundation.h>

// Define the Fraction class
@interface Fraction : NSObject
{
    int numerator;
    int denominator;
}

@property int numerator, denominator;

- (void) print;
- (void) setTo: (int) n over: (int) d;
- (double) convertToNum;
@end
```

Next, add the definition for the new method to the implementation file.

### Program 7.2 Implementation File: Fraction.m

```objc
#import "Fraction.h"

@implementation Fraction
@synthesize numerator, denominator;

- (void) print
{
    NSLog(@"%i/%i", numerator, denominator);
}

- (double) convertToNum
{
    if (denominator != 0)
        return (double) numerator / denominator;
    else
        return 1.0;
}

- (void) setTo: (int) n over: (int) d
{
    numerator = n;
    denominator = d;
}

@end
```

The new setTo:over: method simply assigns its two integer arguments, n and d, to the corresponding instance variables for the fraction, numerator, and denominator. Here is a test program to try your new method.

### Program 7.2 Test File: FractionTest.m

```objc
#import "Fraction.h"

int main (int argc, char *argv[])
{
    Fraction *aFraction = [[Fraction alloc] init];
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    [aFraction setTo: 100 over: 200];
    [aFraction print];
    [aFraction setTo: 1 over: 3];
    [aFraction print];
    [aFraction release];
    [pool drain];
    return 0;
}
```

### Program 7.2 Output

```
100/200
1/3
```

## Methods Without Argument Names

When creating the name for a method, the argument names are actually optional. For example, you can declare a method like this:

```objc
- (int) set: (int) n: (int) d;
```

Note that, unlike in previous examples, no name is given for the second argument to the method here. This method is named set::, and the two colons mean the method takes two arguments, even though they're not all named.

To invoke the set:: method, you use the colons as argument delimiters, as shown here:

```objc
[aFraction set: 1 : 3];
```

## Operations on Fractions

Let's continue to work with the Fraction class. First, you'll write a method that will enable you to add one fraction to another. You'll name the method add:, and you'll have it take a fraction as an argument. Here's the declaration for the new method:

```objc
- (void) add: (Fraction *) f;
```

Note the declaration for the argument f:

```objc
(Fraction *) f
```

This says that the argument to the add: method is of type class Fraction. The asterisk is necessary, so that the following declaration is not correct:

```objc
(Fraction) f
```

You will be passing one fraction as an argument to your add: method, and you'll have the method add it to the receiver of the message; the following message expression adds the Fraction bFraction to the Fraction aFraction:

```objc
[aFraction add: bFraction];
```

Just as a quick math refresher, to add the fractions a/b and c/d, you perform the calculation as follows:

![](img/baa6a987bf81f56f303131b940ee64a8_154_0.png)

You put this code for the new method into the @implementation section:

```objc
// add a Fraction to the receiver
- (void) add: (Fraction *) f {
  // To add two fractions:
  // a/b + c/d = ((a*d) + (b*c)) / (b * d)
  numerator = numerator * f.denominator
  + denominator * f.numerator;
  denominator = denominator * f.denominator;
}
```

Don't forget that you can refer to the Fraction that is the receiver of the message by its fields: numerator and denominator. On the other hand, you can directly refer to the instance variables of the argument f that way. Instead, you have to obtain them by applying the dot operator to f (or by sending an appropriate message to f).

Let's assume that you added the previous declarations and definitions for your new add: method to your interface and implementation files. Program 7.3 is a sample test program and output.

### Program 7.3 Test File: FractionTest.m

```objc
#import "Fraction.h"

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    Fraction *aFraction = [[Fraction alloc] init];
    Fraction *bFraction = [[Fraction alloc] init];

    // Set two fractions to 1/4 and 1/2 and add them together
    [aFraction setTo: 1 over: 4];
    [bFraction setTo: 1 over: 2];

    // Print the results
    [aFraction print];
    NSLog(@"+");
    [bFraction print];
    NSLog(@" = ");
    [aFraction add: bFraction];
    [aFraction print];
    [aFraction release];
    [bFraction release];

    [pool drain];
    return 0;
}
```

### Program 7.3 Output

```
1/4
+
1/2
=
6/8
```

The test program is straightforward enough. Two Fractions, called aFraction and bFraction, are allocated and initialized. Then they are set to the values 1/4 and 1/2, respectively. Next, the Fraction bFraction is added to the Fraction aFraction; the result of the addition is then displayed. Note again that the add: method adds the argument to the object of the message, so the object gets modified. This is verified when you print the value of aFraction at the end of main. You had to print the value of aFraction before invoking the add: method to get its value displayed before the method changed it. Later in this chapter, you'll redefine the add: method so that add: does not affect the value of its argument.

## Local Variables

You might have noticed that the result of adding 1/4 to 1/2 was displayed as 6/8, not as 3/4, which you might have preferred (or even expected). That's because your addition routine just does the math and no more—it doesn't worry about reducing your result. So to continue our exercise of adding new methods to work with fractions, let's make a new reduce method to reduce a fraction to its simplest terms.

Reaching back to your high school math again, you can reduce a fraction by finding the largest number that evenly divides both the numerator and the denominator of your fraction and then dividing them by that number. Technically, you want to find the greatest common divisor (gcd) of the numerator and denominator. You already know how to do that from Program 5.7. You might want to refer to that program example just to refresh your memory.

With the algorithm in hand, you can now write your new reduce method:

```objc
- (void) reduce
{
    int u = numerator;
    int v = denominator;
    int temp;

    while ( v != 0 ) {
        temp = u % v;
        u = v;
        v = temp;
    }

    numerator /= u;
    denominator /= u;
}
```

Notice something new about this reduce method: It declares three integer variables called u, v, and temp. These variables are local variables, meaning that their values exist only during execution of the reduce method and that they can be accessed only from within the method in which they are defined. In that sense, they are similar to the variables you have been declaring inside your main routine; those variables were also local to main and could be accessed directly only from within the main routine. None of the methods you developed could directly access those variables defined in main.

Local variables have no default initial value, so you must set them to some value before using them. The three local variables in the reduce method are set to values before they are used, so that's not a problem here. And unlike your instance variables (which retain their values through method calls), these local variables have no memory. Therefore, after the method returns, the values of these variables disappear. Each time a method is called, each local variable defined in that method is initialized to the value specified (if any) with the variable's declaration.

## Method Arguments

The names you use to refer to a method's arguments are also local variables. When the method is executed, whatever arguments are passed to the method are copied into these variables. Because the method is dealing with a copy of the arguments, it cannot change the original values passed to the method. This is an important concept. Suppose you had a method called calculate:, defined as follows:

```objc
- (void) calculate: (double) x
{
    x *= 2;
    ...
}
```

Also suppose that you used the following message expression to invoke it:

```objc
[myData calculate: ptVal];
```

Whatever value was contained in the variable ptVal would be copied into the local variable x when the calculate method was executed. So changing the value of x inside calculate: would have no effect on the value of ptVal—only on the copy of its value stored inside x.

Incidentally, in the case of arguments that are objects, you can change the instance variables stored in that object. You'll learn more about that in the next chapter.

## The static Keyword

You can have a local variable retain its value through multiple invocations of a method by placing the keyword static in front of the variable's declaration. For example, the following declares the integer hitCount to be a static variable:

```objc
static int hitCount = 0;
```

Unlike other normal local variables, a static one does have an initial value of 0, so the initialization shown previously is redundant. Furthermore, they are initialized only once when program execution begins and retain their values through successive method calls.
