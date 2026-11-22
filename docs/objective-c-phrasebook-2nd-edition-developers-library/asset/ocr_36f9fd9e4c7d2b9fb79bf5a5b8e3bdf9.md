array.

```
- (id)initWithType: (Class)aClass
{
    if (nil == (self = [super init]))
    {
        return nil;
    }
    type = aClass;
    realArray = [NSMutableArray array new];
    return self;
}
- (void)dealloc
{
    [realArray release];
    [super dealloc];
}
```

From: checkedArray.m

Unlike the standard array classes, which are heterogeneous, this version requires every object you insert to be an instance (or subclass) of the class passed to the initializer. This version will silently fail if you try to insert other objects, but you could easily modify it to throw an exception.

A number of the methods in this class are trivial. The -removeObjectAtIndex: method, for example, just passes the same message to the wrapped array. Others, such as -insertObject:atIndex:, do the type checking and then call the real array.

This example implements all seven of the primitive methods in NSMutableArray. This means that all of the other methods declared on