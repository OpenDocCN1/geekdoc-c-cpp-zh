be the last line in a class's dealloc method. When it returns, the object has been deallocated and is no longer valid.

> Note Other than invoking [super dealloc] as described in the preceding paragraph, you should never invoke dealloc yourself. dealloc is automatically invoked when an object's retain count falls to zero.

# HelloObjectiveC.m

Now it's time to put the Greeter class to use. The code in the main routine creates an object of type Greeter, configures it, and then asks it to greet you. Close the editing window you used for working on Greeter.m, and double-click HelloObjectiveC.m in the project window. When the editing window opens, edit the file so that it looks like Listing 4.4.

# Listing 4.4 HelloObjectiveC.m (second version)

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

The receiver in this message expression is the class Greeter. Objective-C classes are themselves objects and can have methods, called class methods. The alloc method is a