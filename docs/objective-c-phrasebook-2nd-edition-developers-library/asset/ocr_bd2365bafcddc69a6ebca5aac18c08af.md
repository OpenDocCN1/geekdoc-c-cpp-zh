```
@protocol Collection
- (BOOL)isEmpty;
@end

@interface NSArray (Collection) <Collection> @end
@interface NSSet (Collection) <Collection> @end
@interface NSArray (Collection)
- (BOOL)isEmpty;
{
    return [self count] == 0;
}
@end

@implementation NSSet (Collection)
- (BOOL)isEmpty
{
    return [self count] == 0;
}
@end
```

From: collection.m

is referred to as a *class extension*. Unlike other categories, which should be accompanied by a separate `@implementation` directive specifying the category name, methods declared in class extensions are expected to appear in the main `@implementation` directive for the class. You can use this for forward-declaring private methods.

With the most recent Objective-C compilers, you may also declare instance variables inside class extensions. For this to work, you need to specify the `-fobjc-nonfragile-abi2` flag when compiling.