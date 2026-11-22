
pair to a dictionary, the value will be retained, but the key will be copied. This is done to prevent it from being modified accidentally. If you pass an immutable object, such as an `NSString`, this has the same effect as retaining it. If you pass an `NSMutableString`, then the dictionary will use an immutable copy.

Finally, it's worth remembering that only dictionaries that use strings as keys will work with key-value coding (see Chapter 11). You should also be very careful when using different classes as keys in the same dictionary that their comparison methods return the correct values when passed instances of the other classes.

The most common method you will use on a dictionary is `-objectForKey:`, which returns the object associated with the given key, or `nil` if there is no object set for that key. For mutable dictionaries, you will typically use the `-setObject:forKey:` method to set key-value pairs in a dictionary.

## Iterating Over a Collection

```
NSLog(@"The Objective-C 1 way:");
NSEnumerator *e = [a objectEnumerator];
for (id obj = [e nextObject] ;
    nil != obj;
    obj = [e nextObject])
{
    [obj print];
}
NSLog(@"Fast enumeration:");
for (id obj in a)
{
    [obj print];
}
NSLog(@"Using blocks:");
[a enumerateObjectsUsingBlock:
    ^(id obj, NSUInteger idx, BOOL *stop)
{
    [obj print];
}];
NSLog(@"Avoiding enumeration:");
[a makeObjectsPerformSelector:@selector(print)];
```

From: enum.m

One of the most common tasks you perform with collections is to iterate over every element in the collection and do some processing. There are a lot of ways of doing this in Objective-C. Because it’s such a common task, new ways of doing it keep being added.

For arrays, you can go through every single index from 0 to [array count] and send an -objectAtIndex: message. This is very inefficient. The traditional way of enumerating over a collection is to use an enumeration; an instance of an NSEnumerator subclass.

Note: If you are coming from Java, mentally substitute the word iterator for enumerator and you will find most of the patterns you are familiar with still work.

You can get an enumerator for a collection by sending it an -objectEnumerator message. This object is very simple. It responds to only two messages, and you're only ever likely to use one of them: -nextObject. This returns the next object in the collection, or nil if you've already enumerated all the objects that a collection contains.

With Objective-C 2, Apple introduced fast enumeration. You can use this with any collections that implement the NSFastEnumeration protocol. This protocol defines a method for getting several objects with a single message send. The exact number is defined by the caller and the receiver. The compiler allocates a buffer and passes a pointer to it to the receiver. The receiver may then copy some objects into this buffer or, if it stores data internally as a C array (or a group of arrays), return a pointer to its internal store.

The method in this protocol is used by a new flow-control construct, the for-in loop. When you use this, the compiler will produce two nested loops. In the outer loop, it will call the fast enumeration method, getting the next few objects from the collection. In the inner loop, it will iterate over this C array.

You can use fast enumeration without compiler support. The GSFastEnumeration.h header in GNUstep provides FOR_IN and END_FOR_IN macros that expand to produce the same code the compiler will use for for-in loops. These macros are quite complicated, so it's better to not try calling the fast enumeration methods yourself.

With OS X 10.6, Apple introduced another new way of iterating over collections: using blocks. Blocks are a new language extension to C, but designed for close interoperation with Objective-C. Like Objective-C objects, blocks have an isa pointer. This points to a private class that implements the NSObject protocol, so you can store blocks in collections. They also support introspection using Objective-C type encodings, although this support is not yet part of their public interface on OS X.

Most of the collection classes now implement methods for enumeration using blocks. Using these can be convenient, although it does limit the portability of your code. You can perform concurrent enumerations with blocks, by passing NSEnumerationConcurrent as the first argument to a method such as -enumerateObjectsWithOptions:usingBlock:. This is generally only likely to give a performance gain if the block will take a long time to execute on each element.

Each collection has different methods for enumeration via blocks. The version for arrays takes the index of the object as an argument, the version for dictionaries takes both the key and value, and so on. These methods will be slower than the other alternatives, because they require the block to be called for each object (which has the same overhead as calling a function), but they can be more convenient.

In some cases, you can avoid enumeration entirely. NSArray, for example, implements a -makeObjectsPerformSelector method, and another method that takes an object as a second argument. If all that you are doing while enumerating is sending a message to each object, you can use these methods instead of creating a loop.

## Finding an Object in a Collection

```
NSArray *array = [NSArray arrayWithObjects:
    @"^", @"group", @"of",
    @"string", @"objects", nil];
NSSet *set = [NSSet setWithArray: array];
NSUInteger i =
    [array indexOfObjectIdenticalTo: @"group"];
if (NSNotFound == i)
    i = [array indexOfObject: @"group"];
NSString *original = [set member: @"string"];
```

From: getObject.m

Both NSArray and NSSet implement the -containsObject: method, which returns YES if the collection contains an object that is equal to the argument. This uses the same notion of equality we’ve already covered in relation to collection classes: Two objects are equal if sending one an -isEqual: message with the other as the argument returns YES.

In an array, you probably want to know exactly where the object is, rather than simply whether it is present. There are two methods for telling you this: -indexOfObject: and -indexOfObjectIdenticalTo:. The second of these uses pointer comparison to determine equality.

All of these are slow in arrays. They all require a linear search, and most of them require sending a message to each object. In general, you should only use them in small arrays or infrequently called code paths. If you need to perform this reverse mapping often, you're better off using a dictionary or something similar to store the inverse relationship.

With sets, the performance is somewhat different. Because sets store objects in buckets according to their hash, a set can quickly discount a lot of objects as being different. Obviously, because sets are unordered, there is no set method for looking up the index of an object. There is, however, a method for looking up the stored object that is equal to an object.

The -member: method on NSSet returns the stored object that is equal to the argument. This is very useful for ensuring uniqueness in objects. The unique.m example shows a method that constructs unique constant string objects from C strings. If you pass the same C string to this method twice, you will get the same NSString instance returned both times.

Note that this function is not thread-safe. There is a potential race between testing whether the string is in the set and adding the new one if it isn't. A thread-safe version of this would require you to acquire a lock after the -member: call, send this message again, and then finally release the lock after adding the new object.

If you are creating a new immutable class, you may wish to implement something like this in your constructor. This will trade some speed for memory usage in construction, but will mean

```
static NSMutableSet *unique_strings;

NSString *uniqueString(const char *str)
{
    NSString *new = [[NSString alloc]
        initWithUTF8String:str];

    NSString *old =
        [unique_strings member:new];

    if (nil != old)
    {
        [new release];
        return old;
    }

    [unique_strings addObject:new];
    return new;
}
```

From: unique.m

that you can always use pointer comparisons to determine equality, which can be a big speed win overall in some cases.
