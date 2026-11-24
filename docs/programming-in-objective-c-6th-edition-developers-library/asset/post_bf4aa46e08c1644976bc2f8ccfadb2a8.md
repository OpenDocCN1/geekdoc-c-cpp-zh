
statement
} ...

Execution proceeds as normal with each _statement_ in the @try block. However, if one of the statements in the block throws an exception, execution is not terminated but instead goes immediately to the @catch block, where it continues. Inside that block, you can handle the exception. One plausible sequence of actions here would be to log an error message, clean up, and terminate execution.

Program 9.5 illustrates exception handling. It is followed by the program’s output.

## Program 9.5 Exception Handling

Click here to view code image

```
#import <Foundation/Foundation.h>
int main (int argc, char * argv []) {
    @autoreleasepool {
        NSArray *myArray = [NSArray array];
        @try {
            [myArray objectAtIndex: 2];
        }
        @catch (NSException *exception) {
            NSLog (@"Caught %@%@", exception.name, exception.reason);
        }
        NSLog (@"Execution continues");
    }
    return 0;
}
```

## Program 9.5 Output

Click here to view code image

```
Caught NSRangeException*** -[__NSArrayI objectAtIndex:]: index 2 beyond bounds for empty array
Execution continues
```

Program 9.5 sets up an array, which you’ll learn how to do in Chapter 15, “Numbers, Strings, and Collections.” It then tries to reference a nonexistent element from the array using the NSArray class’s objectAtIndex: method. This causes an exception to occur.

When the exception occurs, the @catch block gets executed. An NSException object that contains information about the exception gets passed as the argument into this block. As you can see, the name method retrieves the name of the exception, and the reason method gives the reason (which the runtime system also previously printed automatically).

After the last statement in the @catch block is executed (we have only one here), the program continues execution with the statement immediately following the block. In this case, we execute an NSLog call to verify that execution has continued and has not been terminated.

This is a simple example to illustrate how to catch exceptions in a program. An @finally block can be used to include code to execute whether or not a statement in an @try block throws an exception.

An @throw directive enables you to throw your own exception. You can use it to throw a specific exception, or inside an @catch block to throw the same exception that took you into the block like this:

```
@throw;
```

You might want to do this after handling an exception yourself (perhaps after performing cleanup work, for example). You can then let the system handle the rest of the work for you.

You can have multiple @catch blocks that are sequenced to catch and handle different types of exceptions.

In general, you don't want exceptions to occur while your program is running. So it's considered better programming practice to test for errors before they occur rather than to catch them after they occur. It's also better to test for an error in a method and return some value as an error indicator than to throw an exception. It is strongly recommended that if you catch an exception you only do so with the intention of cleaning up and terminating your application. Why? Because Apple does not guarantee that your application will be in a well-defined state for continuing program execution once an exception is thrown.

## Exercises

- 1. What will happen if you insert the message expression

```
[compResult reduce];
```

into Program 9.1 after the addition is performed? Try it and see.

- 2. Can the id variable dataValue, as defined in Program 9.2, be assigned a Rectangle object as you defined it in Chapter 8? That is, is the statement

Click here to view code image

```
dataValue = [[Rectangle alloc] init];
```

valid? Why or why not?

- 3. Add a print method to your XYPoint class defined in Chapter 8. Have it display the point in the format (x, y). Then modify Program 9.2 to incorporate an XYPoint object. Have the modified program create an XYPoint object, set its value, assign it to the id variable dataValue, and then display its value.

- 4. Based on the discussions about argument and return types in this chapter, modify both add: methods in the Fraction and Complex classes to take and return id objects. Then write a program that incorporates the following code sequence:

Click here to view code image

```
result = [dataValue1 add: dataValue2];
[result print];
```

Here, result, dataValue1, and dataValue2 are id objects. Make sure that you set dataValue1 and dataValue2 appropriately in your program.

## Note

You'll have to change the name of the methods to something other than add:. That's because the system's NSObjectController class also has an add: method. As noted in this chapter in the “Argument and Return Types with Dynamic Typing” section, if multiple methods of the same name exist in different classes and the type of the receiver isn't known at compile time, the compiler performs a consistency check to make sure the arguments and return types are consistent among the similarly named methods.

- 5. Given the Fraction and Complex class definitions you have been using in this text and the following definitions

Click here to view code image

```
Fraction *fraction = [[Fraction alloc] init];
Complex *complex = [[Complex alloc] init];
id      number = [[Complex alloc] init];
```

determine the return value from the following message expressions. Then type them into a program to verify the results.

Click here to view code image

```
[fraction isMemberOfClass: [Complex class]];
[complex isMemberOfClass: [NSObject class]];
[complex isKindOfClass: [NSObject class]];
[fraction isKindOfClass: [Fraction class]];
[fraction respondsToSelector: @selector (print)];
[complex respondsToSelector: @selector (print)];
[Fraction instancesRespondToSelector: @selector (print)];
[number respondsToSelector: @selector (print)];
[number isKindOfClass: [Complex class]];
[[number class] respondsToSelector: @selector (alloc)];
```

## 10. More on Variables and Data Types

This chapter covers variable scope, initialization methods for objects, and data types in more detail.

The initialization of an object deserves some special attention, which we give here.

We talked briefly about the scope of instance variables as well as static and local variables in Chapter 7, “More on Classes.” We talk more about static variables here and introduce the concept of global and external ones. In addition, you can give certain directives to the Objective-C compiler, to more precisely control the scope of your instance variables. We cover these directives in this chapter as well.

An enumerated data type enables you to define the name for a data type to be used only to store a specified list of values. The Objective-C language’s typedef statement lets you assign your own name to a built-in or derived data type. Finally, we describe in more detail the precise steps the Objective-C compiler follows when converting data types in the evaluation of expressions.

### Initializing Objects

You’ve seen the pattern before: You allocate a new instance of an object and then initialize it, using a familiar sequence like this:

Click here to view code image

```
Fraction *myFract = [[Fraction alloc] init];
```

We didn’t write our own init method here; we use the one we inherited from the parent class, which is NSObject.

After these two methods are invoked, you typically assign some values to the new object, like this:

```
[myFract setTo: 1 over: 3];
```

The process of initializing an object followed by setting it to some initial values is often combined into a single method. For example, you can define an initWith:over: method that initializes a fraction and sets its numerator and denominator to the two supplied arguments.

A class that contains many methods and instance variables in it commonly has several initialization methods as well. For example, the Foundation framework’s NSArray class contains the following six additional initialization methods:

- - initWithArray:
- - initWithArray:copyItems:
- - initWithContentsOfFile:
- - initWithContentsOfURL:
- - initWithObjects:
- - initWithObjects:count:

An array might be allocated and then initialized with a sequence like this:

Click here to view code image

```
myArray = [[NSArray alloc] initWithArray: myOtherArray];
```

It’s common practice for all the initializers in a class to begin with init... As you can see, the NSArray’s initializers follow that convention. You should adhere to the following two strategies
