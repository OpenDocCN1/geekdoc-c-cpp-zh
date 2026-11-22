# # Using an Autorelease Pool

If you use alloc or new to create an object, you're responsible for managing the object's memory yourself (if memory is a concern). But for objects that you don't care with alloc or new, you can have Objective-C manage them for you using an autorelease pool.

Just create a pool object, and the objects will be placed in it automatically. At the end of the program, you have only to release the pool to release all the objects.

# ## To use an autorelease pool:

+   1. Create a file named pool.m.
+   2. In pool.m, enter the code shown in Listing 10.11.
+      This code creates the pool and a pool-managed object: string1.
+   3. Add the code to print the object's retain count and release the pool when the program ends (Listing 10.12).
+   4. Save pool.m.
+   5. Run the pool.m program.
+      You should see the following:
+      Pool-managed string's retain count: 1

```
```objectivec
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NSAutoreleasePool *pool =
        [[NSAutoreleasePool alloc] init];
    NSString *string1 = [NSString
        stringWithString: @"Pool-managed
        string"];
    .
    .
    .
}
```
```

Listing 10.11 Starting pool.m.

```
```objectivec
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NSAutoreleasePool *pool =
        [[NSAutoreleasePool alloc] init];
    NSString *string1 = [NSString
        stringWithString: @"Pool-managed
        string"];

    printf("%s's retain count: %c\n",
        [string1 cString], [string1
        retainCount]);

    [pool release];

    return 0;
}
```
```

Listing 10.12 The pool.m program.