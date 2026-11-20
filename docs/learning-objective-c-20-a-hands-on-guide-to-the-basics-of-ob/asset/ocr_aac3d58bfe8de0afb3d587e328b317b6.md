+   - alloc fills in the object's `isa` instance variable. The compiler automatically adds an instance variable named `isa` to every object instance. `isa` points to a structure of information about the object's class.
+   - alloc zeros out the rest of the object's memory. All instance variables other than `isa` start out with a value of zero.
+   - alloc sets the newly created object's retain count to 1. The code that created the object by sending the `alloc` message is responsible for balancing the `alloc` by eventually sending the object a `release` or an `autorelease` message. (Autorelease is covered in Chapter 14, "Reference Counting.")

The object returned by `alloc` becomes the receiver for an `init` message. `init` performs any required initializations and returns a pointer to a fully constructed object.

# new

`new` is a holdover from the NeXT days. You might see it if you are asked to work on some legacy code. It is a class method that combines allocation and initialization in a single step:

```
Foo *myFoo = [Foo new];
```

`+new` is equivalent to (and currently implemented as) `alloc` followed by `init`. `new` is not deprecated, but it is rarely used today. It can't be used when initializing an object requires information passed in by argument to an `init` routine. Most people prefer to use a consistent `alloc ... init` pattern for all their object allocations.

# alloc and allocWithZone:

Mac OS X divides its heap, the area of memory that is the source of bytes for dynamic allocation, into regions called `malloc` zones. The class method `allocWithZone:` allows you to specify which zone to use as the source for an object's bytes.

`alloc` is implemented as `allocWithZone: nil`. The `nil` argument tells `allocWithZone` to obtain its bytes from the default malloc zone. The use of `malloc` zones other than the default malloc zone is a specialized technique that can cause problems in some situations. Apple currently discourages their use, so you should use plain `alloc` for your object allocations.

# Object Initialization

Objective-C initialization methods are instance methods that by convention begin with the word `init`. If you are designing a class whose objects do not require any specific initialization, you can use the initialization method `init`, which all classes inherit from `NSObject`. `NSObject`'s implementation of `init` does nothing other than return `self`. But if instances of your class require custom initialization, such as setting instance