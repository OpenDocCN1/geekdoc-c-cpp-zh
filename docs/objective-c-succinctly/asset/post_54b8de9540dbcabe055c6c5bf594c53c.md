
For example, if you were animating the color of a UI component and the target color was calculated and stored in a local variable before the block definition, you could simply use the local variable within the block—no extra work required. If you didn't have access to non-local variables, you would have passed the color value as an additional block parameter. When your callback functionality relies on a large portion of the surrounding state, this can be very cumbersome.

## Blocks Are Closures

However, blocks don't just have access to non-local variables—they also ensure that those variables will never change, no matter when or where the block is executed. In most programming languages, this is called a closure.

Closures work by making a constant, read-only copy of any non-local variables and storing them in a reference table with the statements that make up the block itself. These read-only values are used every time the block is executed, which means that even if the original non-local variable changes, the value used by the block is guaranteed to be the same as it was when the block was defined.

![](img/4d54a0ce1dc13f2878faf89244b43ccd_106_0.png)

Figure 37: Storing non-local variables in a reference table

We can see this in action by assigning a new value to the initialValue variable from the previous example:

```
int initialValue = 32;
int (^addToInitialValue)(int) = ^(int x) {
    return initialValue + x;
};
NSLog(@"%i", addToInitialValue(10)); // 42
initialValue = 100;
NSLog(@"%i", addToInitialValue(10)); // Still 42.
```

No matter where you call `addToInitialValue()`, the `initialValue` used by the block will *always* be 32, because that's what it was when it was created. For all intents and purposes, it's as though the `initialValue` variable was transformed into a literal value inside of the block.

So, the utility of blocks is two-fold:

- They allow you to represent functionality as an object.
- They let you represent state information alongside that functionality.

The whole idea behind encapsulating functionality in a block is to be able to use it *later* in the program. Closures make it possible to ensure predictable behavior *whenever* a block is executed by freezing the surrounding state. This makes them an integral aspect of block programming.

## Mutable Block Variables

For most cases, capturing state with closures is intuitively what you would expect from a block. There are, however, times that call for the opposite behavior. **Mutable block variables** are non-local variables that are designated read-write instead of the default read-only. To make a non-local variable mutable, you have to declare it with the `__block` modifier, which creates a direct link between the variable used outside the block and the one used inside of the block. This opens the door to using blocks as iterators, generators, and any other kind of object that processes state.

![](img/4d54a0ce1dc13f2878faf89244b43ccd_107_0.png)

Figure 38: Creating a direct link with a mutable block variable

The following example shows you how to make a non-local variable mutable:

```
#import <Foundation/Foundation.h>
#import "Person.h"

int main(int argc, const char * argv[]) {
    @autoreleasepool {
        __block NSString *name = @"Dave";
        void (^generateRandomName)(void) = ^ {
            NSLog(@"Changing %@ to Frank", name);
            name = @"Frank";
        };

        NSLog(@"%@", name); // Dave

        // Change it from inside the block.
        generateRandomName(); // Changing Dave to Frank.
        NSLog(@"%@", name); // Frank

        // Change it from outside the block.
        name = @"Heywood";
        generateRandomName(); // Changing Heywood to Frank.
    }
    return 0;
}
```

This looks almost exactly the same as the previous example, with two very significant differences. First, the non-local **name** variable *can* be assigned from within the block. Second, changing the variable outside of the block *does* update the value used within the block. It's even possible to create multiple blocks that all manipulate the same non-local variable.

The only caveat at using the `__block` modifier is that it *cannot* be used on variable-length arrays.

## Defining Methods that Accept Blocks

Arguably, creating methods that accept blocks is more useful than storing them in local variables. It gives you the opportunity to add your own `enumerateObjectsUsingBlock:`-style methods to custom classes.

Consider the following interface for the **Person** class:

```
// Person.h

@interface Person : NSObject

@property int age;

- (void)celebrateBirthdayWithBlock:(void (^)(int))activity;

@end
```

The `void (^)(int)` code is the data type for the block that you want to accept. In this case, we'll be accepting a block with no return value and a single integer parameter. Notice that, unlike block variables, this doesn't require a name for the block—just an unadorned `^` character.

You now have all the skills necessary to create methods that accept blocks as parameters. A simple implementation for the **Person** interface shown in the previous example might look something like:

```
// Person.m
#import "Person.h"

@implementation Person

@synthesize age = _age;

- (void)celebrateBirthdayWithBlock:(void (^)(int))activity {
    NSLog(@"It's a party!!!");
    activity(self.age);
}

@end
```

Then, you can pass a customizable activity to perform on a **Person**'s birthday like so:

```
// main.m
int main(int argc, const char * argv[]) {
    @autoreleasepool {
        Person *dave = [[Person alloc] init];
        dave.age = 37;

        [dave celebrateBirthdayWithBlock:^(int age) {
            NSLog(@"Woot! I'm turning %i", age + 1);
        }];
    }
    return 0;
}
```

It should be readily apparent that using blocks as parameters is infinitely more flexible than the standard data types we've been using up until this chapter. You can actually tell an instance to do something, rather than merely process data.

## Summary

Blocks let you represent statements as Objective-C objects, which enables you to pass arbitrary actions to a function instead of being limited to *data*. This is useful for everything from iterating over a sequence of objects to animating UI components. Blocks are a versatile extension to the C programming language, and they are a necessary tool if you're planning to do a lot of work with the standard iOS frameworks. In this chapter, we learned how to create, store, and execute blocks, and we learned about the intricacies of closures and the `__block` storage modifier. We also discussed some common usage paradigms for blocks.

## Conclusion

Thus concludes our journey through Objective-C. We've covered everything from basic syntax to core data types, classes, protocols, properties, methods, memory management, error handling, and even the advanced use of blocks. We focused more on language features than creating graphical applications, but this provided a solid foundation for iOS app development. By now, I hope you're feeling very comfortable with the Objective-C language.

Remember that Objective-C relies on many of the same object-oriented concepts as other OOP languages. While we only touched on a few object-oriented design patterns in this book, virtually all of the organizational paradigms available to other languages are also possible in Objective-C. This means that you can easily leverage your existing object-oriented knowledge base with the tools presented in the preceding chapters.

## iOS Succinctly

If you're ready to start building functional iPhone and iPad applications, be sure to check out the second part of this series, iOS Succinctly. This hands-on guide to app development applies all of the Objective-C skills acquired from this book to real-world development situations. We'll walk through all of the major Objective-C frameworks and learn how to perform tasks along the way, including: configuring user interfaces, capturing input, drawing graphics, saving and loading files, and much, much more.
