
Notice that the preceding code follows a different pattern: initWithShirtSize: gets a default value for the shirt color and then calls another one of TeeShirt’s initializers, initWithShirtSize:color:, to do the real work of initializing the object.

## Designated Initializers

Every class must have one initializer that is the designated initializer. The designated initializer is an initializer that will completely initialize an instance of the class. The designated initializer is usually the initializer that has the most arguments or that does the most work in setting up the object. For classes that do not require initializers with arguments, the designated initializer is init.

In the preceding TeeShirt example, initWithShirtSize:color: is the TeeShirt class’s designated initializer. Using initWithShirtSize:color: produces a fully initialized instance of TeeShirt.

There are two rules that you have to follow when you design initializers for a class:

- 1. All other class initializers must eventually invoke that class’s (not the superclass’s) designated initializer. TeeShirt’s initWithShirtSize: invokes initWithShirtSize:color:, TeeShirt’s designated initializer.
- 2. A class’s designated initializer must invoke its superclass’s designated initializer. The designated initializer is the only initializer that invokes the superclass’s designated initializer.

TeeShirt follows those rules:

- 1. initWithShirtSize: invokes initWithShirtSize:color:, TeeShirt’s designated initializer.
- 2. initWithShirtSize:color: invokes the superclass designated initializer (NSObject’s) init.

> Note
> You should (as the Cocoa frameworks do) note which initializer is the designated initializer in the documentation for your class. However, despite the need to follow the preceding rules, there is no formal notion of a designated initializer in the Objective-C syntax.

As it stands, the TeeShirt class has one problem that requires attention: TeeShirt has a different designated initializer than its superclass NSObject (initWithShirtSize:color: versus init). What would happen if you coded the following:

```
TeeShirt *aTeeShirt = [[TeeShirt alloc] init];
```

TeeShirt doesn’t override init, so it is NSObject’s implementation of init that will be invoked in the preceding line of code. NSObject doesn’t know anything about TeeShirts. The newly created TeeShirt instance’s shirtSize and shirtColor will be left, incorrectly, uninitialized. To make sure that the TeeShirt instance is properly initialized in this case, you must override init and then invoke TeeShirt's designated initializer from within the override:

```
- (id) init
{
    NSUInteger *defaultShirtSize = 36;
    NSColor *defaultShirtColor = [NSColor whiteColor];
    return [self
        initWithShirtSize: defaultShirtSize color: defaultShirtColor];
}
```

![](img/1c473c34992e5b9d1843b4f55f4a9a5d_166_0.png)

Figure 6.2 Initializers for the TeeShirt class. The shaded boxes are designated initializers.

If your class's designated initializer is different (has a different name) from that of its superclass, you must override any init... methods declared in your class's ancestor classes and invoke your class's designated initializer from the overrides. In practice, this is less onerous than it sounds. Objective-C class hierarchies are usually not very deep, and in most cases there will only be a few initializers that need attention.

## Failed Initialization

What happens if you can't successfully initialize an object? Perhaps some resource that your object needs to function is not available. If that happens, you should clean up the failure gracefully:

- 1. Do any cleanup that is not handled by dealloc. For example, if you have created a temporary object or connection that would normally be released later in the init method, it needs to be released before returning.
- 2. Release self. Because self was created with alloc with a retain count of one, you must balance the alloc with a release.
- 3. Return nil. This indicates to the invoking code that the initialization failed and that no object was created.

> **Note**
> 
> Executing [self release] inside an initialization method causes the object's retain count to drop to zero, which causes the object's dealloc method to be called (see the following section Destroying Objects). If the design of your class requires that you handle an initialization failure, you must also make sure that it is safe to invoke the class's dealloc method at the point(s) of failure.

