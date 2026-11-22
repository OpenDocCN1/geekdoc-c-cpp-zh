
common issue if you're new to selectors, and it can be hard to debug, as a trailing colon still creates a perfectly valid method name.

## Performing Selectors

Of course, recording a selector in a SEL variable is relatively useless without the ability to execute it later on. Since a selector is merely a method *name* (not an implementation), it always needs to be paired with an object before you can call it. The **NSObject** class defines a **performSelector**: method for this very purpose.

```
[joe performSelector:@selector(sayHello)];
```

This is the equivalent of calling sayHello directly on joe:

```
[joe sayHello];
```

For methods with one or two parameters, you can use the related **performSelector:withObject:** and **performSelector:withObject:withObject:** methods. The following method implementation:

```
- (void)sayHelloToPerson:(Person *)aPerson {
    NSLog(@"Hello, %@", [aPerson name]);
}
```

could be called dynamically by passing the **aPerson** argument to the **performSelector:withObject:** method, as demonstrated here:

```
[joe performSelector:@selector(sayHelloToPerson:) withObject:bill];
```

This is the equivalent of passing the parameter directly to the method:

```
[joe sayHelloToPerson:bill];
```

Likewise, the **performSelector:withObject:withObject:** method lets you pass two parameters to the target method. The only caveat with these is that all parameters and the return value of the method must be objects—they don't work with primitive C data types like **int**, **float**, etc. If you do need this functionality, you can either box the primitive type in one of Objective-C's many wrapper classes (e.g., **NSNumber**) or use the **NSInvocation** object to encapsulate a complete method call.

## Checking for the Existence of Selectors

It's not possible to perform a selector on an object that hasn't defined the associated method. But unlike static method calls, it's not possible to determine at compile time whether performSelector: will raise an error. Instead, you have to check if an object can respond to a selector at run time using the aptly named respondsToSelector: method. It simply returns YES or NO depending on whether the object can perform the selector:

```
SEL methodToCall = @selector(sayHello);
if ([joe respondsToSelector:methodToCall]) {
    [joe performSelector:methodToCall];
} else {
    NSLog(@"Joe doesn't know how to perform %@",
        NSStringFromSelector(methodToCall));
}
```

If your selectors are being dynamically generated (e.g., if methodToCall is selected from a list of options) or you don't have control over the target object (e.g., joe can be one of several different types of objects), it's important to run this check before trying to call performSelector:.

## Using Selectors

The whole idea behind selectors is to be able to pass around methods just like you pass around objects. This can be used, for example, to dynamically define an "action" for a Person object to execute later on in the program. For example, consider the following interface:

Included code sample: Selectors

```
@interface Person : NSObject

@property (copy) NSString *name;
@property (weak) Person *friend;
@property SEL action;

- (void)sayHello;
- (void)sayGoodbye;
- (void)coerceFriend;

@end
```

Along with the corresponding implementation:

```
#import "Person.h"

@implementation Person

@synthesize name = _name;
@synthesize friend = _friend;
@synthesize action = _action;

- (void)sayHello {
    NSLog(@"Hello, says %@.", _name);
}

- (void)sayGoodbye {
    NSLog(@"Goodbye, says %@.", _name);
}

- (void)coerceFriend {
    NSLog(@"%@ is about to make %@ do something.", _name, [_friend name]);
    [_friend performSelector:_action];
}

@end
```

As you can see, calling the **coerceFriend** method will force a *different* object to perform some arbitrary action. This lets you configure a friendship and a behavior early on in your program and wait for a particular event to occur before triggering the action:

```
#import <Foundation/Foundation.h>
#import "Person.h"

NSString *askUserForAction() {
    // In the real world, this would be capture some
    // user input to determine which method to call.
    NSString *theMethod = @"sayGoodbye";
    return theMethod;
}

int main(int argc, const char * argv[]) {
    @autoreleasepool {
        // Create a person and determine an action to perform.
        Person *joe = [[Person alloc] init];
        joe.name = @"Joe";
        Person *bill = [[Person alloc] init];
        bill.name = @"Bill";
        joe.friend = bill;
        joe.action = NSSelectorFromString(askUserForAction());

        // Wait for an event...

        // Perform the action.
        [joe coerceFriend];
    }
    return 0;
}
```

This is almost exactly how user-interface components in iOS are implemented. For example, if you had a button, you would configure it with a target object (e.g., *friend*), and an action (e.g., *action*). Then, when the user eventually presses the button, it can use **performSelector:** to execute the desired method on the appropriate object. Allowing both the object *and* the method to vary independently affords significant flexibility—the button could literally perform any action with any object without altering the button's class in any way. This also forms the basis of the Target-Action design pattern, which is heavily relied upon in the iOS Succinctly companion book.

## Summary

In this chapter, we covered instance and class methods, along with some of the most important built-in methods. We worked closely with selectors, which are a way to refer to method names as either source code or strings. We also briefly previewed the Target-Action design pattern, which is an integral aspect of iOS and OS X programming.

The next chapter discusses an alternative way to create private and protected methods in Objective-C.

## Chapter 6 Categories and Extensions

Categories are an Objective-C language feature that let you add new methods to an existing class, much like C# extensions. However, do not confuse C# extensions with Objective-C extensions. Objective-C's extensions are a special case of categories that let you define methods that must be declared in the main implementation block.

These are powerful features that have many potential uses. First, categories make it possible to split up a class' interface and implementation into several files, which provides much-needed modularity for larger projects. Second, categories let you fix bugs in an existing class (e.g., `NSString`) without the need to subclass it. Third, they provide an effective alternative to the protected and private methods found in C# and other Simula-like languages.

### Categories

A **category** is a group of related methods for a class, and all of the methods defined in a category are available through the class as if they were defined in the main interface file. As an example, take the **Person** class that we've been working with throughout this book. If this were a large project, **Person** may have dozens of methods ranging from basic behaviors to interactions with other people to identity checking. The API might call for all of these methods to be available through a single class, but it's much easier for developers to maintain if each group is stored in a separate file. In addition, categories eliminate the need to recompile the entire class every time you change a single method, which can be a time-saver for very large projects.

Let's take a look at how categories can be used to achieve this. We start with a normal class interface and a corresponding implementation:

```
// Person.h
@interface Person : NSObject
@property (readonly) NSMutableArray* friends;
@property (copy) NSString* name;

- (void)sayHello;
- (void)sayGoodbye;

@end

// Person.m
#import "Person.h"

@implementation Person

@synthesize name = _name;
@synthesize friends = _friends;
```
