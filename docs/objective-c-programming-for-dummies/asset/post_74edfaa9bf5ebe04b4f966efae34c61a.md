
## Replacing Numbers with Objects

As you discover more about object-oriented programming and the Cocoa frameworks, you’ll discover that virtually everything you’ll work with will be an object. Many of these objects are things you would expect to be objects, such as windows and controls and so on, but some of them may surprise you.

One striking example of this is NSNumber, which enables you to represent the built-in numerical data types as objects.

Although some of the reasons framework designers think it is important to use things like NSNumber objects are based upon technical computer science issues that are beyond the scope of this book, others are eminently practical. One practical reason is that an NSMutableArray object can only hold a list of other objects, and so to store in an array of integers you create an NSNumber for each one. You discover that later in this chapter when I introduce you to arrays, and in Chapter 15 when I explain about property lists and data storage.

Up until now, you have been using a variable of type double to represent a transaction — the amount in dollars you are converting into a foreign currency when you send the spendDollars: message:

```
double numberEuros = 100;
double numberPounds = 100;
```

In the spendDollars: method, you use the dollars argument, which is also a double:

```
- (void) spendDollars: (double) dollars {
    budget -= dollars;
    NSLog(@"Converting %.2f US dollars into foreign currency leaves %.2f", dollars, budget);
}
```

To start with, I show you how you could use an NSNumber object rather than a double as an argument in the spendDollars: method. As I said, NSNumber objects enable you to create objects out of the basic number types you work with in Chapter 4 — int, long, float, double, and so on.

I do this only for the spendDollars: message and its arguments. This is actually only an intermediate step in evolving this program to one that uses the full-blown transaction objects discussed in Chapter 11.

![](img/c8314d682c4965b9dbd970a67d5e0ed1_197_0.png)

You start by creating an NSNumber object.

In Chapter 5, you create the Budget object by sending it a new message like so:

```
Budget *europeBudget = [Budget new];
```

As I said earlier, the new message actually does two things. First, it allocates memory for your object, and then it calls the default init method, which initializes everything to 0. Although that works for your Budget object, it won’t work for the NSNumber object because you want to initialize the NSNumber object with a value.

To create an NSNumber object from a value, all you have to do is create code like this:

```
NSNumber *europeDollarTransaction = @100.00;
```

The @ is a signal to the Objective-C compiler to do all the work needed to create an NSNumber object and initialize it with a double value of 100.00.

Versions of Xcode prior to version 4.4 required you to write code that involved sending messages to NSNumber objects. You may still see examples of the following in older code:

```
NSNumber *europeDollarTransaction = [[NSNumber alloc] initWithDouble:100.00];
```

You can create NSNumber objects from all the primitive data types supported by Objective-C, as I show you in Chapter 4. For instance, you can create NSNumber objects as follows:

```
NSNumber *anInt = @65;
NSNumber *aChar = @'A';
NSNumber *aBOOL = @YES;
```

In addition to creating an NSNumber by using a known initial value, you can also create one from a variable whose value isn’t known until your program is running. For instance, if a user provides a set of values — such as the amounts from all their purchases during their European vacation — and you want to create each one as a separate NSNumber, you could create a function to do that task as follows:

```
NSNumber* createNSNumberFromDouble( double aDouble )
{
    NSNumber* aNumber = @(aDouble);
    return (aNumber);
}
```

![](img/c8314d682c4965b9dbd970a67d5e0ed1_198_0.png)

Although you create an NSNumber object by initializing it with a certain type, part of the power of NSNumber is that the type it is initialized with does not limit it. For example, to get the numeric value as a double (which you’ll need to use in the spendDollars: method), you can send the NSNumber object the message

```
[dollars doubleValue]
```

But NSNumber can also return its value converted into almost any of the built-in types such as char, int, BOOL, or even an NSString (to refresh your memory, this is what you have been using in the NSLog statements to display something on the Debugger Console).

You could also have created an NSNumber by using something called a factory method:

```
NSNumber *euroDollarTransaction = [NSNumber numberWithDouble:100.00];
```

This enables you to skip the new and init messages and let the class do it for you.

