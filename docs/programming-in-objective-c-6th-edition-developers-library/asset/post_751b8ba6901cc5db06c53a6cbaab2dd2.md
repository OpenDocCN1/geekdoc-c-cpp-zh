
-(void) setNumerator: (int) n;
-(void) setDenominator: (int) d;
-(int) numerator;
-(int) denominator;

@end

//---- @implementation section ----

@implementation Fraction
{
int numerator;
int denominator;
}

-(void) print
{
NSLog (@"%i/%i", numerator, denominator);
}

-(void) setNumerator: (int) n
{
numerator = n;
}

-(void) setDenominator: (int) d
{
denominator = d;
}

-(int) numerator
{
return numerator;
}

-(int) denominator
{
return denominator;
}

@end

//---- program section ----

int main (int argc, char * argv[])
{
@autoreleasepool {
Fraction *myFraction = [[Fraction alloc] init];

// Set fraction to 1/3

[myFraction setNumerator: 1];
[myFraction setDenominator: 3];

// Display the fraction using our two new methods

NSLog (@"The value of myFraction is: %i/%i",
[myFraction numerator], [myFraction denominator]);
}

return 0;

### Program 3.4 Output

Click here to view code image

```
The value of myFraction is 1/3
```

This NSLog statement displays the results of sending two messages to myFraction: the first to retrieve the value of its numerator, and the second the value of its denominator:

Click here to view code image

```
NSLog(@"The value of myFraction is: %i/%i",
      [myFraction numerator], [myFraction denominator]);
```

So, in the first message call, the numerator message is sent to the Fraction object myFraction. In that method, the code returns the value of the numerator instance variable for that fraction. Remember, the context of a method while it is executing is the object that is the receiver of the message. So, when the numerator method accesses and returns the value of the numerator instance variable, it's myFraction's numerator that is accessed and returned. That returned integer value is then passed along to NSLog to be displayed.

For the second message call, the denominator method is called to access and return the value of myFraction's denominator, which is then passed to NSLog to be displayed.

Incidentally, methods that set the values of instance variables are often collectively referred to as setters, and methods used to retrieve the values of instance variables are called getters. For the Fraction class, setNumerator: and setDenominator: are the setters, and numerator and denominator are the getters. Collectively, setters and getters are also referred to as accessor methods.

Make sure that you understand the difference between setters and the getters. The setters don't return a value, because their purpose is to take an argument and to set the corresponding instance variable to the value of that argument. No value needs to be returned in that case. That's the purpose of a setter: to set the value of an instance variable, so setters typically do not return values. In contrast, the purpose of the getter is to "get" the value of an instance variable stored in an object and to send it back to the program. To do that, the getter must return the value of the instance variable using the return statement.

Again, the idea that you can't directly set or get the value of an instance variable from outside of the methods written for the class, but instead have to write setter and getter methods to do so is the principle of data encapsulation. So, you have to use methods to access this data that is normally hidden to the "outside world." This provides a centralized path to the instance variables and prevents some other code from indirectly changing these values, which would make your programs harder to follow, debug, and modify.

We should also point out that a method called new combines the actions of an alloc and init. So, this line could also be used to allocate and initialize a new Fraction:

Click here to view code image

```
Fraction *myFraction = [Fraction new];
```

It's generally better to use the two-step allocation and initialization approach so that you conceptually understand that two distinct events are occurring: You're first creating a new object and then you're initializing it.

## Summary

Now you know how to define your own class, create objects or instances of that class, and send messages to those objects. We return to the `Fraction` class in later chapters. You'll learn how to pass multiple arguments to your methods, how to divide your class definitions into separate files, and also how to use key concepts such as inheritance and dynamic binding. However, now it's time to learn more about data types and writing expressions in Objective-C. First, try the exercises that follow to test your understanding of the important points covered in this chapter.

## Exercises

- 1. Which of the following are invalid names? Why?

Click here to view code image

| Int | playNextSong | 6_05 |
| --- | --- | --- |
| _calloc | Xx | alphaBetaRoutine |
| clearScreen | 1312 | z |
| ReInitialize | _ | A$ |

- 2. Based on the example of the car in this chapter, think of an object you use every day. Identify a class for that object and write five actions you do with that object.

- 3. Given the list in exercise 2, use the following syntax to rewrite your list in this format:

```
[instance method];
```

- 4. Imagine that you own a boat and a motorcycle in addition to a car. List the actions you perform with each of these. Do you have any overlap between these actions?

- 5. Based on question 4, imagine that you have a class called `Vehicle` and an object called `myVehicle` that could be either `Car`, `Motorcycle`, or `Boat`. Suppose that you write the following:

```
[myVehicle prep];
[myVehicle getGas];
[myVehicle service];
```

Do you see any advantages of being able to apply an action to an object that could be from one of several classes?

- 6. In a procedural language such as C, you think about actions and then write code to perform the action on various objects. Referring to the car example, you might write a procedure in C to wash a vehicle and then inside that procedure write code to handle washing a car, washing a boat, washing a motorcycle, and so on. If you took that approach and then wanted to add a new vehicle type (see the previous exercise), do you see advantages or disadvantages to using this procedural approach over an object-oriented approach?

- 7. Define a class called XYPoint that will hold a Cartesian coordinate (x, y), where x and y are integers. Define methods to individually set the x and y coordinates of a point and retrieve their values. Write an Objective-C program to implement your new class and test it.

## 4. Data Types and Expressions

In this chapter, we take a look at the basic data types and describe some fundamental rules for forming arithmetic expressions in Objective-C.

### Data Types and Constants

You have already encountered the Objective-C basic data type `int`. As you will recall, a variable declared to be of type `int` can be used to contain integral values only—that is, values that do not contain decimal digits.

The Objective-C programming language provides three other basic data types: `float`, `double`, and `char`. A variable declared to be of type `float` can be used for storing floating-point numbers (values containing decimal digits). The `double` type is the same as type `float`, typically with roughly twice the range. The `char` data type can be used to store a single character, such as the letter `a`, the digit `6`, or a semicolon (more on this later).

In Objective-C, any literal number, single character, or character string is known as a _constant_. For example, the number `58` represents a constant integer value. The string `@"Programming in Objective-C is fun."` is an example of a constant character string object. The expression `@5` is an example of a constant numeric object, as you'll learn in Chapter 15, “Numbers, Strings, and Collections.”

### Type int

An integer constant consists of a sequence of one or more digits. A minus sign preceding the sequence indicates that the value is negative. The values `158`, `-10`, and `0` are all valid examples of integer constants. No embedded spaces are permitted between the digits, and commas can't be used. (So, the value `12,000` is not a valid integer constant and must be written as `12000`.)

Every value, whether it's a character, an integer, or a floating-point number, has a _range of values_ associated with it. This range has to do with the amount of storage allocated to store a particular type of data. In general, that amount is not defined in the language; it typically depends on the computer you're running on and is therefore called _implementation_ or _machine dependent_. For example, an integer variable might take 32 bits on your computer, or perhaps it might be stored in 64. If 64 bits were used, much larger numbers can be stored inside integer variables than if 32 bits were used instead.

### Type float

You can use a variable declared to be of type `float` to store values containing decimal digits. A floating-point constant is distinguished by the presence of a decimal point. The values `3.`, `125.8`, and `-0.0001` are all valid examples of floating-point constants. To display a floating-point value, the `NSLog` conversion characters `%f` or `%g` can be used.

Floating-point constants can also be expressed in so-called _scientific notation_. The value `1.7e4` is a floating-point value expressed in this notation that represents the value `1.7 x 104`.

As noted, the `double` type is the same as type `float`, only with roughly twice the range.
