The composite object in Objective-C must declare itself to be a subclass of the cluster's abstract superclass. It must override the primitive methods of the superclass as a subclass. It can also override derived methods, although this isn't required because the derived methods make their way via the primitive ones in Objective-C.

The count method of NSArray class is an example; the implementation of a method overridden by the intervening object might be as basic as

```
- (unsigned)count {
    return [embedded_Object count];
}
```

# An Example of a Composite Object

Kindly see the example from the Apple documentation provided below to see a comprehensive example.

```
#import <Foundation/Foundation.h>

@interface ValidatingArray : NSMutableArray {
    NSMutableArray *embeddedArray;
}

+ validatingArray;
- init;
- (unsigned)count;
- objectAtIndex: (unsigned) index;
- (void)addObject:object;
- (void) replaceObjectAtIndex: (unsigned) index
withObject:object;
- (void) removeLastObject;
- (void) insertObject:object atIndex: (unsigned) index;
- (void) removeObjectAtIndex: (unsigned) index;
@end

@implementation ValidatingArray
- init {
    self = [super init];
    if (self) {
        embeddedArray = [NSMutableArray
        allocWithZone: [self zone]] init;
    }
}
```