
Finally, Line 14 stores the new `NSString` in `greetingText`.

The order of Lines 12 and 13 is important. Releasing `greetingText` before retaining `newText` could cause a crash if both variables refer to the same object. The `release` message might decrement the object's retain count to zero and cause it to be deallocated. The subsequent `retain` message would then be sent to an invalid receiver. You might think it unlikely that someone would invoke `setGreetingText:` twice in a row with the same argument, but you have no guarantees that it won't happen. It is best to code defensively.

## issueGreeting

`issueGreeting` is the method that delivers the greeting. It uses the Foundation function `NSLog` to print the greeting string. In Line 19, the second argument to `NSLog` is a message expression, not an object. When Line 19 is executed, the message expression is evaluated and the expression's return value is used as the argument corresponding to the `%@` specifier in the `NSLog` format string.

Where did `self` come from and what is it? `self` is a special variable that is automatically created for you by the compiler and the runtime system. It holds a pointer to the object that was the receiver when the method in which it appears was invoked. When Line 19 was executed, `self` points to the object that was used as a receiver when the method `issueGreeting` was invoked. Here, `self` is used as the receiver to retrieve the object's `greetingText`.

## dealloc

When an object's reference count drops to zero, the object's `dealloc` method is called before its bytes are returned to the heap. This gives the object a chance to perform any necessary clean up tasks. `dealloc` is declared in `Greeter`'s superclass, `NSObject`. The `Greeter` class _overrides_ the superclass implementation of `dealloc` by providing its own implementation. When a `dealloc` message is sent to an instance of the `Greeter` class, it is `Greeter`'s implementation that is executed.

`Greeter`'s clean-up consists of releasing the object held in `greetingText`. One of the rules of reference counting is that every time you send an object a `retain` message, you must eventually balance the retain with a `release` message. If a `Greeter` object didn't release the `NSString` held in `greetingText`, it might hang around after the `Greeter` object was gone. If there were no other references to the string, it would be a memory leak.

Line 25 is interesting. Unlike `self`, `super` is not an actual variable or pointer. When `super` is used as a receiver, it tells the runtime to execute the implementation of the message provided by the object's superclass. Here, `super dealloc` invokes `NSObject`'s implementation of `dealloc`. It is `NSObject`'s `dealloc` that actually returns an object's bytes to the heap.

If your class implements a `dealloc` method, you must always remember to invoke the superclass `dealloc` from within your class's implementation of `dealloc`. If you forget to do this, `NSObject`'s implementation of `dealloc` will never be called and the bytes allocated for the object will never be released. The message `super dealloc` should be the last line in a class's dealloc method. When it returns, the object has been deallocated and is no longer valid.

> Note Other than invoking `super dealloc` as described in the preceding paragraph, you should never invoke dealloc yourself. dealloc is automatically invoked when an object's retain count falls to zero.

## HelloObjectiveC.m

Now it's time to put the Greeter class to use. The code in the main routine creates an object of type Greeter, configures it, and then asks it to greet you. Close the editing window you used for working on Greeter.m, and double-click HelloObjectiveC.m in the project window. When the editing window opens, edit the file so that it looks like Listing 4.4.

## Listing 4.4 HelloObjectiveC.m (second version)

```
#import <Foundation/Foundation.h>
#import "Greeter.h"

int main (int argc, const char * argv[])
{
    NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];

    Greeter *myGreeter = [[Greeter alloc] init];

    [myGreeter setGreetingText: @"Hello Objective-C!"];
    [myGreeter issueGreeting];
    [myGreeter release];

    [pool drain];
    return 0;
}
```

Line 2 imports the header file for the Greeter class. Because this file creates an instance of Greeter, it must import Greeter's header file.

Line 8 allocates an instance of the Greeter class, initializes the instance, and stores the pointer to it in the local variable myGreeter. Look at the innermost message on the right side:

```
[Greeter alloc]
```

The receiver in this message expression is the class Greeter. Objective-C classes are themselves objects and can have methods, called class methods. The alloc method is a class method that allocates storage for an (uninitialized) instance of Greeter and returns a pointer to it. The uninitialized Greeter instance then becomes the receiver for the init message. Because you didn't override init to provide your own implementation, NSObject's implementation of init will be called. NSObject's init just returns a pointer to the initialized object.

Line 10 sets myGreeter's greeting text. The directive:

```
@"Hello Objective-C!"
```

tells the compiler to create a constant NSString object with the requested text. This becomes the argument for the setGreeting: message.

> Note
> The sharp-eyed reader may wonder what happens when the constant NSString object here encounters retain and release in the setGreeting: method. The answer is: nothing. They are no-ops for a constant string. So why bother? Because setGreeting: doesn't know anything about what type of NSString object will be passed in to it. If you use the Greeter class in a different program, it may be passed a normal allocated NSString object. If you want the class to behave properly, you shouldn't make assumptions about the type of input it will get.

Line 12 is the payoff. It causes myGreeter to actually issue the greeting by invoking Greeter's issueGreeting method.

Finally, line 13 releases the object held in myGreeter. Because you created the object (with alloc), you are responsible for releasing it when you are finished with it.

## Build and Run the Program

Bring up Xcode's console again (Run > Console, or Shift-⌘-R). Build the program and run it (Build > Build and Run, or ⌘-Return). You should see the greeting in the console window, as shown in Figure 4.7.

![](img/1c473c34992e5b9d1843b4f55f4a9a5d_121_0.png)

Figure 4.7 The results of running HelloObjectiveC (second version)

## Summary

This chapter has been a lot of words about a very small program. If you’ve followed along and worked through HelloObjectiveC using Xcode, you should now have the skills to build and run a non-GUI Objective-C program. You can put those skills to use doing the exercises in the remainder of the book.

This chapter concludes Part I of the book: a review of C and an introduction to Objective-C. The next section is a more detailed treatment of the Objective-C language. It begins with Chapter 5, which covers method names and declarations, message expressions, and how the Objective-C messaging system works.

## Exercises

- 1. Modify the helloObjectiveC program used as the example in this chapter:

  - Define a Greeting class with `NSString` instance variables to hold the text of the greeting and a description of the greeting. (A sample description might say something like "This is the everyday greeting." or "This is the VIP greeting.") Be sure to supply methods to set and retrieve both the text of the greeting and the description. Name the files for the interface and implementation sections of the `Greeting` class `Greeting.h` and `Greeting.m`. Even if you are not completely comfortable with Objective-C at this point, you should be able to define the `Greeting` class by analogy, looking at the `Greeter` class.

  - Modify the `Greeter` class to use a `Greeting` object instead of an `NSString` for its greeting. Store the `Greeting` object in an instance variable. To make this work, you have to place the following line of code at the top of the `Greeter.h` file:

    `@class Greeting;`

    You must also add the following line to the top of the `Greeter.m` file:

    `#import "Greeting.h"`

    These lines are necessary so that the compiler knows about the `Greeting` class while it is compiling the `Greeter` class (see Chapter 6, "Classes and Objects").

  - Modify `HelloObjectiveC.m` to allocate an instance of `Greeting` and pass it to the `Greeter` object.

  - Build and run your program to verify that it works correctly.

- 2. Extend your program from Exercise 1:

  - Modify the `Greeter` class so that it holds a second `Greeting` object. Name the new instance variable `vipGreeting`. Be sure to provide methods to set and get the new variable.

  - Modify `Greeter`’s `issueGreeting` method so that it takes an integer argument:

    `-(void) issueGreeting:(int) whichGreeting;`