![](img/c8314d682c4965b9dbd970a67d5e0ed1_199_0.png)

## Revisiting the documentation

I can’t possibly go through all the possibilities of every class with you, and that is why in Chapter 2 I show you how to access the documentation. Until now, you haven’t used the documentation all that much because what you were doing didn’t involve the Cocoa classes that you find in the documentation. But all that has changed, and now is a good time to review how to access the documentation for the various classes that you will use.

In Figure 7-1, I typed NSNumber into the Search field of the Organizer - Documentation window.

This brings up the NSNumber Class Reference in the Organizer - Documentation window. I clicked the rightmost button on the Documentation navigator bar to display a number of methods to create NSNumbers from quite a few types of inputs. You can see the hierarchical menu leading to the NSNumber method names in Figure 7-2.

For example:

```
initWithChar: (char) value;
initWithInt: (int) value;
initWithFloat: (float) value;
initWithBool: (BOOL) value;
```

![](img/c8314d682c4965b9dbd970a67d5e0ed1_200_0.png)

Figure 7-1: Accessing documentation.

![](img/c8314d682c4965b9dbd970a67d5e0ed1_200_1.png)

Figure 7-2: NSNumber methods.

As you become more comfortable with coding in Objective-C and using the framework objects, you’ll find yourself exploring the APIs just to see what else a class can do.

## Using an NSNumber as an argument

Although I’m not going to have you do any coding, I go through how you could use an NSNumber object rather than a double as an argument in the spendDollars: method, because it does illustrate some important things about using an NSNumber object. To replace the double with an NSNumber, you do the following:

- 1. Modify the spendDollars: method in the Budget class to take an NSNumber object as an argument rather than a double as it does currently.
- 2. Modify main to create NSNumber objects and send the new and improved spendDollars: message (the one that has an NSNumber as the argument) to the Budget objects.

## Modifying Budget

To modify the Budget class, you need to do a couple of things.

First, you must replace the method declaration in the header with a new one that takes an NSNumber as an argument:

```
//- (void) spendDollars: (double) dollars;
//- (void) spendDollars: (double) dollars;
//- (void) spendDollars: (NSNumber*) dollars;
```

Of course, you also have to change the method implementation:

```
//(void) spendDollars: (double) dollars _
// budget -= dollars;
// NSLog(@"Converting %.2f US dollars into foreign currency leaves %.2f", dollars, budget );
//}
- (void) spendDollars: (NSNumber*) dollars {
    budget -= [dollars doubleValue];
    NSLog(@"Converting %.2f US dollars into foreign currency leaves %.2f",
            [dollars doubleValue], budget);
}
```

You deleted the previous implementation of spendDollars: and replaced it with one that has an NSNumber as an argument. But now, instead of simply subtracting the dollars amount from budget as you did previously

```
budget -= dollars;
```

you send the doubleValue message to the NSNumber object to get its value as a double:

```
budget -= [dollars doubleValue];
```

You also changed the NSLog statement in the same way, sending the message doubleValue, to the NSNumber object to get the value as a double returned:

```
NSLog(@"Converting %.2f US dollars into foreign currency leaves %.2f", [dollars doubleValue], budget);
```

As you work through the example, think about why you are deleting some code and what the code you are adding does.

![](img/c8314d682c4965b9dbd970a67d5e0ed1_202_0.png)

## Modifying main

To implement the new spendDollars: method, you need to make some changes to main. You start by deleting the variable numberDollarsInEuroland you were using to represent the dollar transactions. You replace it with an NSNumber object, which you created by using alloc and init and initialized with the same amounts that you used to initialize the variables you just deleted:

```
//double numberDollarsInEuroland = 100;
NSNumber *europeDollarTransaction = @100.00;
```

You then delete the old spendDollars: message and replace it with the new one that uses the NSNumber argument:

```
//[europeBudget spendDollars:numberDollarsInEuroland];
[europeBudget spendDollars:europeDollarTransaction];
```

## Taking Advantage of Array Objects

Although using a number as an object is an interesting exercise in using objects (that is, replacing a double with an NSNumber), it doesn't really buy you anything. But it turns out that a similar use exists for an NSNumber object that can help you as you develop your program.