As an example, suppose that you have an object that has two instance variables that are array objects, anArray1 and anArray2. (NSArray and NSMutableArray are covered in Chapter 9; you don't need to know any details about them for this example.) Further, suppose that both arrays must be properly initialized for the object to function correctly. array1 is allocated as an empty array and array2 is initialized from the contents of a file using the NSArray initialization method initWithContentsOfFile:. But if there is no file at the specified path, initWithContentsOfFile: fails and returns nil. If that happens, your object can't be properly initialized, so your init should clean up and return nil.

The following code shows how to handle this situation:

```
1 - (id) init
2 {
3   if ( self = [super init] )
4   {
5     anArray1 = [[NSMutableArray alloc] init];
6
7     if ( anArray1 == nil )
8     {
9       [self release];
10     return nil;
11   }
12
13    anArray2 =
14      [[NSArray alloc]
15        initWithContentsOfFile: @"//Users/rclaire/stuff"];
16
17    if ( anArray2 == nil )
18    {
19      [self release];
20              return nil;
21          }
22      }
23      return self;
24  }
25
26  - (void) dealloc
27  {
28      [anArray1 release];
29      [anArray2 release];
30      [super dealloc];
31  }
```

Now let's walk through the code in this example:

- Line 3: Call the superclass init, assign the return value to self, and check to see that it is not nil.
- Line 5: Allocate and initialize anArray1.
- Line 7: The allocation of anArray1 can only fail if you are completely out of memory. If that happens, you are going to have many other problems and your program will probably crash very soon. However, to be proper and practice good code hygiene, this line of code checks for a nil value of anArray1.
- Line 9: If anArray1 is nil, the object cannot be initialized, so the code releases self. If you don't release self, the bytes allocated for self are leaked. They aren't used for anything and they aren't returned to the heap.

Releasing self causes the object's dealloc method to be invoked. Lines 28 and 29 do not cause any problems because anArray1 and anArray2 are both nil at this point. Line 30 invokes the superclass implementation of dealloc, which releases any objects stored in instance variables declared by the superclass.

- Line 10: Returning nil indicates that the initialization failed.

If anArray1 is successfully created, the init method continues:

- Line 13: Allocate anArray2 and initialize it from the contents of the file /Users/clark/stuff.
- Line 17: Check to see if anArray2 was successfully created.
- Line 19: If anArray2 could not be created, self is released, causing dealloc to be invoked. Line 28 releases anArray1, which was allocated in Line 5.
- Lines 20: Returning nil indicates that the initialization failed.
- Line 23: If anArray1 and anArray2 are non-nil, and the superclass initialization did not fail, this line returns a fully initialized object.

> Note
> After [self release] is executed, the object held in self is no longer valid. You should not execute any code that references self between invoking release on self and returning nil. If you don't follow this rule, and the offending code is executed, it will cause your program to crash.

## Destroying Objects

How do you get rid of objects when you are finished with them? It is important to properly dispose of unneeded objects so their bytes can be returned to the heap for reuse. In Objective-C, you don’t explicitly destroy objects.

If you are using garbage collection (see Chapter 15, “Garbage Collection”), you don’t (for the most part) have to worry about destroying objects. A separate process, called the garbage collector, wakes up periodically, determines which objects are no longer needed, and removes them for you.

If you are using reference counting, when you are finished with an object you created or retained, you send it a release message. If you release message drops the object’s retain count to zero, the release method calls the object’s dealloc method. The object’s dealloc method should:

- 1. Send a release message to any objects that the disappearing object has created or retained.
- 2. Invoke the superclass’s dealloc method.

The dealloc method for the TeeShirt from the preceding section class looks like:

```
- (void) dealloc
{
    [shirtColor release];
    [super dealloc]; // Important!
}
```

In the preceding code, shirtColor holds an object (an NSColor) that was retained when the TeeShirt instance was created. When it is about to disappear, the TeeShirt object must balance that retain with a release message. Otherwise, the object held in shirtColor becomes a potential memory leak.

The line [super dealloc] is very important. It is NSObject’s implementation of dealloc that returns the object’s bytes to the heap. If any class in the inheritance chain between your class and NSObject forgets to call [super dealloc] in its own dealloc, NSObject’s implementation won’t be invoked. The bytes used for the object’s storage will be leaked. The compiler helps you, by warning you if you forget the [super dealloc].
