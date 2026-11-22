# Finding an Object in a Collection

```
NSArray *array = [NSArray arrayWithObjects:
    @"^", @"group", @"of^",
    @"string", @"objects", nil];
NSSet *set = [NSSet setWithArray: array];
NSUInteger i =
    [array indexOfObjectIdenticalTo: @"group"];
if (NSNotFound == i)
    i = [array indexOfObject: @"group"];
NSString *original = [set member: @"string"];
```

From: getObject.m

Both NSArray and NSSet implement the –containsObject: method, which returns YES if the collection contains an object that is equal to the argument. This uses the same notion of equality we’ve already covered in relation to collection classes: Two objects are equal if sending one an –isEqual: message with the other as the argument returns YES.

In an array, you probably want to know exactly where the object is, rather than simply whether it is present. There are two methods for telling you this: –indexOfObject: and –indexOfObjectIdenticalTo:. The second of these uses pointer comparison to determine equality.

All of these are slow in arrays. They all require a linear search, and most of them require sending a message to each object. In general, you should only use them in small arrays or infrequently