
The local static variable would be set to 0 only once when the program started and would retain its value through successive invocations of the showPage method.

Note the difference between making pageCount a local static variable and making it an instance variable. In the former case, pageCount could count the number of pages printed by all objects invoked the showPage method. In the latter case, the variable would count the number of pages printed by each individual object because each object would have its own copy of pageCount.

Remember that static or local variables can be accessed only from within the method in which they’re defined. So even the static pageCount variable can be accessed only from within showPage. You can move the declaration of the variable outside any method declaration (typically near the beginning of your implementation file) to make it accessible to any methods, like so:

```
#import "Printer.h"
static int pageCount;

@implementation Printer
...
@end
```

Now any instance or class method contained in the file can access the pageCount variable. Chapter 10, “More on Variables and Data Types,” covers this topic of variable scope in greater detail.

Returning to fractions, you can incorporate the code for the reduce method into your Fraction.m implementation file. Don’t forget to declare the reduce method in your Fraction.h interface file as well. With that done, you can test your new method in Program 7.4. Here, we show all three files: the interface file, the implementation file, and the test program file.

## Program 7.4 Interface File: Fraction.h

Click here to view code image

```
#import <Foundation/Foundation.h>
// Define the Fraction class

@interface Fraction : NSObject

@property int numerator, denominator;

-(void) print;
-(void) setTo: (int) n over: (int) d;
-(double) convertToNum;
-(void) add: (Fraction *) f;
-(void) reduce;
@end
```

## Program 7.4 Implementation File: Fraction.m

Click here to view code image

```
#import "Fraction.h"

@implementation Fraction

@synthesize numerator, denominator;

- (void) print
{
    NSLog (@"%i/%i", numerator, denominator);
}

- (double) convertToNum
{
    if (denominator != 0)
        return (double) numerator / denominator;
    else
        return NAN;
}

- (void) setTo: (int) n over: (int) d
{
    numerator = n;
    denominator = d;
}

// add a Fraction to the receiver
- (void) add: (Fraction *) f
{
    // To add two fractions:
    // a/b + c/d = ((a*d) + (b*c)) / (b * d)
    
    numerator = numerator * f.denominator + denominator * f.numerator;
    denominator = denominator * f.denominator;
}

- (void) reduce
{
    int u = numerator;
    int v = denominator;
    int temp;
    
    while (v != 0) {
        temp = u % v;
        u = v;
        v = temp;
    }
    
    numerator /= u;
    denominator /= u;
}

@end
```

## Program 7.4 Test File: main.m

Click here to view code image

```
#import "Fraction.h"

int main(int argc, char * argv[])
{
    @autoreleasepool {
        Fraction *aFraction = [[Fraction alloc] init];
        Fraction *bFraction = [[Fraction alloc] init];

        [aFraction setTo: 1 over: 4]; // set 1st fraction to 1/4
        [bFraction setTo: 1 over: 2]; // set 2nd fraction to 1/2

        [aFraction print];
        NSLog (@"++");
        [bFraction print];
        NSLog (@"=");

        [aFraction add: bFraction];

        // reduce the result of the addition and print the result
        [aFraction reduce];
        [aFraction print];
    }

    return 0;
}
```

## Program 7.4 Output

```
1/4
+
1/2
=
3/4
```

That's better!

## The self Keyword

In Program 7.4, we decided to reduce the fraction outside of the add: method. We could have done it inside add: as well; the decision was completely arbitrary. However, how would we go about identifying the fraction to be reduced? What fraction do we want to reduce anyway? We want to reduce the same fraction that we sent the add: message to.

We know how to identify instance variables inside a method directly by name, but we don't know how to directly identify the receiver of the message. Luckily, there is a way to do that.

You can use the keyword self to refer to the object that is the receiver of the current message. If you inside your add: method you wrote

```
[self reduce];
```

the reduce method would be applied to the Fraction object that was the receiver of the add: message, which is what you want. You will see throughout this book how useful the self keyword can be, and it's used all the time in iOS programming. For now, you use it in your add: method. Here's what the modified method looks like:

Click here to view code image

```
- (void) add: (Fraction *) f
{
    // To add two fractions:
    // a/b + c/d = ((a*d) + (b*c)) / (b * d)

    numerator = numerator * f.denominator + denominator * f.numerator;
    denominator = denominator * f.denominator;
    [self reduce];
}
```

After the addition is performed, the fraction is reduced. The `reduce` message gets sent to the receiver of the `add:` message. So, if your test program contains this line of code

```
[aFraction add: bFraction];
```

then `self` refers to `aFraction` when the `add:` method executes, and so that is the fraction that will be reduced.

## Allocating and Returning Objects from Methods

We noted that the `add:` method changes the value of the object that is receiving the message. Let's create a new version of `add:` that instead makes a new fraction to store the result of the addition. In this case, we need to return the new `Fraction` to the message sender. Here is the definition for the new `add:` method:

Click here to view code image

```
- (Fraction *) add: (Fraction *) f
{
    // To add two fractions:
    // a/b + c/d = ((a*d) + (b*c)) / (b * d)

    // result will store the result of the addition
    Fraction *result = [[Fraction alloc] init];

    result.numerator = numerator * f.denominator +
                       denominator * f.numerator;
    result.denominator = denominator * f.denominator;

    [result reduce];

    return result;
}
```

The first line of your method definition is this:

Click here to view code image

```
- (Fraction *) add: (Fraction *) f
```

It says that your `add:` method will return a `Fraction` object and that it will take one as its argument as well. The argument will be added to the receiver of the message, which is also a `Fraction`. Note that you need to change your interface section to reflect the fact that the `add:` method now returns a `Fraction` object.

The method allocates and initializes a new `Fraction` object called `result` to store the result of the addition.

The method performs the addition as before, assigning the resulting numerator and denominator to your newly allocated Fraction object result. After reducing the result, you return its value to the sender of the message with the return statement. Note that this time we don’t want to reduce the receiver, because we’re not changing it. Instead we want to reduce result, which is why the message is sent to that object this time around.

## Program 7.5 Test File: main.m

Click here to view code image

```
#import "Fraction.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Fraction *aFraction = [[Fraction alloc] init];
        Fraction *bFraction = [[Fraction alloc] init];

        Fraction *resultFraction;

        [aFraction setTo: 1 over: 4]; // set 1st fraction to 1/4
        [bFraction setTo: 1 over: 2]; // set 2nd fraction to 1/2

        [aFraction print];
        NSLog (@" + ");
        [bFraction print];
        NSLog (@" = ");

        resultFraction = [aFraction add: bFraction];
        [resultFraction print];
    }

    return 0;
}
```

## Program 7.5 Output

```
1/4
+
1/2
=
3/4
3/4
```

Some explanation is in order here. First, you define two Fractions (aFraction and bFraction) and set their values to 1/4 and 1/2, respectively. You also define a Fraction called resultFraction. This variable stores the result of your addition operation that follows.

The following line of code sends the add: message to aFraction, passing along the Fraction bFraction as its argument:
