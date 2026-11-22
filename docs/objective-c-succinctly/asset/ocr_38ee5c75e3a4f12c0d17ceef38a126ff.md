```
}
@end
```

Like the interface declaration, the implementation for an instance method begins with a hyphen, the return type, and the function name. The implementation itself is defined in the curly braces after the method name, just like a C# method. For `sayHello`, we just output a message to the console using `NSLog()`.

As you type, Xcode presents some autocompletion options, and it also should have closed your curly braces for you. These behaviors can be changed by navigating to **Xcode > Preferences...** in the menu bar and clicking the **Text Editing** icon.

# Instantiating Objects

Let's try instantiating our `Person` class and calling our new `sayHello` method. Remember that like any C program, main() is the entry point into our `HelloObjectiveC` application. So, back in `main.m`, change `NSLog(@

```
#import <Foundation.h>
#import "Person.h"

int main(int argc, const char * argv[]) {
    @autoreleasepool {
        Person *somePerson = [[Person alloc] init];
    }
    return 0;
}
```

The `Person *somePerson` expression declares a variable called `somePerson` and tells the compiler that it's going to hold an instance of the `Person` class. The asterisk next to the variable name indicates that it's a **pointer**, which is the most common way to reference objects in Objective-C. We'll discuss pointers in more detail down the road.

Next, the `[[Person alloc] init]` code creates a new instance of the `Person` class. The square bracket notation may take some getting used to, but it's conceptually the same as the parentheses used for method calls in C# and other Simula-style languages. The previous code sample is equivalent to the following in C#:

```
Person somePerson = new Person();
somePerson.init();
```

The `[Person alloc]` call allocates the memory required for the new instance, and the `init` call is used to execute any kind of custom initialization code. Note that there are no "constructor