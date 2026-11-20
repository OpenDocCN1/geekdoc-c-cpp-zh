
```objc
- (void) changeSecretNumber:(int) newSecretNumber
{
    secretNumber = newSecretNumber;
}

@end
```

The category methods work exactly as if the original creator of `ClassWithSecret` had supplied them to you as part of the `ClassWithSecret`. Using them, you can access the `secretNumber` directly or make a subclass of `ClassWithSecret` that reads and writes the `@private` variable `secretNumber` without even a warning from the compiler, as shown in Listings 11.9 and 11.10.

## Listing 11.9 CheatingNosySubclass.h

```objc
#import <Foundation/Foundation.h>
#import "ClassWithSecret.h"

@interface CheatingNosySubclass : ClassWithSecret
{
}

- (void) revealSecret;
- (void) resetSecretNumber:(int) newSecretNumber;

@end
```

## Listing 11.10 CheatingNosySubclass.m

```objc
#import "CheatingNosySubclass.h"
#import "ClassWithSecret/Cheating.h"

@implementation CheatingNosySubclass

- (void) revealSecret
{
    printf("The secret number is... %d\n", [self revealSecretNumber]);
}

- (void) resetSecretNumber:(int) newSecretNumber
{
    [self changeSecretNumber: newSecretNumber];
}

@end
```

The information in an Objective-C executable that the runtime uses to fill its structures is available and can be read by any program. There are several command line programs that read this information and present it in human-readable form. (See the sidebar Dumping a Class.)

## Dumping a Class

The command line tool otool (part of the standard Mac OS X distribution) can display the instance variables and methods from an Objective-C program or framework, albeit in a somewhat cryptic format. Even better is class-dump (www.codethecode.com/projects/class-dump), which prints out the same information nicely formatted as Objective-C interface sections, one for each class.

otool and class-dump are useful for educational purposes, but you shouldn't use any private methods or frameworks that you discover. Private methods and undocumented APIs are subject to change without notice. If you do use them and they change or disappear, your program will probably break.

As noted earlier, Objective-C doesn't provide any access control for method names. You can try to hide the declaration of private methods in a private header or a category in an extension in the implementation file. But if somebody roots out the name and signature with class-dump, he or she can successfully call the method. The compiler will complain with a warning, but that practice can be evaded by crafting a custom category header file that declares the methods using the information from class-dump.

I certainly don't recommend that you do any of this, but you should be aware that it exists. Some newcomers find it a bit shocking, but in practice it doesn't cause much trouble—most people learn to live by the maxim that it's a bad idea to write code that depends on the undocumented internals of other people's code or libraries.

> Note
> Apple will reject an app from the App Store if it uses a private or undocumented Apple method.

However, there are some areas where you should be careful. One example is licensing code: Although it is probably inevitable that your app will be cracked, you don't want to make it any easier for a cracker, so you should probably write your licensing code or anything similarly sensitive in straight C.

## Calling C Functions from Objective-C

A common question that newcomers ask is “Can I call C functions from within an Objective-C method?” I’ll divide the answer into three parts: technical, practical, and philosophical.

### Technical

Absolutely. Objective-C is a superset of C. You can place a call to a C function anywhere that you can put a statement or in any expression (as long as the function returns a value of the appropriate type for the expression). You can also use an object pointer as an argument to a C function, message an object (one passed in as an argument or one created inside the function) in the body of the function, or use an object pointer as a return value.

### Practical

Sometimes, you may have to use C functions. If you are writing a Mac OS X or iPhone application, you may need to use Apple C language libraries for some tasks. A prime example is graphics on the iPhone. At present, the iPhone UIKit provides very little in the way of drawing capabilities. To do any drawing beyond putting a bitmap on the screen, you have to use the Core Graphics C API. Looking further than the world of Apple, there is a universe of third-party C libraries that do assorted useful tasks. Because Objective-C interoperates with plain C, you can link and use these libraries even if you don’t have access to their source code.

### Philosophical

Now we are in dangerous territory. Some object-oriented programming practitioners aren’t entirely happy with using C functions. They feel you should shun straight C as much as possible. Not everyone agrees. A good way to start a long thread on an Objective-C mailing list is to ask a question like the following: “I have a mathematical routine that I need as a helper in my class. Should I just write it as a C function, place the code in my implementation file, and then call the C function from my methods?” The hard-line OOP contingent would tell the questioner either to wrap the C code and make it one of the class’s methods.

It is really a matter of taste (the code will work either way), but I have the opposite view. For me, one of the wonderful things about Objective-C is that it does not require everything to be handled in a strictly object-oriented fashion. At the risk of taking some flack, I would say, “Object-oriented programming is a methodology, not a religion.” It is extremely useful for a very large number of tasks, but for some tasks other methodologies are more appropriate. Many mathematical calculations are inherently procedural and there isn’t really anything to be gained by putting them in an Objective-C wrapper just to say they are “object-oriented.” If you need to write a mathematical helper function, go ahead and write it in C. If you need to use such a function in more than one place, put the source in a separate .c file (or .m file if it refers to Objective-C objects), and place the function declaration in a matching header file. You can then include the header file and use the function wherever required.

## Summary

Categories allow you to add methods to an existing class without requiring access to the class's source code. This provides a way to extend classes without subclassing them; the new methods become a part of the existing class. Category header files, which are just lists of method declarations, can be used to split large classes into several files or to provide separate header files for public and private methods.

Extensions provide another way to hide declarations of private methods. Objective-C methods can be private only in the sense of the visibility of their declarations. A programmer that knows the name of a method can call it successfully even if the method's declaration isn't visible.

Objective-C provides access control for instance variables with the @public, @protected, and @private compiler directives; however, it is possible to go around them and access @private variables by using a category method.

## Exercises

- 1. Write a category method on NSString that reverses the order of words in a string. Your reverseWords category method should turn the string "dog bites man" into the string "man bites dog". (The original string is the receiver and the reversed string is the method's return value.) Write a small program to test -reverseWords.

- 2. Write a class that has an extension and a program to test it. (Your class doesn't have to do anything useful, you can just put in printf or NSLog statements for the method bodies.)
  - Temporarily omit the implementation of the method that you declare in the extension. Verify that the compiler warns you of the omission.
  - Add the implementation of the extension method and try to call it from the test program. Verify that the compiler warns you the object may not respond to the method. Then notice that you can successfully call the method anyway.

- 3. Verify the instance variable scope rules. Define a class that has one each of @public, @protected, and @private instance variables. Then:
  - Try to access each instance variable directly (object->instance variable) from outside the class.
  - Create a subclass of the original class. Try to access each instance variable from within a subclass method.

- 4. Write a category that snoops on the @private instance variable in the class you defined in Exercise 2. Use the approach shown in Listings 11.7 and 11.8.

- 5. Download class-dump (www.codethecode.com/projects/class-dump). Run it against some of the Objective-C programs that you have written for the exercises
